# Template Studio Guide（anaden-studio）

anaden-studio はゲーム画面のテンプレート作成・バッチ評価・パイプライン実行・履歴管理を行う統合デスクトップ GUI ツールです（eframe / egui ベース）。

スクリーンショット上でマウスドラッグして関心領域（ROI）を選ぶと、その ROI 候補が「正例（同じ画面状態）」と「負例（別画面状態）」の参照画像群に対してどれだけ識別できるかをリアルタイムにスコア化します。識別マージンを見ながら ROI を調整し、良ければ PNG 画像と TOML メタデータの対でテンプレートとして保存できます。さらにライブ ADB 接続で実機画面を取り込みながら作成したり、作成済みテンプレート群をテスト画像に一括適用して混同行列で精度を評価したりする機能、GUI 上からパイプライン戦略を選択して実行・リアルタイムログ監視・実行履歴を管理する機能を備えています。

認識エンジンは `VisionEngine` trait 経由で差し替え可能（正規化 SSE / TM_CCOEFF_NORMD）で、座標はすべて 720p（幅 1280）基準に正規化されます。

このページでわかること:

- anaden-studio の起動方法と各機能モードの切り替え
- ROI ドラッグ選択から正例／負例フォルダ読込、ライブスコア・判定マージンまでの作成フロー（`app.rs`）
- ヒートマップ可視化と最良マッチ位置算出の仕組み（`app.rs`, `canvas.rs`）
- テンプレート保存の PNG+TOML 形式・状態選択・閾値自動算出（`app.rs`, `library.rs`）
- バッチ評価モードの混同行列と、テストフォルダの `<label>/画像` 構成（`batch.rs`）
- ライブ ADB の serial 入力・開始／停止・固定とワーカースレッド設計（`source.rs`）
- **パイプラインランナー（Runner）**: 戦略選択からの CLI 実行、プロセス起動・協調的キャンセル（`runner.rs`, `childproc.rs`）
- **リアルタイムログビューア（Log View）**: stdout/stderr 独立スレッド読み出し、ログレベル色分け、自動スクロール（`log_view.rs`）
- **実行履歴（Run History）**: 実行結果（成功/失敗/中断/終了コード/所要時間）の JSONL 永続化と一覧表示（`history.rs`, `history_ui.rs`）
- 720p 基準正規化で異解像度端末でも ROI 定義を使い回す仕組み（`scale.rs`）
- 日本語フォント（NotoSansJP）のバンドルと文字化け対策（`main.rs`）

> 関連: [[Template-Guide]]（CLI ベースの収集手順）, [[Architecture]]（全体構造）, [[Vision-Engine-Design]]（VisionEngine trait の設計）, [[Design-Decisions]]（設計判断の根拠）, [[Device-Notes]]（Pixel 7a の解像度）, [[Quick-Start]]（ビルド手順）, [[Home]]

---

## 起動と基本

```bash
cargo run --bin anaden-studio
```

ウィンドウサイズは **1200×800** で開きます（`main.rs:20`）。タイトルバーは「anaden-studio — テンプレート作成」。起動時に `setup_japanese_fonts` で日本語フォントを登録します（`main.rs:30`）。

上部にモード切替バーがあり「✏️ 作成（Authoring）」と「📊 バッチ評価（Batch）」を切り替えます（`app.rs:228-229`）。

作成モードは下記の構成です:

- **左サイドパネル**: 操作ボタン・識別力サマリ・ライブ ADB・保存セクション
- **中央キャンバス**: 画像表示と ROI 選択

初回状態のステータスは「スクリーンショットと正例/負例フォルダを読み込んでください」（`app.rs:127`）。

---

## 作成モード: ROI 選択とライブスコア

### 操作手順

