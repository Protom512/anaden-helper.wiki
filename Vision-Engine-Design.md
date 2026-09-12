# anaden-vision 再設計図（認識エンジン・戦略パターン）

> **現況メモ (2026-09-13)**: 本ページの移行は完了しており、ccoeff 戦略・720p 正規化・
> `template_quality` 品質検証（stddev / needle-roi fit・Issue #184/#187）が現行実装です。
> 文中の `orchestrator.rs` / `state_machine` への言及は当時の旧実装（Issue #188 で削除済み・
> 現行は `pipeline_runner` + `pipeline_driver` の単層構成）への歴史的参照です。

このページは `anaden-vision` クレートの認識エンジンを、現状の「SSE のみ・画面全面走査」設計から、MAA（MaaAssistantArknights）の `TM_CCOEFF_NORMED` + マスク 3 経路 + 色 F1 の技法を忠実に取り入れた**Strategy パターンの VisionEngine**へ再設計する設計図です。

このページでわかること:

- anaden 現状の `matcher.rs:72` の「SSE Normalized のみ」がなぜ致命的か（`current_state_recap`）
- `VisionEngine` / `Recognizer` trait の全体構成と各コンポーネントの責務（`vision_engine_design`）
- ROI・座標系を 720p 基準に統一する解像度設計（`resolution_design`）
- opencv crate 主軸 + 純 Rust フォールバックのハイブリッド判断（`opencv_decision`）
- SSE 方式から段階的に CCOEFF・TOML パイプラインへ移行する 6 段階の道筋（`migration_path`）

> 関連: [[Architecture]]（全体構造）, [[Design-Decisions]]（設計判断の根拠）, [[Template-Guide]]（テンプレート運用）, [[Future-Ideas]]（将来の拡張）, [[Device-Notes]]（デバイス解像度）, [[Quick-Start]]（利用開始）, [[Home]]

---

## TL;DR（結論先）

| 軸 | 現状 | 再設計後 |
|---|---|---|
| マッチアルゴリズム | `imageproc::SumOfSquaredErrorsNormalized`（`matcher.rs:72`） | `TM_CCOEFF_NORMED` 固定（MAA `Matcher.cpp:188`） |
| 色情報 | `to_luma8` で破棄（`matcher.rs:67`） | RGB 3ch の CCOEFF + 色 F1 乗算で保持 |
| 走査範囲 | 毎回画面全面・テンプレごとに resize 繰返し（`scene_detector.rs:80-92`） | ROI 局所化 + haystack 前処理 1 回化 |
| 座標系 | 実機フル解像度（`orchestrator.rs:152`） | **720p 基準**（MAA 互換 `AsstTypes.h:28-29`） |
| タスク定義 | コード・ファイル名ハードコード（`template_store.rs:177`） | TOML 宣言的パイプライン（base 継承） |
| OpenCV 依存 | 純 Rust のみ | **opencv crate 主軸 + 純 Rust フォールバック**（feature flag） |

最大効果は**段階1（720p 正規化 + ROI 導入、依存追加なし）**と**段階2（CCOEFF_NORMED 化）**にあり、FFT/スパース高速経路（`MaskedCcoeffMatcher.cpp`）は ROI 後のボトルネック次第で段階導入する。

---

## 1. 現状の整理（なぜ再設計が必要か）

### 1.1 認識アルゴリズムの根本的差異

anaden は現在 `imageproc` の **SumOfSquaredErrorsNormalized** 1 択（`matcher.rs:72`）で、MAA が全マッチで使う `TM_CCOEFF_NORMED`（`Matcher.cpp:188`）とは根本的に異なる。

```cpp
// src/MaaCore/Vision/Matcher.cpp:187-188
// 現在の全マッチは TM_CCOEFF_NORMED 使用
int match_algorithm = cv::TM_CCOEFF_NORMED;
```

| 性質 | SSE（現状） | CCOEFF_NORMED（MAA） |
|---|---|---|
| 輝度シフト耐性 | なし（即不一致） | あり（平均除去） |
| コントラスト耐性 | なし | あり（分散正規化） |
| 照明変動への強さ | 弱い | 強い |

