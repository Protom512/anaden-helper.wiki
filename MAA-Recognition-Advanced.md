# MAAの高度な認識スタック（OCR・複合解析）

MAAは単一のテンプレートマッチだけでなく、**OCR（文字認識）**、**検出→分類→マッチの複合認証**、**動的ROI決定**を組み合わせた多層の認識スタックでアークナイツの複雑な画面を解釈しています。このページでは、MAAがテンプレートマッチの枠を超えてどのように「数値の読み取り」「戦闘画面の構造理解」「座標の動的算出」を実現しているかを解説し、anadenが[[Design-Decisions]]の`vision_engine_design`に沿ってこれらをRustで再構成する方針を示します。

> **TL;DR**
> - anadenの現状（[[Architecture]]）は `matcher.rs:72` のSSE Normalized 1択で、OCR・複合認証・動的ROIはいずれも未実装。
> - MAAはOCRに**PaddleOCR/ONNX**を採用し、戦闘画面は**検出(YOLO/Feature)→分類(CNN/Count)→マッチ(CCOEFF)**の多段認証で構造を把握。
> - 動的ROIは`rect_move`による相対座標展開と、前フレームキャッシュ(`hit_kills_cache`)による位置推定で実現。
> - anadenは段階導入: まず[[Template-Guide]]のROI+CCOEFFで土台を作り、ONNX OCRは必要画面が出てから追加。

**このページでわかること**
- MAAのOCRパイプライン（PaddleOCR/ONNX）の構造と、anadenでの導入判断
- 戦闘画面の複合認証（検出→分類→マッチ）の設計思想
- 動的ROI決定（`rect_move`・前フレームキャッシュ）の仕組み
- 宣言的認識（`tasks.json`/TOML）でこれらをどう表現するか

---

## OCRパイプライン（PaddleOCR / ONNX）

### MAAのOCR構成

MAAは文字認識に[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)由来のONNXモデルを使用しています。OCRは単体のテンプレートマッチでは読めない「数値」「ボタン名」「ドロップアイテム名」等の可変テキストを扱います。

OCRパイプラインは3段階で構成されます:

```mermaid
flowchart LR
    A[ROI画像] --> B[検出 Detection]
    B --> C[認識 Recognition]
    C --> D[後処理 PostProcess]
    D --> E[テキスト結果]
```

| 段階 | 役割 | MAAでの対応 |
|------|------|-------------|
| Detection | 画像内の文字領域を検出 | ONNX推論でバウンディングボックス抽出 |
| Recognition | 各領域の文字列を認識 | ONNX推論で文字列デコード |
| PostProcess | 文字列の正規化・辞書置換 | `Tasks.json`の`replace`/`Trim`ルール |

MAAではOCRタスクも通常のタスクと同じ`tasks.json`で宣言され、`algorithm = "OcrDetect"`/`"OcrReplace"`で切り替えます。`text`フィールドに期待文字列、`roi`に走査範囲を指定します。

### anadenでのOCR方針

`vision_engine_design`の`components`にはOCRコンポーネントが含まれておらず、`migration_path`段階6で「ONNX層はanadenの対象画面で必要になるまで導入しない」と明記されています。これは妥当な判断です:

- **理由1**: anadenの主対象（タイトル→ロード→フィールド遷移）はテンプレートマッチ+ROIで十分。
- **理由2**: OCRはONNXランタイムのネイティブ依存（`opencv`crate以上に配布が重い）を伴う。
- **理由3**: MAAのOCRは戦闘のキル数・コスト読み取り等、動的数値向け。anadenは状態遷移の静的シーン認識が主眼。

将来的にOCRが必要になった場合のRust側設計例:

```rust
// anaden-vision/src/ocr.rs — 将来のONNX OCR統合（設計段階）
// MAAのOcrDet/OcrRecの3段階パイプライン相当。

use anaden_core::{GameState, MatchConfidence, ScreenRegion};
use crate::engine::{RecognizeSpec, VisionContext, VisionHit, Recognizer};

/// OCRタスクは Recognizer trait の別実装として振る舞う。
/// MAA TaskData.cpp:483-503 の algorithm 別生成と同じ構造。
pub struct OcrRecognizer {
    det_session: OcrSession,  // 検出モデル
    rec_session: OcrSession,  // 認識モデル
    // char_dict / post_process ルールを RecognizeSpec 経由で受ける
}

impl Recognizer for OcrRecognizer {
    fn recognize(&self, ctx: &VisionContext, spec: &RecognizeSpec) -> Option<VisionHit> {
        // 1. ROI crop（他の認識子と同じ RoiCropper を利用）
        // 2. Detection: 文字領域のボックス群を取得
        // 3. Recognition: 各ボックスを文字列へデコード
        // 4. spec の期待 text（replace/trim 適用後）と突合
        // 5. 一致すれば VisionHit を返す（score は認識信頼度）
        todo!("ONNX 導入後に実装")
    }

    fn recognize_all(&self, _ctx: &VisionContext, _spec: &RecognizeSpec)
        -> Vec<VisionHit> {
        todo!()
    }
}
```