1. 左パネル「📸 スクリーンショットを開く」で PNG/JPG/JPEG/BMP 画像を選択（`app.rs:253-255`, `open_screenshot`）。
2. 「✅ 正例フォルダ」で**同じ画面状態**の画像群を、「❌ 負例フォルダ」で**別画面状態**の画像群を、フォルダ単位で読み込みます（`app.rs:257-267`, `load_positives` / `load_negatives`）。
3. 中央キャンバス上でマウスドラッグすると、黄色い矩形で ROI を選択。ドラッグ解放（確定）するたびに候補 ROI を切り出し、正例／負例それぞれにエンジン（**閾値 0・2 倍ダウンスケールで高速**）を当てて識別力を評価します（`app.rs:384-393`）。

### 識別力パネル

識別力パネルには下記 3 つの値が表示されます（`app.rs:296-303`）:

| 項目 | 変数 | 意味 |
|------|------|------|
| 正例最低スコア | `own_min` | 同じ画面状態の画像群のなかで最も低いスコア |
| 負例最高スコア | `other_max` | 別画面状態の画像群のなかで最も高いスコア |
| マージン | `margin = own_min - other_max` | 正例と負例の分離度 |

判定はマージンの大きさで 3 段階に色分けされます:

| マージン | 判定 | 色 |
|----------|------|----|
| `margin > 0.1` | 識別可能 | 緑 |
| `margin > 0.0` | 微妙（要調整） | 橙 |
| `margin <= 0.0` | 識別不可 | 赤 |

各正例／負例の個別スコア一覧も表示されます（`app.rs:315-322`）。エンジンは閾値 0 設定なので、低スコアの負例マッチ状況も見えます（`scoring.rs:36-37`）。

> **ノウハウ**: 評価は ROI 確定後（`!roi.dragging`）かつ前回評価 ROI と変化がある場合のみ再実行されます（`app.rs:384-385`）。ドラッグ中はリアルタイム更新しないので、確定してから結果を確認してください。

---

## ヒートマップと最良マッチ

ROI 確定時に、別途用意したヒートマップ用エンジン（**閾値 0・4 倍ダウンスケール** = `HEATMAP_DOWNSCALE`）で `score_map` を計算し、ROI テンプレートが画面のどこにマッチするかを可視化します（`app.rs:24`, `app.rs:110-113`, `app.rs:396-429`）。

スコアマップは値が高いほど白く不透明（赤→橙→黄→白）、低いほど透明に着色されます（`canvas.rs:139-155` `score_map_to_heatmap`）。探索領域（画面全体）に合わせて引き伸ばしてオーバーレイ描画します（`canvas.rs:91-101`）。

同時にスコアマップ全体から最も値の高いピクセルを探し、それを元画像座標（4 倍戻し）に変換した**最良マッチ位置**をシアンの枠でマークします（`app.rs:397-416`, `canvas.rs:103-113`）。選択中 ROI は黄色枠で表示されます（`canvas.rs:115-125`）。

```mermaid
flowchart TD
    A["ROI 確定<br/>(ドラッグ解放)"] --> B["識別力評価エンジン<br/>閾値0 / 2倍ダウンスケール"]
    A --> C["ヒートマップエンジン<br/>閾値0 / 4倍ダウンスケール"]
    B --> D["own_min / other_max / margin<br/>→ 識別力パネル"]
    C --> E["score_map 全体"]
    E --> F["score_map_to_heatmap<br/>赤→橙→黄→白オーバーレイ"]
    E --> G["argmax → 4倍戻し<br/>最良マッチ位置(シアン枠)"]
```

> **gotcha** — ヒートマップ計算は 4 倍縮小で行い、最良位置は 4 倍戻しで算出するため、**位置精度は ±4px** です（`app.rs:22-24` コメント）。この程度のずれは仕様です。

---

## テンプレート保存（PNG+TOML・状態選択・閾値自動算出）

### 保存手順

左パネル「保存」セクションで下記を設定します:

- **テンプレート名**（`tpl_name`, 既定 `template_01`）
- **状態**（コンボボックス `STATE_OPTIONS`: `title` / `field` / `loading` / `battle` / `fishing` / `menu` / `dialog` / `unknown`）（`app.rs:27-36`）
- **保存先ディレクトリ**（既定 `./templates/scenes`）は「📁 保存先変更」で切替可能（`app.rs:119`）