CCOEFF はテンプレートと画像**双方の平均を引いて分散で正規化**するため輝度・コントラスト不変となり、`scene_detector.rs:35` の `0.95` のような厳しい閾値が両極端に陥りにくい。これを `imageproc` 単独で書くと、平均除去・分散正規化・mask 付き積和・minMaxLoc 相当を全部自前実装することになりバグと精度の落とし穴が大きい。

### 1.2 非効率と機能欠如

- `to_luma8` で RGB を捨てる（`matcher.rs:67-68`）→ 色での識別不可
- ROI 制限なし、毎回画面全体（1080x2400 等）を全テンプレート分だけ走査（`scene_detector.rs:80-92`）
- haystack のグレースケール化と `resize_exact` を**テンプレートごとに毎回**繰り返す（`matcher.rs:67`）
- マスク・色数え（F1）・FFT 高速経路・特徴点・宣言的タスク定義のいずれも欠如
- 状態追加のたびにコード変更と再コンパイルが必要

### 1.3 維持すべき資産

一方で堅牢な再利用資産もある:

- `TemplateMatcher` のクリーンな API 設計
- `MatchConfidence` の型安全閾値比較
- `SceneDetector` の投票制誤検出抑制（`scene_detector.rs:31-156`）
- `GameState` enum と `GameStateMachine` のループ検出
- `Orchestrator` の Sense→Think→Act ループ構造（`orchestrator.rs:152`）
- 純 Rust 依存でクロスプラットフォーム配布が容易

> **設計方針**: 認識アルゴリズム層だけを差し替え、上記資産は維持する。純 Rust 実装は opencv 導入後もフォールバックとして残す価値がある。

---

## 2. 解像度設計（`resolution_design`）

### 2.1 720p 基準座標系

`1280x720`（720p, 16:9）を全座標系の基準とする。MAA と完全に同一（`AsstTypes.h:28-29`: `WindowWidthDefault=1280, WindowHeightDefault=720`）を採用し、テンプレート画像・ROI・`rect_move` オフセット・`color_scale` 領域をすべてこの解像度の座標で定義する。これにより MAA の resource 画像や tasks.json の roi 値を直接参照・比較できる知的資産互換性が得られる。

現状の「フル解像度の `DynamicImage` を毎フレーム detect_scene に渡す」（`orchestrator.rs:152`）設計は廃止し、認識パイプライン入口で必ず 720p へ正規化する。

### 2.2 スケーリング方式

MAA `ControlScaleProxy.cpp:44-58` の比ベース軸選択ロジックを移植する。

```rust
// 720p 基準へのスケール決定（MAA ControlScaleProxy.cpp:44-58 相当）
fn base_scale(device_w: u32, device_h: u32) -> f64 {
    let base_ratio = 1280.0 / 720.0;          // 1.78
    let cur_ratio  = device_w as f64 / device_h as f64;
    // 横長(cur_ratio >= base_ratio)なら高さ基準、そうでなければ幅基準
    if cur_ratio >= base_ratio {
        device_h as f64 / 720.0               // 高さ基準
    } else {
        device_w as f64 / 1280.0              // 幅基準
    }
}
```

実機がどんな解像度でも画像は常に基準サイズに収まる。Pixel 7a（1080x2400, 比約 2.22）は基準比（1.78）より横長なので**高さ基準**: scale = 2400/720 = 3.333。

```rust
// ダウンサンプリング（MAA は INTER_AREA、Rust では Lanczos3 が最もエイリアス抑制が強い）
use image::imageops::FilterType;
let normalized = image::imageops::resize(
    &capture, 324, 720, FilterType::Lanczos3, // 高さ720固定、幅は実機比
);
```

推奨は **MAA 互換（高さ 720 固定、幅は `cur_ratio*720` のレターボックス扱い）**。入力座標（クリック/スワイプ）は基準座標 × scale で実機座標へ逆スケールし下位コントローラへ委譲する。

### 2.3 テンプレートと ROI の運用