OCRを使わずに数値を読む簡易代替として、**桁数の決まった数値**（例: HP表示の3桁）は桁位置ごとに0-9テンプレートをCCOEFFマッチして組み立てる手法（MAAの一部アナログ実装でも見られる）が、ONNXを導入せずに済む軽量解としてanadenで検討余地があります。

> **相互リンク**: [[Tool-Reference]]の各認識アルゴリズム一覧、[[Design-Decisions]]の段階的導入判断。

---

## 戦闘画面の複合認証（検出→分類→マッチ）

### なぜ単一マッチでは足りないか

戦闘画面は「オペレーターの配置」「HPバー」「コスト表示」「敵の進行経路」等、多数の動的要素が同時に存在します。タイトル画面のような「テンプレ1枚が画面中央に固定」の単純構造ではなく、以下が必要になります:

1. **検出(Detection)**: 「どこにオペレーターが置けるマスがあるか」「ドロップアイコンがどこに出たか」
2. **分類(Classification)**: 「そのアイコンはどのアイテムか」「ボタンは点灯か消灯か」
3. **マッチ(Match)**: 「特定UI要素が想定位置にあるか」

### MAAの複合認証の実例

MAAの`BattlefieldMatcher`（戦闘画面解析）は、検出→分類→マッチの組合せで動作します:

- **アンカー検出**: 画面の固定要素（例: コスト表示枠）をCCOEFFで検出し、そこを基準に座標系を確立。
- **相対ROI展開**: アンカー位置から`rect_move`（相対オフセット）で周辺の関心領域を派生。`BattlefieldMatcher.cpp:93-156`に相当。
- **前フレームキャッシュ**: 直前フレームとのマッチで「変化なし」を判定し、重い認識をスキップ（`hit_kills_cache`/`hit_costs_cache`、`BattlefieldMatcher.cpp:372-441`）。
- **色での状態分類**: ボタン点灯/消灯をRGB/HSVの色域カウントで判別（`ColorCountScorer`、`Matcher.cpp:287-323`のF1乗算）。

この多段構造により、「コスト枠をアンカーに検出 → その右の数値領域をROI展開 → 桁ごとにテンプレ/OCR → 変化がなければ前フレーム結果を再利用」という効率的な解析が可能になります。

### anadenでの複合認証の構成

`vision_engine_design`の`components`配列から、anadenの複合認証スタックを読み解けます:

| コンポーネント | 役割 | MAA参照 |
|---------------|------|---------|
| CcoeffRecognizer | CCOEFF_NORMED本体（経路選択付き） | `Matcher.cpp:187-285` |
| MaskBuilder | 色域マスク生成（和集合+close） | `Matcher.cpp:190-219` |
| ColorCountScorer (F1) | 色域アクティブ画素でF1乗算 | `Matcher.cpp:287-323` |
| RoiCropper / RectMove | ROI切り出し+相対ROI派生 | `BattlefieldMatcher.cpp:93-156` |
| TemplatePlanCache | テンプレ前処理のLRUキャッシュ | `MaskedCcoeffMatcher.h:50` |
| SceneVoter | 複数テンプレ結果の投票 | anaden独自 `scene_detector.rs:31-156` |
| PrevFrameCache | 前フレーム一致で認識スキップ | `BattlefieldMatcher.cpp:372-441` |

**注意**: MAAが本格的な戦闘解析に使うYOLO/CNN（`BattlefieldDetector`/`Classifier`）は、`migration_path`段階6で「anadenの対象画面で必要になるまで導入しない」とされています。つまりanaden初期の複合認証は**CCOEFF+マスク+色F1+ROI展開+前フレームキャッシュ**の組み合わせで構成し、深層学習による検出/分類は後回しです。

複合認証のデータフロー（`vision_engine_design.data_flow`要約）:

```mermaid
flowchart TD
    Cap[キャプチャ 720p正規化] --> Ctx[VisionContext 構築]
    Ctx --> ROI[RoiCropper ROI取得]
    ROI --> Recog[CcoeffRecognizer.recognize]
    Recog --> Mask[MaskBuilder マスク生成]
    Mask --> Cache[TemplatePlanCache 前処理取得]
    Cache --> Best[best_loc NaN弾き]
    Best --> F1{ColorScale あり?}
    F1 -->|はい| Score[F1 乗算]
    F1 -->|いいえ| Thr[閾値判定]
    Score --> Thr
    Thr --> RectMove[RectMove 子ROI派生]
    RectMove --> Vote[SceneVoter 投票]
    Vote --> State[GameState 確定]
```