「💾 テンプレート保存」ボタンは **ROI 確定かつスクリーンショット読込済み**で有効になります（`app.rs:356`）。

### 閾値の自動算出

`save_current_template`（`app.rs:182-203`）は ROI を `crop_imm` で切り出し、閾値を自動算出します（`app.rs:187-191`）:

- 識別力評価があれば `(own_min + other_max) / 2` を **0.5〜0.99** にクランプ
- 識別力評価がなければ `0.9`

`method` は現状固定で `"sse"` です。

### 生成されるファイル

`library::save_template` が下記 2 ファイルを生成します（`library.rs:32-49`）:

```
<保存先>/<state>/<name>.png   # 画像
<保存先>/<state>/<name>.toml  # メタデータ
```

PNG 配置は既存 `TemplateStore` 互換（**ディレクトリ名 = 状態**）です。

### TOML 形式例

```toml
name = "template_01"
state = "title"
threshold = 0.9

[roi]
x = 100
y = 50
width = 200
height = 80
method = "sse"
```

各フィールドの意味と型（`library.rs` の `TemplateSpec` + `region.rs` の `ScreenRegion` に基づく）:

| フィールド | 型 | 意味 |
|------------|----|------|
| `name` | String | テンプレート識別名（ファイル名の stem と一致） |
| `state` | String | 状態キー。ディレクトリ名兼 GameState ラベル（`title`/`field`/...） |
| `roi.x` | u32 | 左上端の X 座標（720p 基準） |
| `roi.y` | u32 | 左上端の Y 座標（720p 基準） |
| `roi.width` | u32 | 矩形の幅 |
| `roi.height` | u32 | 矩形の高さ |
| `threshold` | f32 | マッチ判定閾値。保存時に識別力があれば `(own_min+other_max)/2` を 0.5〜0.99 にクランプ、なければ `0.9`。f32 の丸めで `0.9` が `0.8999999...` のように展開されることがある |
| `method` | String | 認識方式。現状 `"sse"`。将来 `"ccoeff"` を想定 |

> **注意点** — 保存した TOML の `threshold` が `0.8999999...` になるのは f32→TOML 展開の丸めによるものです（`library.rs:135-136` テストコメント）。不具合ではなく仕様で、閾値判定は数値で行われるため読込側に問題はありません。

---

## バッチ評価モード（混同行列・テストフォルダ構成）

モード切替バーで「📊 バッチ評価」を選択します（`app.rs:229`）。

### フォルダ設定

左パネルで下記 2 つのフォルダを確認・変更します:

- **テンプレート元**: 作成モードの `save_dir` と同じ（既定 `./templates/scenes`）
- **テスト元**: 既定 `./templates/tests`

閾値スライダ（0.0〜1.0, 既定 0.5）（`app.rs:461-464`）。「▶ 実行」で評価開始します（`app.rs:466`）。

### 読込対象

| 対象 | 構成 | 真ラベル |
|------|------|----------|
| テンプレート | `<save_dir>/<state>/*.toml` と同名 PNG の対（`batch.rs:169-199` `load_templates_for_eval`） | テンプレートの `state` |
| テストセット | `<test_dir>/<ラベル名>/画像`（png/jpg/jpeg/bmp）（`batch.rs:202-235` `load_test_set`） | **サブディレクトリ名** |

> **gotcha** — テスト元フォルダは `<test_dir>/<ラベル名>/画像` の **2 階層構造が必須**です（`batch.rs:202-235`）。直下に画像を置いても読まれません。ラベル名のサブディレクトリを作ってください。テンプレートも TOML のみ・PNG のみの場合は読み飛ばされます。作成モードの保存で両方が同時生成されます。

### 決定規則

各テスト画像に全テンプレートを当て、**最高スコアが閾値以上**ならそのテンプレートの状態を予測、**未満なら `unknown`** とします（`batch.rs:95-126`）。

```mermaid
flowchart LR
    T["テスト画像<br/>(真ラベル付き)"] --> M["全テンプレートを適用"]
    M --> N["各スコアを計算"]
    N --> D{"最高スコア >= 閾値?"}
    D -- YES --> P["予測 = そのテンプレートの state"]
    D -- NO --> U["予測 = unknown"]
    P --> C["混同行列へ集計"]
    U --> C
```