- テンプレート画像は 720p キャプチャから切り出し（`templates/scenes/<state>/`）
- ROI も `pipelines/*.toml` の `roi=[x,y,w,h]` は 720p 座標
- 多スケール（ピラミッド）マッチは MAA ノウハウでも「mask + ROI で不要になることが多い」とされ、anaden では**初期は単一スケール**で開始
- `TemplateEntry` を「画像ローダー」に専念させ、`RecognizeSpec`（method/threshold/mask/color_scale）は `TaskDef` 側に持たせる分離設計（単一責任）

---

## 3. VisionEngine の trait 設計（`vision_engine_design`）

### 3.1 Strategy パターンの全体像

MAA `VisionHelper.cpp:128-143` 相当の共通コンテキストと、認識アルゴリズム別生成（`TaskData.cpp:483-503` 相当）を Rust の Strategy パターンで表現する。

```rust
// anaden-vision/src/engine.rs

use anaden_core::{GameState, MatchConfidence, ScreenRegion};

/// 1件の認識ヒット。MAA HitDetail / MatchResult に相当。
#[derive(Debug, Clone)]
pub struct VisionHit {
    pub region: ScreenRegion,                   // 基準解像度(720p)座標
    pub score: MatchConfidence,                 // 最終合成スコア
    pub state: GameState,                       // 由来タスクが紐付ける状態
    pub shape_score: MatchConfidence,           // CCOEFF 成分(debug)
    pub color_score: Option<MatchConfidence>,   // 色 F1 成分(debug)
}

/// 認識に必要な前処理済み画像バッファ。
/// haystack の to_luma8/resize を「テンプレートごとに毎回」(matcher.rs:67 現状の非効率)
/// ではなく1回で保持する。
pub struct VisionContext<'a> {
    pub full_rgb: &'a image::DynamicImage,      // 基準解像度へ縮小済み(Lanczos3)
    pub gray: image::GrayImage,                 // 1回だけ to_luma8
    pub roi_cache: std::collections::HashMap<RoiKey, image::DynamicImage>,
}

/// 認識アルゴリズムの戦略 trait。
/// MAA の algorithm 別生成(TaskData.cpp:483-503)に相当。
pub trait Recognizer {
    /// 1テンプレートあたり最良1件を返す(MAA find_first の1テンプレ分)。
    fn recognize(&self, ctx: &VisionContext, spec: &RecognizeSpec) -> Option<VisionHit>;
    /// 複数候補(NMS 後)を返す。MultiMatcher 相当。
    fn recognize_all(&self, ctx: &VisionContext, spec: &RecognizeSpec) -> Vec<VisionHit>;
}
```

### 3.2 宣言的パラメータ（RecognizeSpec）

`MatcherConfig::Params`（`MatcherConfig.h:13-24`）相当のパラメータを Rust の enum で表現する。

```rust
/// 宣言的タスクから来る認識パラメータ。
#[derive(Clone)]
pub struct RecognizeSpec {
    pub templates: Vec<TemplateRef>,            // (名前, 個別閾値) のリスト。初ヒットで打切
    pub method: MatchMethod,                    // Ccoeff | RgbCount | HsvCount | PureColor
    pub mask: Option<MaskSpec>,                 // GrayRange/ColorRange 和集合 + close
    pub roi: Option<ScreenRegion>,              // None なら全面(MAA 互換、ただし推奨は局所)
    pub color_scales: Vec<ColorScale>,          // 色 F1 用(空なら F1 無効)
    pub derived_rois: Vec<(String, RectOffset)>,// rect_move 相対 ROI 展開
}

#[derive(Clone, Copy)]
pub enum MatchMethod { Ccoeff, RgbCount, HsvCount, PureColor }

pub enum MaskSpec {
    GrayRanges(Vec<(u8, u8)>, bool /*with_close*/),
    ColorRanges(Vec<([u8;3],[u8;3])>, bool),
}
```

`MatchMethod` は MAA `AsstTypes.h:557-563, 712-731` の `MatchMethod` enum（Ccoeff/RGBCount/HSVCount）に対応する。

### 3.3 CCOEFF_NORMED 経路セレクタ