前フレームキャッシュが有効な場合、`recognize`の前にHitCacheゲートが入り、一致すれば早期リターンします（`PrevFrameCache`コンポーネント）。これが戦闘画面の「毎フレーム重い認識を走らせない」効率化の核です。

> **相互リンク**: [[Template-Guide]]（CCOEFF・マスク・色F1の基本）、[[Future-Ideas]]（深層学習導入の構想）。

---

## 動的ROI決定

### 静的ROIと動的ROIの違い

[[Template-Guide]]で説明する`roi=[x,y,w,h]`は**静的ROI**（720p基準座標に固定）です。多くのUI要素は固定位置なのでこれで足ります。しかし:

- ドロップアイテムのように**出現位置が変動**する要素
- アンカー検出結果に**相対的に**位置が決まる要素
- スクロールで**全体がずれる**リスト要素

これらは**動的ROI**で扱います。

### rect_moveによる相対ROI展開

MAA（およびanadenの`pipeline_design`）の`rect_move`は、認識ヒット位置からの相対オフセットで新たなROIを派生させる仕組みです。`vision_engine_design`の`RecognizeSpec`に相当するフィールド:

```rust
// RecognizeSpec.derived_rois — rect_move 相対 ROI 展開
pub struct RecognizeSpec {
    pub templates: Vec<TemplateRef>,
    pub method: MatchMethod,
    pub mask: Option<MaskSpec>,
    pub roi: Option<ScreenRegion>,         // 静的ROI（None=全面）
    pub color_scales: Vec<ColorScale>,
    pub derived_rois: Vec<(String, RectOffset)>, // rect_move 相対ROI展開
}

/// rect_move のオフセット。720p 座標系の整数ピクセル。
pub struct RectOffset {
    pub dx: i32,
    pub dy: i32,
    pub w: u32,
    pub h: u32,
}
```

**使用例**: タイトル画面で「タップして開始」ボタンをアンカー検出し、その下の「ロード領域」を相対ROIで派生させる。`vision_engine_design.roi_scaling`の通り、オフセットも720p座標系の整数ピクセルで記述します。

TOMLパイプライン（`pipeline_design.schema_sketch`）では`action.rect_move`と`derived_rois`で表現します:

```toml
# pipelines/title.toml — 動的ROIの宣言的表現
[task.LoadGame]
base = "TitleScreen"          # アンカー検出設定を継承
state = "Loading"

[task.LoadGame.match]
threshold = 0.90
method = "ccoeff"
templates = ["load_game_area"]

[task.LoadGame.action]
type = "click_self"
rect_move = [10, -5, 0, 0]    # ヒット座標への相対オフセット dx,dy,w,h
```

### 前フレームキャッシュによる位置推定

アンカー検出の高速化として、直前フレームと現フレームのROI比較で「位置がほぼ不変」と判断できれば、再検出をスキップできます。これが`PrevFrameCache`（`BattlefieldMatcher.cpp:372-441`相当）です。

```rust
// PrevFrameCache の概念（vision_engine_design.components PrevFrameCache）
// 直前フレーム ROI と CCOEFF_NORMED 比較で HitCache 判定。
pub struct PrevFrameCache {
    last_roi_gray: Option<image::GrayImage>,
    last_hit: Option<VisionHit>,
}

impl PrevFrameCache {
    /// 現フレームROIと前フレームROIの類似度が閾値以上なら HitCache。
    pub fn check_hit_cache(&self, current_roi: &image::GrayImage, threshold: f32) -> bool {
        match &self.last_roi_gray {
            Some(prev) => {
                // TM_CCOEFF_NORMED で比較（CcoeffRecognizer を再利用）
                let score = ccoeff_normed(prev, current_roi);
                score >= threshold
            }
            None => false,
        }
    }
}
```

`migration_path`段階5で導入予定のこのキャッシュは、戦闘画面のように「毎フレーム呼ばれるが変化が少ない」認識を劇的に高速化します。Orchestrator（`orchestrator.rs:152`）が前フレーム画像を保持し、`recognize`の前にゲートとして挟みます。

---

## 宣言的認識の実例

### なぜ宣言的か

複合認証（OCR・検出→分類→マッチ・動的ROI）は、認識アルゴリズムとパラメータの組合せが複雑です。これを**コードに埋め込む**と、状態追加のたびに再コンパイルが必要になります。MAAは`tasks.json`で**宣言的**にこれらを記述し、状態追加をノーコード化しています。

`current_state_recap`が指摘する通り、anaden現状の`parse_state_from_dir_name`（`template_store.rs:177`）はハードコードで、状態追加にコード変更が必要です。これをTOMLパイプライン（`pipeline_design`）で置き換えます。