### 結果表示

結果は下記 3 つで表示されます（`app.rs:476-528`）:

- **混同行列**（「真の状態 × 予測状態」）。対角（正解）は緑、非対角の件数は赤
- **正答率**（accuracy = 対角合計 / 総数）
- **テンプレート別統計**: 感度（正例でマッチした割合）・特異性（負例でマッチしなかった割合）

ラベル集合は「テンプレート状態 ∪ テスト真ラベル ∪ {unknown}」です（`batch.rs:81-89`）。

---

## パイプラインランナー（Runner）＆ 実行ログ

`anaden-studio` は MAA/MDA 型 GUI のパイプライン実行ランナーを内包しています（`runner.rs`, `strategy_ui.rs`, `log_view.rs`）。

### 主な機能

1. **戦略・引数設定**:
   - 実行対象のパイプライン（`pipeline_dir`）や開始タスク（`start_task`）をプルダウンまたは入力で指定。
   - デバイスシリアル、ターゲット（Android / Windows PC）、アルゴリズム（SSE / Ccoeff）を GUI 上で設定。
2. **プロセス起動と協調的キャンセル**:
   - `anaden` CLI をバックグラウンド子プロセスとして起動（`childproc.rs`）。
   - 「⏹ 停止」ボタンにより SIGINT / キャンセルトークンを送信して安全に終了。
3. **リアルタイム・ログビューア**:
   - stdout と stderr を独立スレッドで並行読み出し。
   - `LogLevel`（Info: 白, Warn: 黄, Error: 赤）ごとに色分け表示。
   - 自動スクロールと手動ログクリアに対応。

---

## 実行履歴（Run History）

パイプラインの実行結果は自動的に永続化され、GUI 上でいつでも確認できます（`history.rs`, `history_ui.rs`）。

- **記録項目**: 実行日時、戦略・パイプライン名、終了状態（`Success` / `Failed` / `Cancelled` / `Error`）、終了コード、実行時間（秒）、ログ概要。
- **保存先**: `~/.config/anaden-studio/history.jsonl`（環境変数 `ANADEN_STUDIO_HISTORY` で上書き可能）。
- **GUI パネル**: 過去の実行履歴をテーブル一覧表示し、クリックで当時のパラメータや実行サマリを確認可能。

---

## ライブ ADB（serial 入力・開始/停止・固定）

作成モード左パネルの「ライブ ADB」セクション（`app.rs:271-291`）。

### 操作手順

1. **serial 入力欄**にデバイスシリアルを入力。空欄だと「▶ ライブ開始」ボタンが無効化されます（`app.rs:284-285`）。
2. 「▶ ライブ開始」を押すと `LiveCapture::start(serial, 800)`（間隔 800ms, `app.rs:287`）で別スレッドを起動。
3. スレッド内で `adb -s <serial> exec-out screencap -p` を同期 Command で繰り返し実行し、画像をデコードして mpsc チャネルで UI スレッドへ送信（`source.rs:27-50`, `source.rs:73-85`）。
4. UI 側は毎フレーム `latest()` でチャネルをドレインして**最新 1 枚だけ**取得し（`source.rs:58-64`）、720p 正規化してスクリーンショットとして表示（ROI は保持, `app.rs:235-241`）。
5. 停止は「⏹ 停止（この画面で固定）」ボタンで `live` を `None` に落とし、停止時点の最終フレームで固定します（`app.rs:279-282`）。

### 設計上のポイント

- 停止フラグは `AtomicBool` で応答性を担保。`LiveCapture` の `Drop` でも停止します（`source.rs:52-55`, `source.rs:67-71`）。
- UI 描画スレッドをブロックしないよう、**同期実行（adb Command）はワーカースレッド側**で行う設計です（`source.rs:1-9`）。