MAA が真に差別化しているのは OpenCV の遅さを回避するための 3 経路切替（`MaskedCcoeffMatcher.cpp:173-201`）だ。これを経路 enum に抽象化する。

```rust
/// CCOEFF_NORMED 実装の経路セレクタ。
/// MAA should_fallback_to_opencv(MaskedCcoeffMatcher.cpp:173)相当。
pub enum CcoeffPath { OpenCv /*密 mask*/, Sparse /*薄 mask*/, Fft /*中間*/, NoMask }

fn select_path(mask: &Option<MaskSpec>, result_positions: usize, mask_pixels: usize) -> CcoeffPath {
    match mask {
        None => CcoeffPath::NoMask,
        // スパース条件: MAA MaskedCcoeffMatcher.cpp:251-254
        Some(_) if mask_pixels < 2000 && result_positions < 1000 => CcoeffPath::Sparse,
        // anaden は初期は OpenCV フォールバック優先(ノウハウ: Windows で K*result<2.5e7)
        _ => CcoeffPath::OpenCv,
    }
}
```

| 経路 | 条件（MAA 準拠） | anaden での実装 |
|---|---|---|
| `NoMask` | mask なし | opencv `matchTemplate`、または純 Rust CCOEFF |
| `OpenCv` | 密 mask（`MaskedCcoeffMatcher.cpp:173-201`） | opencv `match_template_with_mask` |
| `Sparse` | K<2000 かつ K*result<3e7（`MaskedCcoeffMatcher.cpp:251-254`） | `Vec<(dx,dy,[f32;3])>` 直積算、自動ベクトル化 |
| `Fft` | 中間サイズ | realfft、I_sq_sum チャネル和線形性最適化を移植 |

### 3.4 テンプレ別閾値と初ヒット打切

MAA `Matcher.cpp:36, 83-91` の「テンプレート別閾値で最初のヒットを採用」をそのまま表現する。

```rust
/// テンプレ別閾値 + 初ヒット打切。MAA Matcher.cpp:36,83-91 そのまま。
pub fn match_multi_templates<R: Recognizer>(
    r: &R, ctx: &VisionContext, spec: &RecognizeSpec,
) -> Option<VisionHit> {
    for tmpl in &spec.templates {
        if let Some(hit) = r.recognize(ctx, &spec_for(tmpl)) {
            if hit.score.exceeds_threshold(&tmpl.threshold) {
                return Some(hit); // 初ヒットで即 return
            }
            // 閾値未満は continue(次テンプレート)
        }
    }
    None
}

/// NaN 弾き + minMaxLoc 相当。MAA Matcher.cpp:31 の二重防御。
fn best_loc(score_map: &[f32]) -> Option<(usize, usize, f32)> {
    score_map.iter().enumerate()
        .filter(|(_, &v)| v.is_finite() && (0.0..=1.0+1e-5).contains(&v))
        .max_by(|(_, a), (_, b)| a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal))
        .map(|(i, &v)| (i, i, v))
}
```

NaN 弾きは必須。FFT 経路は CV_64F で `patchNaNs` が使えず `compare(CMP_NE)` で NaN 検出する（`MaskedCcoeffMatcher.cpp:388-390`）、かつ `Matcher.cpp:31` の `inRange` でも二重防御している。

### 3.5 コンポーネント構成

| コンポーネント | 責務 | MAA 参照 |
|---|---|---|
| `CcoeffRecognizer` | CCOEFF_NORMED 本体、経路選択内包、初ヒット打切 | `Matcher.cpp:187-188, 221-285`, `MaskedCcoeffMatcher.cpp:173-201` |
| `MaskBuilder` | GrayRange/ColorRange の inRange + bitwise_or 和集合 + optional close | `Matcher.cpp:190-219`, `AsstTypes.h:557-563` |
| `ColorCountScorer` (F1) | RGB/HSV 色域 F1(2tp/(tp+fp+fn)) を CCOEFF 結果に乗算 | `Matcher.cpp:287-323`, `Matcher.cpp:175-181` |
| `RoiCropper` / `RectMove` | ROI 局所化、rect_move で子 ROI 派生 | `BattlefieldMatcher.cpp:93-156` |
| `TemplatePlanCache` | テンプレ前処理を LRU + 64MB + revision でキャッシュ | `MaskedCcoeffMatcher.h:50`, `MaskedCcoeffMatcher.cpp:38-52` |
| `SceneVoter`（既存維持） | 複数テンプレ結果を投票で GameState 確定 | `scene_detector.rs:31-156`（anaden 独自） |
| `PrevFrameCache`（将来） | 前フレーム ROI マッチで HitCache 判定、重い認識スキップ | `BattlefieldMatcher.cpp:372-441` |