### 宣言的OCRタスクの例（将来）

OCR導入後、TOMLでOCRタスクを宣言する例（`pipeline_design.schema_sketch`の`algorithm = "ocr"`拡張）:

```toml
# pipelines/battle.toml — 将来のOCRタスク宣言（設計）
[task.CostDisplay]
algorithm = "ocr"              # OcrRecognizer を選択
state = "InBattle"
roi = [40, 660, 120, 40]       # コスト表示位置の静的ROI

[task.CostDisplay.ocr]
expected = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"]
replace = [["O", "0"], ["l", "1"]]  # よくある誤認識を補正
trim = true                    # 前後の空白除去

[task.CostDisplay.action]
type = "do_nothing"            # 認識結果は内部状態として保持

[task.CostDisplay.transition]
next = ["#next"]
```

`algorithm`フィールドは文字列→enum（`AlgorithmType`）にデシリアライズし、未知値はエラー（`algorithm_field`設計、MAA `AsstTypes.h:453-475`相当）。各`algorithm`で許可されるサブテーブル（`match`/`ocr`/`feature`）を`serde`の`untagged enum`で表現し、不一致はロード時エラーにします。

### 宣言的複合認証の例

戦闘画面の複合認証（アンカー検出→相対ROI→色分類）もTOMLで宣言:

```toml
# pipelines/battle.toml — 複合認証の宣言的表現（設計）
[task.BattleAnchor]
algorithm = "match_template"
state = "InBattle"
roi = [20, 640, 80, 60]        # コスト表示枠（アンカー）

[task.BattleAnchor.match]
threshold = 0.85
method = "ccoeff"
templates = ["cost_frame"]

[[task.BattleAnchor.color_scale]]  # 枠が点灯色かでF1補強
lower = [180, 160, 40]
upper = [255, 220, 90]

[task.BattleAnchor.action]
type = "do_nothing"
rect_move = [100, 0, 60, 30]   # アンカー右に数値ROIを派生

[task.BattleAnchor.transition]
next = ["CostDisplay#next"]
```

この宣言だけで「アンカー検出→色で点灯確認→右側の数値ROI派生」という複合認証が実行され、状態追加にコード変更は不要です。

### 継承による認識設定の再利用

`pipeline_design.inheritance`の通り、`base`フィールドで認識設定を継承できます。共通のマスク・色スケール・methodを親タスクにまとめ、子タスクで`roi`/`threshold`だけ上書きすることで、宣言が重複しません。MAAの`baseTask`（`TaskData.cpp:70-102`）をRustの`Option`フィールド単位フォールバックで実装します。

---

## anadenへの導入ロードマップ

`migration_path`に基づく、高度な認識スタックの段階的導入順序:

| 段階 | 内容 | 本ページとの関係 |
|------|------|-----------------|
| 1 | 解像度正規化+ROI導入 | 動的ROIの土台（720p座標系統一） |
| 2 | CCOEFF_NORMED化 | 複合認証のマッチ本体 |
| 3 | 宣言的パイプライン（TOML） | OCR・複合認証の宣言的記述 |
| 4 | マスク+色F1 | 色での状態分類（点灯/消灯） |
| 5 | 前フレームキャッシュ+PlanCache | 動的ROIの高速化 |
| 6 | FFT/ONNX（将来） | OCR・深層学習検出/分類 |

段階1-5で**OCRなし**の複合認証スタックが完成し、段階6で必要に応じてOCRと深層学習を追加します。各段階で`cargo nextest run`（[[Quick-Start]]参照）で既存テストが壊れないことを確認しながら、`GameState`/`GameStateMachine`/`Orchestrator`は維持します。

> **相互リンク**: [[Device-Notes]]（Pixel 7a等の実機解像度と720p正規化）、[[Home]]（Wiki全体構成）。

---

## まとめ

MAAの高度な認識スタックは、単一テンプレートマッチの限界を3つの方向で突破しています:

1. **OCR（PaddleOCR/ONNX）**: 可変テキストの読み取り。anadenは対象画面が出るまで導入見送り。
2. **複合認証（検出→分類→マッチ）**: 戦闘画面の構造理解。anadenはCCOEFF+マスク+色F1+ROI展開+前フレームキャッシュの組合せで実現し、深層学習は後回し。
3. **動的ROI決定（rect_move・前フレームキャッシュ）**: 位置変動要素の追従。anadenは720p基準座標系で宣言的に記述。

これらはすべて**宣言的パイプライン（TOML）**で表現し、状態追加をノーコード化します。anadenの堅牢な資産（`SceneDetector`の投票制、`GameState`enum、OrchestratorのSense→Think→Actループ）は維持したまま、認識アルゴリズム層だけ段階的にMAAの技法へ差し替える方針です。