> **注意点** — `capture_screenshot` は `adb -s <serial> exec-out screencap -p` を実行します（`source.rs:73-85`）。adb 未インストール・シリアル不一致・USB 接続未許可だと `output.status.success()` が `false` になりフレームが来ません（無言で `None`）。adb コマンドへの PATH 通過と `adb devices` で該当シリアルが認識されていることが前提です（`source.rs:75`）。

---

## 720p 基準正規化

異なる解像度の端末（Pixel 7a の 2400×1080 等）で同じ ROI／座標定義を使えるよう、**幅 1280**（高さは 720 相当だが横長端末ではアスペクト比で決まり 720 未満になりうる）を基準座標系とします（`scale.rs:11-14`）。

スクリーンショット読込時（`open_screenshot`）とライブフレーム取り込み時の両方で `scaler.normalize()` を通し、**幅が基準を超える場合のみ**幅 1280・高さはアスペクト比保存で縮小します（**拡大はしない**, `scale.rs:45-53`）。これにより 2400×1080 は **1280×576** に正規化されます（`scale.rs:81-86` テスト）。

テンプレート画像・ROI はすべてこの基準座標系で定義・保存されます（`library.rs:24` コメント, M6 統合想定）。`StudioApp` は `ScreenScaler::new()` を保持します（`app.rs:126`）。座標の往復変換（`to_base` / `from_base`）も提供されます（`scale.rs:55-68`）。MAA `ControlScaleProxy` 準拠・幅基準スケール方式です（`scale.rs:1-6`）。

> **gotcha** — スクリーンショットは読込時に `normalize` されますが、**自前で用意した正例／負例画像は正規化されません**（`app.rs:161-178` の `load_folder` は画像をそのまま読みます）。正例／負例も 720p 基準の画像を用意しないとスコアが不正確になる可能性があります。詳細は [[MAA-Resolution-Scaling]] も参照してください。

---

## フォント設定（日本語グリフのバンドル）

日本語の文字化け（□豆腐）対策として、日本語グリフを含むシングルフェースの TrueType フォントをバイナリに埋め込んで使用します。該当ソースは `main.rs`（定数 `FONT_NAME="NotoSansJP"`, `setup_japanese_fonts` 関数）とバンドル実体 `crates/anaden-studio/assets/NotoSansJP-Regular.ttf` です。

### 仕組み

1. `main.rs:50` で `include_bytes!("../assets/NotoSansJP-Regular.ttf")` によりフォント実体をコンパイル時にバイナリへ埋め込み、OS のシステムフォントに依存しません。`include_bytes!` は文字列リテラルしか受け付けないため、パスは関数内にリテラルで直接記述します（`main.rs:36-38`, `main.rs:81-83` コメント）。
2. `egui::FontDefinitions::default()` を起点に「追加」し、内蔵のラテン／絵文字フォントを保持したまま、NotoSansJP を名前付き `FontData` として登録します（index=0 はシングルフェース `.ttf` の規約, `main.rs:54-58`）。
3. NotoSansJP を **Proportional と Monospace の両ファミリ**で `insert(0, ...)` により先頭（最高優先）に置きます（`main.rs:60-71`）。これにより日本語が優先され、足りない絵文字等は既存フォントへフォールバックします。**Monospace を忘れるとコードブロック内の日本語が □ になります**（コメント `main.rs:48`）。
4. `set_fonts` は完全上書きのため `default()` 起点で内蔵フォントを失いません（`main.rs:73-74`）。

### 動作保証

単体テスト `bundled_font_has_japanese_glyph_for_hiragana_a`（`main.rs:88-112`）が、バンドルした `.ttf` を `ab_glyph` でパースし「あ」「ア」「漢」「字」「ー」の `glyph_id` が `NOTDEF(0)` でないことを検証します。ビルド成功だけではなく「実際に日本語グリフを持つ」ことが技術的に証明されています。

### 設計経緯

かつて `.ttc`（フォントコレクション）の面選択で実機文字化けが残った実績があるため、バンドルは `.ttf` を単純としています（`main.rs:27-29`, `main.rs:44` コメント）。

---

## トラブル対応