### 3.6 データフロー

```mermaid
flowchart TD
    A[orchestrator ループ<br/>orchestrator.rs:152] --> B[ScreenScaler<br/>720p Lanczos3 縮小]
    B --> C[VisionContext 構築<br/>full_rgb + gray を1回生成]
    C --> D{PrevFrameCache<br/>HitCache?}
    D -->|ヒット| R[早期リターン]
    D -->|ミス| E[RoiCropper<br/>ctx.roi_cache から取得]
    E --> F[CcoeffRecognizer.recognize<br/>経路選択]
    F --> G[MaskBuilder<br/>spec.mask から生成]
    G --> H[TemplatePlanCache<br/>テンプレ前処理取得/ビルド]
    H --> I[CCOEFF score_map<br/>best_loc NaN 弾き]
    I --> J{color_scales<br/>空でない?}
    J -->|はい| K[ColorCountScorer<br/>F1 乗算]
    J -->|いいえ| L[match_multi_templates<br/>閾値判定・初ヒット]
    K --> L
    L --> M[RectMove<br/>子 ROI 派生]
    M --> N[SceneVoter<br/>投票で GameState 確定]
    N --> Z[orchestrator へ返却]
```

ROI は常に 720p 基準座標系で宣言し、実機解像度には持ち出さない（MAA 設計の核心: Controller 層で ROI をスケールせず、Vision は縮小済み画像上の論理 ROI を扱う）。`VisionHit.region` は基準座標のままで GameState に紐付き、Act 層（クリック等）だけが実機座標へ逆スケールする。

---

## 4. OpenCV 依存の判断（`opencv_decision`）

### 4.1 ハイブリッド方針

**推奨: ハイブリッド** — 共通 CV プリミティブは `image`/`imageproc`（純 Rust）維持、CCOEFF_NORMED マッチ本体は opencv crate（本家バインディング）を主軸とし、opencv 不可環境のために自前 Rust CCOEFF フォールバックを同 API で裏側に置く。

```toml
# anaden-vision/Cargo.toml
[dependencies]
image = { workspace = true }
imageproc = { workspace = true }

[dependencies.opencv]
version = "0.x"
optional = true
default-features = false
features = ["imgproc"]

[features]
default = []                       # 純Rust のみ。CI/クロスビルドはこれで回す
vision-opencv = ["dep:opencv"]     # 本命経路。配布用リリースはこれをオン
```

### 4.2 判断の根拠

anaden の最も致命的な弱点は `matcher.rs:72` の「SSE Normalized のみ」である点。MAA は全マッチを `cv::TM_CCOEFF_NORMED`（`Matcher.cpp:188`）に固定し、テンプレート/画像双方の平均を引くことで輝度・コントラスト不変を実現している。

一方 MAA が真に差別化している FFT/スパース自前経路（`MaskedCcoeffMatcher.cpp`）は、anaden は**まだ ROI すらなく画面全体を走査する段階**であり、まずは「ROI 絞り + OpenCV CCOEFF_NORMED」で 1〜2 桁の改善を確実に取るのが現実的。fft/スパース最適化は ROI 導入後のボトルネック次第で段階的に自前実装に切り替える。

feature flag で純 Rust フォールバックを持つ構成なら、Windows 配布（主要ターゲット）では OpenCV のネイティブ dll 同梱で最高精度を得つつ、ネイティブ依存を避けたい CI/クロスビルドでは自前経路で動く堅牢さが両立できる。

### 4.3 フォールバック挙動

opencv feature 無効時、または実行時に OpenCV ロード失敗を検出した場合は純 Rust の `CcoeffNoMask` 実装に自動降格する。この自前実装は「グレースケール化せず RGB 3 チャネルで平均を引き分散で正規化する CCOEFF_NORMED」（imageproc の SSE ではない）を書き、最低限 MAA の精度優位性（輝度シフト耐性）だけは確保する。mask 付き/FFT 経路は純 Rust フォールバックでは「mask=全面有効 = マスク無し」として振る舞い、未実装を表明するのではなく動作は継続する（精度は落ちるが停止しない）。

### 4.4 リスクと対策

| リスク | 対策 |
|---|---|
| opencv crate の Windows ビルド環境（vcpkg/CMake/PATH）が初期障壁 | CI/クロスビルドは default features（純 Rust）で隔離 |
| `match_template_with_mask` は MAA が「遅い、特に Android」と評価（matcher-core summary） | ROI 絞りで相殺、**ROI 必須セット**で導入 |
| 薄い mask の輪郭マッチ（基建系）で MAA 並み速度が出ない期間 | まず色 F1 + ROI で要件を満たせるか検証が先 |
| `Mat` と `DynamicImage` の往復変換コスト | ROI crop 済みの小領域を opencv に渡し変換は ROI サイズ分で済ませる |
| edition 2024 + 最新 image に対する opencv crate の MSRV 整合性 | 導入時に Rust 版を確認 |

---

## 5. MAA 技法の anaden 型へのマッピング（`matcher-core`）

### 5.1 マスク生成（GrayRange/ColorRange の和集合 + close）

MAA `Matcher.cpp:190-219` の `calc_mask` ラムダを Rust に移植する。

```rust
// MaskBuilder: GrayRange/ColorRange の inRange + bitwise_or 和集合 + optional close
// MAA Matcher.cpp:190-219 相当
pub fn build_mask(
    templ: &image::RgbImage,
    gray_ranges: &[(u8, u8)],
    color_ranges: &[([u8;3], [u8;3])],
    with_close: bool,
) -> GrayImage {
    let mut mask = GrayImage::from_pixel(w, h, Luma([0u8]));
    // GrayRange: MAA Matcher.cpp:196-203 (cv::inRange on templ_gray)
    for &(lo, hi) in gray_ranges {
        or_into_mask(&mut mask, |p| in_range_gray(p, lo, hi));
    }
    // ColorRange: MAA Matcher.cpp:204-212 (cv::inRange on templ BGR)
    for &(lo, hi) in color_ranges {
        or_into_mask(&mut mask, |p| in_range_color(p, lo, hi));
    }
    // optional 3x3 MORPH_CLOSE: MAA Matcher.cpp:214-217
    if with_close { morphology_close(&mut mask, 3); }
    mask
}
```

注意点（gotcha）: match 用の `mask_ranges` は BGR（`image_match`/`templ_match`）の ColorRange として扱われる（`Matcher.cpp:225`）。GrayRange は `templ_gray`/`image_gray` に適用される。

### 5.2 色 F1 数え上げ

HSV/RGB 色空間で指定色域のアクティブ画素を数え、ウィンドウごとの F1 スコアを CCOEFF 結果に掛ける（`Matcher.cpp:287-323`）。

```rust
// ColorCountScorer: 形状 ccoeff × 色 F1 の合成
// MAA Matcher.cpp:287-323 相当
pub fn color_f1(
    image_active: &GrayImage,
    templ_active_pixel_count: usize,  // tp_fn (MAA Matcher.cpp:300 countNonZero)
) -> ImageBuffer<Luma<f32>> {
    // sum_active: image_active の積分図でウィンドウ和を一度に算出
    //   MAA Matcher.cpp:305-312 (cv::integral)
    let integral = integral_image(image_active);
    // tp: TM_CCORR による共起画素数 (MAA Matcher.cpp:300-302)
    //   => cv::matchTemplate(image_active, templ_active, TM_CCORR)
    // count_result = 2*tp / (sum_active + tp_fn) が F1 (MAA Matcher.cpp:316)
    // 最終 matched = matched * count_result  (MAA Matcher.cpp:322)
    // pure_color なら matched = 1.0 (MAA Matcher.cpp:318-320)
}
```