| 症状 | 原因と対策 |
|------|-----------|
| 日本語が □（豆腐）で表示される | egui のデフォルトフォントは日本語グリフを含まない。本ツールは `setup_japanese_fonts` で `assets/NotoSansJP-Regular.ttf` を `include_bytes!` バンドルしているが、Proportional だけでなく **Monospace ファミリにも `insert(0,...)` で登録済みか**確認（コードブロック／等幅表示の日本語化けは Monospace 未登録が原因）。バンドルフォント実体が正しいかは `main.rs` のテスト `bundled_font_has_japanese_glyph_for_hiragana_a` で検証できる。 |
| 保存した TOML の `threshold` が `0.8999999...` になる | f32→TOML 展開の丸めによる（`library.rs:135-136`）。不具合ではなく仕様。閾値判定は数値で行われるため読込側問題なし。 |
| バッチ評価で「テスト画像未検出」になる | テスト元フォルダは `<test_dir>/<ラベル名>/画像` の **2 階層構造が必須**（`batch.rs:202-235`）。直下に画像を置いても読まれない。ラベル名のサブディレクトリを作ること。 |
| バッチ評価で「テンプレート未検出」になる | テンプレートは `<save_dir>/<state>/*.toml` と同名 `.png` の対で走査される（`batch.rs:169-199`）。TOML のみ・PNG のみの場合は読み飛ばされる。作成モードの保存で両方が同時生成される。 |
| ライブ ADB 開始ボタンが押せない | serial 入力欄が空だと `add_enabled_ui` で無効化される（`app.rs:284-285`）。デバイスシリアルを入力すること。adb コマンドへの PATH 通過と `adb devices` で該当シリアルが認識されていることも前提（`source.rs:75`）。 |
| ライブキャプチャで adb コマンドが失敗する | `capture_screenshot` は `adb -s <serial> exec-out screencap -p` を実行（`source.rs:73-85`）。adb 未インストール・シリアル不一致・USB 接続未許可だと `output.status.success()` が `false` になりフレームが来ない（無言で `None`）。 |
| パイプライン実行で子プロセスが起動しない | `anaden` バイナリがビルドされていない可能性。`cargo build --bin anaden` を実行するか、環境変数 `ANADEN_BIN` にバイナリパスを設定する。 |
| 異なる解像度の端末で ROI がずれる | 座標はすべて 720p（幅 1280）基準に正規化される（`scale.rs`）。スクリーンショットは読込時に `normalize` されるが、**自前で用意した正例／負例画像は正規化されない**（`app.rs:161-178`）。正例／負例も 720p 基準の画像を用意しないとスコアが不正確になる可能性がある。 |
| ヒートマップや最良マッチの位置が数ピクセルずれる | ヒートマップ計算は `HEATMAP_DOWNSCALE=4` で 4 倍縮小して行い、最良位置は 4 倍戻しで算出（`app.rs:24`, `app.rs:410-416`）。位置精度は **±4px**。この程度のずれは仕様。 |
| ROI をドラッグ中はスコアが更新されない | 再評価はドラッグ解放後（`!roi.dragging`）かつ前回評価 ROI と変化がある場合のみ（`app.rs:384-385`）。ドラッグ中はリアルタイム更新しないので、確定してから結果を確認すること。 |

---

## 関連ページ

- [[Template-Guide]] — CLI（anaden-tool）ベースの収集手順とベストプラクティス
- [[Architecture]] — 7 crate の Cargo workspace 構成と Sense→Think→Act ループ
- [[Tool-Reference]] — `anaden` / `anaden-tool` / `anaden-studio` のコマンドリファレンス
- [[Vision-Engine-Design]] — `VisionEngine` trait と認識アルゴリズム Strategy 化の設計図
- [[MAA-Resolution-Scaling]] — MAA `ControlScaleProxy` の座標スケーリング（720p 基準座標系の由来）
- [[Design-Decisions]] — なぜ Rust か、なぜ imageproc か、ダウンスケール戦略
- [[Device-Notes]] — Pixel 7a（2400×1080）の実機情報
- [[Quick-Start]] — ビルドとテストの手順
- [[Home]]