輝度だけの ccoeff では色相の違いを区別できず、赤ボタンと青ボタンを誤認する。色域の F1 を掛けることで形状マッチに色制約を加え、誤検出を減らす。HSV は `Matcher.cpp:175-181` で BGR→HSV 変換を 1 回だけ計算し再利用する。

### 5.3 スパース・FFT 高速経路（将来対応）

スパース経路（`MaskedCcoeffMatcher.cpp:251-309`）と FFT 経路（`MaskedCcoeffMatcher.cpp:311-399`）の移植要点:

```rust
// スパース経路: 非零画素だけを直接相関和として畳み込む
// 条件 K<2000 && K*result<3e7 (MaskedCcoeffMatcher.cpp:251-254)
struct SparseEntry { dx: i32, dy: i32, t_prime: [f64; 3] }

// FFT 経路: 最も価値のある最適化は I_sq_sum のチャネル和線形性
// Σ_c(M⋆I_c²) = M⋆(Σ_c I_c²) で I_sq_sum を1回の FFT で済ませる
// (MaskedCcoeffMatcher.cpp:357-361) — 必ず移植する
```

分散計算は `f64` で行い catastrophic cancellation を防ぐ（`MaskedCcoeffMatcher.cpp:256-297` の設計を維持）。MAA は `CV_64F` で計算し最後に `convertTo`（`MaskedCcoeffMatcher.cpp:396-398`）する。FFT は `realfft` を使い（rustfft より実数 FFT で省メモリ）、テンプレート側スペクトルを `TemplatePlanCache` でキャッシュ再利用する。

### 5.4 TemplatePlanCache（LRU + revision）

テンプレート側の FFT/スパース前処理をキャッシュする（`MaskedCcoeffMatcher.h:50`, `MaskedCcoeffMatcher.cpp:38-52`）。

- **LRU + サイズ上限（64MB）**: `lru` crate で実装
- **revision 一括無効化**: リソース revision が変わると全キャッシュクリア（ホットリロード対応）
- **キーはリソース名**: `cv::Mat` はハッシュ不可なので `templ_name + revision` でキー生成（`MaskedCcoeffMatcher.cpp:63-76` の FNV-1a は anaden では不要）

---

## 6. 移行パス（`migration_path`）

現状の SSE 方式から段階的に移行する。各段階で `cargo nextest run` で既存テストが壊れないことを確認しながら、認識アルゴリズム層だけ差し替え、`GameState`/`GameStateMachine`/`Orchestrator` は維持する。

### 段階 1: 解像度正規化と ROI 導入（最大効果・依存追加なし）

- `ScreenScaler` を追加し、orchestrator がキャプチャを 720p へ Lanczos3 縮小（`orchestrator.rs:152` のフル解像度渡しを廃止）
- `VisionContext` で haystack の gray/rgb を 1 回だけ生成、テンプレートごとの `to_luma8`/`resize` 繰返し（`matcher.rs:67`）を排除
- `TemplateStore` の `TemplateEntry` に metadata を持たせず、`TaskDef` 側に spec を持たせる分離設計へ
- pipeline TOML の roi を読んで `RoiCropper` で局所走査化

> これだけで**テンプレート数比例の線形遅延が大幅改善**。

### 段階 2: CCOEFF_NORMED 化（opencv feature flag）

- `anaden-vision/Cargo.toml` に optional な opencv 依存を追加
- `CcoeffRecognizer` を `opencv::imgproc::TM_CCOEFF_NORMED` で実装
- `VisionEngine` trait で Strategy 化し、`#[cfg(feature)]` で純 Rust フォールバック（自前 CCOEFF）と切替
- `matcher.rs:72` の SSE は廃止。`SceneDetector` の投票制（`scene_detector.rs:31-156`）はそのまま活きる

> この時点で**照明変動耐性が MAA 並み**になる。

### 段階 3: 宣言的パイプライン（task.toml）とノーコード状態追加

- `serde` + `toml` で `TaskDef` を読み込み、base 継承・algorithm 別バリアント・action/next を実装
- `parse_state_from_dir_name`（`template_store.rs:177`）のハードコードを TOML の state フィールドへ移行
- `deny_unknown_fields` で ASST_DEBUG `syntax_check`（`TaskData.cpp:1060-1171`）相当をロード時に実装

TOML 採用の理由: workspace が既に `toml 0.8` を依存に持ち追加依存ゼロ、コメント（`#`）で日本語意図メモが残せる、配列入れ子（MAA `colorScales [[[0,0,0],[0,0,255]]]` 等）を `[[task.x.color_scale]]` でフラット化できる。継承は base フィールド 1 つに集約（MAA `TaskData.cpp:413-435` の 3 種を簡素化）、`@` プレフィックスは「テーマ別オーバーレイ」として別ファイル上書きマージで表現する。

```toml
# pipelines/title.toml — 実例
[task.TitleScreen]
algorithm = "match_template"
state = "TitleScreen"
roi = [520, 320, 240, 80]   # 720p 座標。全面でなく ROI

[task.TitleScreen.match]
threshold = 0.85
method = "ccoeff"
templates = ["title_center", "tap_to_start"]  # いずれか1つでヒット

[[task.TitleScreen.color_scale]]
lower = [200, 180, 60]      # タイトル特有の色で F1 補強
upper = [255, 230, 120]

[task.TitleScreen.transition]
next = ["LoadGame"]
post_delay_ms = 500

# 継承の例(MAA baseTask 相当)
[task.LoadGame]
base = "TitleScreen"        # roi/action/mask を引き継ぎ
state = "Loading"           # state だけ上書き
```

### 段階 4: マスクと色 F1（精度の仕上げ）

- `MaskBuilder`（GrayRange/ColorRange 和集合 + close）と `ColorCountScorer`（F1 乗算）を追加
- 色での識別（ボタン点灯/消灯等）が可能に
- MAA `Matcher.cpp:190-219, 287-323` を忠実移植

### 段階 5: 前フレームキャッシュと TemplatePlanCache（最適化）

- Orchestrator が前フレーム画像を保持し HitCache ゲートで重い認識をスキップ（`BattlefieldMatcher.cpp:372-441`）
- テンプレート前処理の LRU + revision キャッシュ（`MaskedCcoeffMatcher.h:50`）で繰返しマッチを高速化

### 段階 6（将来オプション）: FFT/スパース高速マスク経路と ONNX 層

- ボトルネックが残る場合のみ `realfft` で自前 FFT マスク付き CCOEFF（`I_sq_sum` チャネル和線形性最適化を必ず移植）
- BattlefieldDetector/Classifier 相当の YOLO/CNN は anaden 対象画面で必要になるまで導入しない

---

## 7. まとめ

anaden-vision の再設計の核心は 3 点:

1. **アルゴリズム**: SSE → `TM_CCOEFF_NORMED`（MAA `Matcher.cpp:188`）で輝度・コントラスト不変を実現
2. **座標系**: 実機フル解像度 → 720p 基準（MAA `AsstTypes.h:28-29`）で ROI・テンプレ・rect_move を統一
3. **定義**: コード・ファイル名ハードコード → TOML 宣言的パイプラインで状態追加のノーコード化

OpenCV は `vision-opencv` feature で主軸に据えつつ、純 Rust フォールバックを同 API で裏側に置くハイブリッド構成で、Windows 配布の最高精度と CI/クロスビルドの堅牢さを両立する。FFT/スパース高速経路は段階 6 まで後回しでよく、まずは段階 1（ROI + 720p）と段階 2（CCOEFF）で確実な改善を取る。

> 次のステップ: [[Quick-Start]]（ビルドと実行手順）, [[Declarative-Tasks-Design]]（TOML 完全スキーマ）, [[Design-Decisions]]（設計判断の根拠一覧）
