# anaden 宣言的タスク設計（TOMLパイプライン）

MAAは `tasks.json` という宣言的JSONだけでタスク連鎖・分岐・終了・ループを表現し、C++コードを変更せずに操作フローを追加できる。anadenもこれをTOMLで再設計し、Rustコードの再コンパイルなしに新しいシーン・操作を追加できる仕組みを目指す。

> **実装状況**: 現在使用できるのは「[実装済み範囲](#実装済み範囲フラット-taskdeftask-008-縦スライス)」の **フラット `TaskDef`**（`sse`/`ccoeff`・5 Action・インライン action 推奨）のみ。このページの後半（`[task.<name>]` 名前空間・継承・サブテーブル・OCR/Feature 等）は **将来設計（未実装）** である。

このページでは、タスクスキーマ・継承モデル・`algorithm` 戦略フィールド・`action`/`next` 遷移・具体例を順に示す。

---

## 実装済み範囲（フラット TaskDef・TASK-008 縦スライス）

> **このセクションが現状そのもの。** 以下のページで「将来設計」として並ぶ `[task.<name>]` 名前空間・`base` 継承解決・`[transition]`/`[match]` サブテーブル・OCR/Feature/just_return は**未実装**。ユーザーが現在使用できるのは、ここに示す **フラット構造の `TaskDef`** だけである。

### 実装の場所

- `crates/anaden-vision/src/pipeline.rs` — `TaskDef` / `Action` / `Algorithm` / `load_pipeline` / `run_step`
- `crates/anaden-engine/src/pipeline_runner.rs` — `PipelineState::tick` / `InputCommand`（状態機械本体）
- `crates/anaden-cli/src/template_tool.rs` — `run-pipeline` サブコマンド（1ステップ実行・発火しない。[[Tool-Reference]] 参照）

### スキーマ（フラット TaskDef）

1つの TOML ファイル = 1つのタスク。全フィールドが **トップレベル（フラット）** で、名前空間やサブテーブルはない。`#[serde(deny_unknown_fields)]` により、未知キーは即座に読込エラー（`ParseFailed`）になる。

実装済みフィールド（全てフラット）:

| フィールド | 型 | 必須 | 既定値 | 備考 |
|-----------|-----|:----:|--------|------|
| `name` | 文字列 | ✓ | — | タスク識別子（`[task.<name>]` のテーブル名ではなくフラットキー） |
| `state` | 文字列 | ✓ | — | 紐付ける状態キー文字列（GameState enum 直結は後段マッパ） |
| `algorithm` | `sse`\|`ccoeff` | ✓ | — | 実装は2値のみ。`match_template`/`ocr`/`feature`/`just_return` は未実装 |
| `template` | パス | ✓ | — | 単一テンプレート画像。相対パスは TOML 親ディレクトリ基準で絶対化。`templates`（複数）は未実装 |
| `roi` | `[x,y,w,h]` | — | 全面（`None`） | 720p（幅1280）基準。`w`/`h` が 0 なら全面扱い |
| `threshold` | 小数 | — | `0.95` | 省略時 `MatchConfidence::DEFAULT_THRESHOLD` = **0.95**（Tool-Reference の CLI 既定 0.85 とは別物） |
| `base` | 文字列 | — | `None` | 保持のみ。継承解決は未実装（書いても無視される） |
| `action` | Action | — | `DoNothing` | `run_step` で補充。書き方は下記「インライン推奨」 |
| `next` | 文字列配列 | — | `[]` | 保持のみ。`PipelineState::tick` が `next[0]` を次 current にする（`Stop` は無視）。`#next`/`#self` シンボル式は未実装 |

### Action（5バリアント・インライン表記推奨）

`algorithm` 同様、実装は下記5バリアントのみ。`input` は未実装。`Swipe` の `special_params`・`ClickRect` の `specific_rect`・`ClickSelf` の `rect_move` は未実装（記述すると読込エラー）。

```rust
enum Action {
    ClickSelf,                       // click_self（引数なし）
    ClickRect { roi: ScreenRegion }, // click_rect（roi=[x,y,w,h] 必須）
    Swipe { from: ScreenRegion, to: ScreenRegion }, // swipe（from/to 必須・duration なし）
    DoNothing,                       // do_nothing（引数なし）
    Stop,                            // stop（引数なし。tick で次 current を更新せず停止）
}
```

### 推奨 TOML 実例（実パース可能）

> **重要（TOML順序の罠）**: `Action` は内部タグ enum（`#[serde(tag="type")]`）のため、`[action]` をテーブル表記で書くと**それより後ろのフラットキー（`next`/`threshold` 等）が `action` テーブル内に吸われ**読込エラーになる。回避するには **action をインライン表記 `action = { type = "..." }` にする** か、`[action]` ブロックをファイル末尾に置く。下記例は全てインライン表記で安全に書いている。

最小タスク（タイトル画面クリック）:

```toml
# pipelines/title.toml
name      = "TitleScreen"
state     = "TitleScreen"
algorithm = "ccoeff"
template  = "scenes/title/title_center.png"
roi       = [520, 320, 240, 80]
threshold = 0.95
action    = { type = "click_self" }
next      = ["LoadGame"]
```

`click_rect`（固定矩形タップ）:

```toml
# pipelines/load_game.toml
name      = "LoadGame"
state     = "Loading"
algorithm = "ccoeff"
template  = "scenes/title/load_game_area.png"
roi       = [120, 480, 240, 80]
threshold = 0.95
action    = { type = "click_rect", roi = [540, 1600, 200, 200] }
next      = ["Field"]
```

`swipe`（2点間スワイプ・`duration` 未実装）:

```toml
# pipelines/scroll.toml
name      = "ScrollDown"
state     = "Menu"
algorithm = "ccoeff"
template  = "scenes/menu/scroll_handle.png"
threshold = 0.90
action    = { type = "swipe", from = [540, 1500, 40, 40], to = [540, 300, 40, 40] }
next      = []
```

停止タスク（終端・next 無視）:

```toml
# pipelines/end.toml
name      = "End"
state     = "Unknown"
algorithm = "sse"
template  = "scenes/end/flag.png"
threshold = 0.95
action    = { type = "stop" }
```

> テンプレート不要の固定アクションは作れない。`template` は必須・単一パスのため、必ず何らかの PNG を指定する（Wiki の `just_return` は未実装）。

### 禁止パターン（読込エラーになる書き方）

- `[task.TitleScreen] ...` — フラット構造なので不可。`name = "TitleScreen"` を使う。
- `[transition]` / `[match]` サブテーブル — 不可。`next`/`threshold` をフラットに。
- `templates = ["a", "b"]` — 複数未実装。`template = "a.png"` 単数のみ。
- `algorithm = "match_template"` — 不可。`sse` か `ccoeff` のみ。
- `rect_move` / `specific_rect` / `special_params` / `input` — 未実装・`deny_unknown_fields` で拒否。
- `[action]\ntype="click_self"` の後ろにフラットキーを続ける — action テーブルスコープに吸われる。インラインにするか action を末尾へ。

---

> **TL;DR** — anadenの宣言的タスクは `[task.<名前>]` を単位とし、`base` による単一継承・`algorithm` 列挙型による認識戦略の切り替え・`action`/`next` による状態遷移を1ファイルで表現する。MAAの3種継承・`@` プレフィクス・分配律などの複雑機構は、anadenでは継承を `base` 1本に集約し初期スコープを絞る。serde + TOML + `deny_unknown_fields` で、MAAの `ASST_DEBUG` 構文検証相当をロード時に実現する。

**このページでわかること**

- MAAのJSONパイプラインがどのような構造・継承・遷移モデルを持つか（参照: `TaskData.cpp` / `ProcessTask.cpp`）
- それをanaden向けにTOMLへ再設計したスキーマの全体像
- 継承・`algorithm`・`action`/`next` の各部の設計判断とMAAノウハウとの対応
- 実例（タイトル画面・継承・継承打消・シンボル式 `next`）

関連ページ: [[Architecture]] / [[Design-Decisions]] / [[Template-Guide]] / [[Tool-Reference]] / [[Future-Ideas]] / [[Quick-Start]] / [[Home]]

---

## なぜ宣言的パイプラインか

anaden-visionの現状では、新しい状態を追加するたびにRustコードを書き換えて再コンパイルが必要である。`scene_detector.rs` にテンプレートを登録し、`GameState` enumにバリアントを追加し、`GameStateMachine` に遷移を記述する。これは認識アルゴリズムが完成しても、操作フローの拡張コストが高くつくことを意味する。

MAAはこの問題を、タスクを**データ（JSON）**として宣言することで解決している。各タスクは「何を認識し（`algorithm`）」「何をして（`action`）」「次に何を試すか（`next`）」を持つノードであり、これらが有限状態機械を構成する。フロー全体がデータ駆動になるため、操作追加はJSONファイルの編集だけで完結する。

```mermaid
flowchart LR
    A[タスクリスト next] --> B[find_and_run_task]
    B --> C{画面認識}
    C -->|ヒット| D[run_action]
    C -->|全滅| E[RetryFailed]
    D --> F{NodeStatus}
    F -->|Success| G[next へ切替]
    F -->|Runout| H[exceeded_next へ切替]
    F -->|RetryFailed| I[on_error_next へ切替]
    F -->|Interrupted| Z[終了]
    G --> A
    H --> A
    I --> A
```

このループ構造は `ProcessTask.cpp:86-125` に実装されており、anaden の宣言的パイプライン駆動（現行は `pipeline_runner` + `pipeline_driver` の単層構成 — 旧 `state_machine`/`orchestrator` は Issue #188 で削除）の設計の手本になった（詳細は [[Design-Decisions]] の task-flow 設計を参照）。

---

## MAAのJSONパイプライン構造（参照元）

### タスクの基本構成

MAAの各タスクは `TaskInfo`（共通フィールド）に加え、`algorithm` 文字列に応じて異なる構造体を持つ（`TaskData.cpp:483-503`）。

| algorithm | 生成される構造体 | 固有フィールド |
|-----------|-----------------|---------------|
| `MatchTemplate` | `MatchTaskInfo` | `template` / `templThreshold` / `method` / `maskRange` / `colorScales` |
| `OcrDetect` | `OcrTaskInfo` | `text` / `fullMatch` / `ocrReplace` / `binThreshold` |
| `FeatureMatch` | `FeatureMatchInfo` | `detector` / `count` / `ratio` |
| `JustReturn` | `TaskInfo`（平） | なし |

`algorithm` は `AsstTypes.h:453-475` の `get_algorithm_type` で小文字化してenumへ変換され、未知値は `Invalid` になる。`JustReturn` は認識をスキップする軽量ノードで、`find_first` の先頭チェックで画像取得前に即リターンする（`ProcessTask.cpp:148-151`）。

### 5種の遷移リスト

遷移は `TaskPipelineInfo`（`AsstTypes.h:622-683`）が持つ5種のリストで表現される。

| リスト | 切替タイミング | 重複除去 |
|--------|--------------|---------|
| `next` | Success時 | あり |
| `exceeded_next` | Runout時（実行回数上限到達） | あり |
| `on_error_next` | RetryFailed時（リトライ上限到達） | あり |
| `sub` | 実行前の再帰サブタスク | なし（許可） |
| `reduce_other_times` | 実行後に他タスクの回数を減算 | なし（許可） |

重複除去の有無は `TaskData.cpp:534-538` で制御され、`next`/`exceededNext`/`onErrorNext` は `allow_duplicate=false`、`sub`/`reduceOtherTimes` は `true` である。

### actionの分岐

`action` は `ProcessTaskAction` enum（`AsstTypes.h:492-518`）で、`run_action`（`ProcessTask.cpp:193-233`）が `switch` で分岐する。

```cpp
// ProcessTask.cpp:193-233 の分岐（概念）
switch (task->action) {
  case ClickSelf:   exec_click_task(hit.rect + task->rect_move); break;
  case ClickRect:   exec_click_task(task->specific_rect);        break;
  case Swipe:       exec_swipe_task(/* special_params[0..3] */);  break;
  case Input:       exec_input_task(task->input_text);           break;
  case DoNothing:   break;
  case Stop:        return Interrupted;  // 唯一 Interrupted を返す
}
```

`Swipe` は専用enum値ではなく `JustReturn + Swipe + specificRect/rectMove/specialParams` の組合せで実現される点に注意（`resource/tasks/Roguelike/base.json:1155-1162`）。

---

## 将来設計（未実装）

> **以下は MAA ノウハウを踏まえた将来の設計像。** 現状実装されているのは前述「実装済み範囲」のフラット `TaskDef` だけである。この節の `[task.<name>]` 名前空間・`base` 継承解決・`[transition]`/`[match]` サブテーブル・OCR/Feature/`just_return`・シンボル式 `next`・`mask_gray_range`/`color_scale` は**すべて未実装**（記述すると読込エラーになる）。設計を残しておくことで、将来の拡張が「TOML フィールドを足すだけ」で済むようにする。

## anaden版スキーマ（TOML）— 設計案（未実装）

### フォーマット選択の理由

anadenは **TOML** を採用する。JSONを却下する根拠は以下の通り。

1. **依存ゼロ** — workspace は既に `toml 0.8` に依存し、engine/cliも使っている。追加依存がない。
2. **型安全性** — serde + toml で `Vec<String>` / `Option<f64>` に自然マッピングでき、`baseTask` 継承や配列ブロードキャストをRustの型で表現できる。
3. **コメント可** — `#` で各タスクに日本語の意図メモを残せる。これはMAAが `ASST_DEBUG` 検証で `Doc`/`doc` 付きキーを例外許可する挙動（`TaskData.cpp:1118-1126`）と整合する。
4. **入れ子のフラット化** — JSONの `colorScales [[[0,0,0],[0,0,255]]]` のような深い入れ子は、TOMLでは `[[task.x.color_scale]]` テーブル配列でフラットに書ける。

### スキーマ全体像

```toml
# pipelines/<scene>.toml — MAA tasks.json の anaden 版再設計
# serde で deny_unknown_fields により未知キーを弾く（ASST_DEBUG syntax_check 相当）

[task.<name>]                 # タスク名 = 状態/シーン名
base = "<parent>"             # MAA baseTask。None で新規。"none" で継承打消
algorithm = "match_template"  # match_template | ocr | feature | just_return
state = "TitleScreen"         # 紐付ける GameState（enum 文字列）
roi = [120, 200, 200, 80]     # 720p 基準座標 [x, y, w, h]。省略時は全面

# --- algorithm 別サブテーブル（条件付き必須、serde untagged） ---
[task.<name>.match]
threshold = 0.85              # 単一値は全テンプレへブロードキャスト（MAA 互換）
templates = ["title_center", "load_game_area"]  # 拡張子省略時 .png 補完
method = "ccoeff"             # ccoeff | rgb_count | hsv_count | pure_color

[[task.<name>.mask_gray_range]]   # GrayRange の和集合
lower = 0
upper = 64

[[task.<name>.color_scale]]       # F1 色数え用
lower = [200, 180, 60]
upper = [255, 230, 120]

# --- action（MAA ProcessTaskAction enum: AsstTypes.h:492-518） ---
[task.<name>.action]
type = "click_self"           # click_self | click_rect | swipe | do_nothing | stop | input
rect_move = [10, -5, 0, 0]    # click_self のヒット座標への相対オフセット

# --- 遷移（MAA TaskPipelineInfo: AsstTypes.h:622-683） ---
[task.<name>.transition]
next = ["LoadGame", "Stages#next"]  # #next/#self シンボル可
exceeded_next = ["Fallback"]
on_error_next = ["Recovery"]
max_times = 3                      # 省略時 usize::MAX（無限）
post_delay_ms = 200
```

### Rust 構造体へのマッピング

MAAは `algorithm` enum値で `switch` して異なる構造体を生成する（`TaskData.cpp:483-503`）。anadenでは serde との相性を考慮し、enumバリアントで表現する。

```rust
// 設計案。現状実装は anaden-vision/src/pipeline.rs のフラット TaskDef（前述「実装済み範囲」）。
// この構造体は実装されておらず、将来の名前空間・継承・サブテーブル導入時の姿。
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TaskDef {
    pub base: Option<String>,           // MAA baseTask 相当
    pub algorithm: AlgorithmType,       // 未知値はデシリアライズ失敗
    pub state: String,                  // GameState enum 文字列
    pub roi: Option<[u32; 4]>,          // None なら全面
    pub recognizer: Option<RecognizerSpec>,  // algorithm 別
    pub action: ActionSpec,
    pub transition: TransitionSpec,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum AlgorithmType {
    MatchTemplate,
    Ocr,
    Feature,
    JustReturn,
}

// algorithm 別の認識パラメータ。serde untagged で
// 「algorithm=ocr なのに match ブロックがある」をロード時エラーにする
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(untagged)]
pub enum RecognizerSpec {
    Match(MatchSpec),
    Ocr(OcrSpec),
    Feature(FeatureSpec),
    // JustReturn はバリアント無し（サブテーブル不要）
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MatchSpec {
    pub threshold: Threshold,           // 単一値 or 配列（ブロードキャスト）
    pub templates: Vec<String>,
    pub method: MatchMethod,
    pub mask_gray_range: Option<Vec<GrayRange>>,
    pub color_scale: Option<Vec<ColorRange>>,
}
```

`Threshold` は単一値と配列の両方を受け付ける serde カスタムデシリアライザで実装し、MAAの「単一値は全テンプレへブロードキャスト」を実現する（`TaskData.cpp:588-599`）。

---

## 継承モデル

### MAAの3種継承

MAAは3つの継承機構を持つ（`TaskData.cpp:413-435`、`TaskDerivedType` enum は `AsstTypes.h:534-555`）。

| 種類 | 機構 | 例 |
|------|------|----|
| 同名暗黙継承 | 同名タスクが複数ファイルにあると、2回目以降がフィールド上書きマージ | CN ベース + JP 差分 |
| `baseTask` 明示継承 | `baseTask` キーで任意のタスクを親に指定 | `RoguelikeRecruitElite0`（`base.json:128-135`） |
| `@` プレフィクス Template | `Roguelike@CloseAnnos` のように名前に `@` を含む | `next:["Roguelike@CloseAnnos#next"]` |

さらに `baseTask:"#none"` で継承を完全に打ち消して新規タスク化できる（`TaskData.cpp:90-92`）。実例は `BattleQuickFormationSkillPage={baseTask:"#none"}`（YoStarJP `tasks.json:6-8`）。

### anadenの単一継承への集約

anadenでは継承を `base` フィールド1本に集約し、初期スコープを絞る。

| anaden表現 | MAA対応 | 挙動 |
|-----------|---------|------|
| `base = "<parent>"` | `baseTask:"<parent>"` | 親の全フィールドを引き継ぎ、子フィールドで上書き |
| `base = "none"` | `baseTask:"#none"` | 同名タスクがあっても継承せず新規定義 |
| `base` 省略 | 新規タスク | 親を持たない |
| （未導入） | `@` プレフィクス Template | テーマ別オーバーレイで代替（下記） |

継承の解決は、Rust構造体の `Option` フィールド単位のフォールバックで実装する。子の `None` は親の値を採用し、`Some` なら上書きする。これは MAA の `serde_json::Value` deep merge より型安全である。

```rust
// 継承解決（設計案）
fn resolve_task(name: &str, defs: &HashMap<String, TaskDef>,
                resolving: &mut HashSet<String>) -> Result<TaskDef, ResolveError> {
    if !resolving.insert(name.to_string()) {
        return Err(ResolveError::CycleDetected(name.into()));  // 循環検出
    }
    let raw = defs.get(name).ok_or(ResolveError::NotFound(name.into()))?;
    let resolved = match &raw.base {
        Some(b) if b == "none" => raw.clone(),                 // 打消：新規
        Some(parent) => {
            let mut parent = resolve_task(parent, defs, resolving)?;  // 再帰
            parent.merge_override(raw);                        // Option 単位で上書き
            parent
        }
        None => raw.clone(),
    };
    resolving.remove(name);
    Ok(resolved)
}
```

### `@` プレフィクスの代替（テーマ別オーバーレイ）

MAAの `@` プレフィクス Template Task（`TaskData.cpp:420-424`）は、「モード名で名前空間分離しつつ共通基底を流用」する仕組み。分配律 `(A+B)@(C+D)=A@C+A@D+B@C+B@D`（`TaskDataSymbolStream.cpp:219-231`）などの複雑な式評価を伴う。

anadenでは**初期は導入しない**。代わりにテーマ別オーバーレイで代替する。

```toml
# pipelines/title.toml（ベース）
[task.TitleScreen]
algorithm = "match_template"
templates = ["title_center"]
```

```toml
# pipelines/jp/title.toml（JP オーバーレイ差分）
[task.TitleScreen.match]
templates = ["title_center_jp"]   # text/画像だけ差し替え
```

オーバーレイは「ベース TOML + 差分 TOML のフィールドマージ（`serde_json::Value::Object` の再帰 merge）」で実現し、MAAの「CN ベース + JP 差分」（YoStarJP `Roguelike base.json:2-4`）と同等にする。

---

## algorithm 戦略フィールド

`algorithm` フィールドは文字列から `AlgorithmType` enum へデシリアライズし、未知値は `Invalid` エラーにする。これは MAA の `get_algorithm_type`（`AsstTypes.h:453-475`）と同じ挙動である。

各 `algorithm` で許可されるサブテーブル（`match`/`ocr`/`feature`）は serde の `untagged` enum で表現する。`algorithm=ocr` なのに `[task.x.match]` があるなど、不整合はロード時エラーになる。これは MAA の `allowed_key_under_algorithm`（`TaskData.cpp:1064-1109`）を、コンパイル時・ロード時に両立させる anaden 流の実装である。

### template/threshold/method のブロードキャスト

MAAの重要な規則: 1タスクに複数テンプレートを指定でき、`threshold`/`method` は単一値でも配列でも与えられる。単一値は全テンプレートへブロードキャスト填めされる（`TaskData.cpp:575-655`）。

| 指定 | 展開結果 |
|------|---------|
| `threshold = 0.85`, `templates = ["a", "b", "c"]` | `[0.85, 0.85, 0.85]` |
| `thresholds = [0.85, 0.90, 0.80]`, `templates = ["a", "b", "c"]` | `[0.85, 0.90, 0.80]` |
| `thresholds = [0.85, 0.90]`, `templates = ["a", "b", "c"]` | **ロードエラー**（size 不一致） |

最終的に `templates.len() == thresholds.len() == methods.len()` でなければならず、不一致はロード失敗になる。この規則をanadenでも採用する。

### just_return の軽量ノード

`algorithm = "just_return"` はサブテーブル不要で認識をスキップする。これは MAA の `JustReturn` ショートサーキット（`ProcessTask.cpp:148-151`）に相当し、「必ず実行される固定アクション（スワイプ・クリック固定座標）」や「遅延だけ入れたい制御ノード」を画像認識コストなしでチェーンに挿入できる。

---

## action と next 遷移

### action enum

`action.type` は MAA の `ProcessTaskAction` enum（`AsstTypes.h:492-518`）をRust enumに直訳する。

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ActionType {
    ClickSelf,    // 認識矩形 + rect_move をクリック
    ClickRect,    // specific_rect をクリック
    Swipe,        // special_params = [duration, extra, slope_in, slope_out]
    DoNothing,
    Stop,         // 唯一 NodeStatus::Interrupted を返す
    Input,        // input_text を入力
}
```

`Stop` を第一級の終了条件として扱うことで、ユーザー停止とエラー停止を区別しやすくなる。`rect_move` は認識結果の矩形に相対オフセットを加えるヘルパ（MAA `run_action` の `ClickSelf` 分岐、`ProcessTask.cpp:193-233`）。

### next と NodeStatus 状態機械

遷移は `ProcessTask::run()`（`ProcessTask.cpp:86-125`）のループ構造をRustの `loop{}` + `match` でほぼ1:1で移植する。

```rust
// anaden-engine の状態機械（設計案）
enum NodeStatus { Success, RetryFailed, Runout, Interrupted, InternalError }

fn run_pipeline(mut to_recognize: Vec<String>, tasks: &HashMap<String, TaskDef>) {
    loop {
        let (status, next) = find_and_run_task(&to_recognize, tasks);
        to_recognize = match status {
            NodeStatus::Success      => next.transition.next,
            NodeStatus::Runout       => next.transition.exceeded_next,
            NodeStatus::RetryFailed  => next.transition.on_error_next,
            NodeStatus::Interrupted  => return,            // 停止
            NodeStatus::InternalError => return,           // 内部エラー
        };
        if to_recognize.is_empty() { return; }             // 完了
        if !sleep_cancellable(next.transition.post_delay_ms) { return; }
    }
}
```

「見つからない」リトライ上限（`RetryFailed`）と「実行回数上限」（`Runout`）を別ステータスで扱うことで、前者は `on_error_next` でエラー処理、後者は `exceeded_next` で正常終了として別フローへ誘導できる。この2段停止条件は MAA の `find_and_run_task`（`ProcessTask.cpp:336-380`）と `calc_time_limit`（`ProcessTask.cpp:382-412`）に由来する。

### シンボル式 next（#next / #self）

MAAの `next` は単なる名前配列ではなく式言語で、`#next`（自タスクの `next` を展開）や `#self`（自タスク名）などの相対参照を持つ（`TaskDataSymbolStream.cpp:82-234`）。

anadenでは**最低限 `#next` 相当**を採用する。継承時に「基底の `next` を引き継ぎつつ前置パスを付与」を自動解決でき、保守性が跳ね上がるためである。ただし `@` による分配律や `+`/`^`/`*N` などの複雑演算子は初期スコープ外とする。

```toml
# Stages の next として Fishing#next を指定すると、
# Fishing の next を展開して前置パス "Fishing" を付与
[task.Stages.transition]
next = ["Fishing#next"]
```

実装は nom や winnow 等のパーサコンビネータで行う。`#self`/`#next` は自タスク名 / 自タスクの `next` リストへの参照として解決する。

> **注意点** — MAAの `^` 演算子には自己除去の罠がある: `self_name + #self ^ #self = #none`、`self_name + #self ^ self_name = #self`（`TaskDataSymbolStream.cpp:149-158`）。直感と逆転しやすいため、anadenでは `^` を導入する場合は慎重にテストを書くこと。

---

## 具体例

### 基本タスク（タイトル画面）

```toml
# pipelines/title.toml — MAA Roguelike base.json の anaden 版

[task.TitleScreen]
algorithm = "match_template"
state = "TitleScreen"
roi = [520, 320, 240, 80]          # タイトル中央付近のみ走査（全面でなく ROI）

[task.TitleScreen.match]
threshold = 0.85
method = "ccoeff"
templates = ["title_center", "tap_to_start"]  # いずれか1つでヒット

[[task.TitleScreen.color_scale]]   # タイトル特有の色で F1 補強
lower = [200, 180, 60]
upper = [255, 230, 120]

[task.TitleScreen.action]
type = "click_self"

[task.TitleScreen.transition]
next = ["LoadGame"]
max_times = 5
post_delay_ms = 500
```

### 継承の例

MAA `RoguelikeRecruitElite0`（`base.json:128-135`）相当。`base` で親を引き継ぎ、一部だけ上書きする。

```toml
[task.LoadGame]
base = "TitleScreen"               # TitleScreen の roi/action/mask を引き継ぎ
state = "Loading"                  # state だけ上書き

[task.LoadGame.match]              # match ブロック全体を差し替え
threshold = 0.90                   # より厳しく
method = "ccoeff"
templates = ["load_game_area"]

[task.LoadGame.transition]
next = ["Field"]
```

### 継承打消の例

MAA `BattleQuickFormationSkillPage`（`base = "#none"`）相当。同名タスクがあっても継承せずゼロから定義する。

```toml
[task.FishingRestart]
base = "none"                      # 継承打消
algorithm = "just_return"
state = "Unknown"

[task.FishingRestart.action]
type = "swipe"
specific_rect = [540, 1600, 200, 200]
special_params = [300, 0, 2, 0]

[task.FishingRestart.transition]
next = ["Fishing"]
```

### シンボル式 next の例

```toml
[task.Stages]
algorithm = "just_return"

[task.Stages.transition]
next = ["Fishing#next"]            # Fishing の next を展開して前置パス
```

---

## 構文検証（ASST_DEBUG 相当）

MAAは `ASST_DEBUG` ビルド限定で構文検証を行う（`TaskData.cpp:1060-1171`）。algorithm別・action別の許可キーリスト、不正 regex、`ColorCount` 法の `colorScales` 欠落、ROI 範囲外、`JustReturn` が末尾でない `next` などを検出する。

> **gotcha** — 構文検証は `ASST_DEBUG` 限定で、リリースビルドでは未知キー・不正 regex が実行時まで潜伏する。開発中は Debug ビルドで検証必須。

anadenはRustの serde で `deny_unknown_fields` を使えば未知キー拒否は容易に実現できる。さらに別passとして検証層を切り出し、recognizer別の許可フィールド集合を定数テーブルで持つと保守しやすい。

```rust
// 検証層（設計案）
fn validate(def: &TaskDef) -> Result<(), ValidationError> {
    // 1. algorithm 別の許可フィールド（allowed_key_under_algorithm 相当）
    let allowed = match def.algorithm {
        AlgorithmType::MatchTemplate => &MATCH_KEYS,
        AlgorithmType::Ocr           => &OCR_KEYS,
        AlgorithmType::Feature       => &FEATURE_KEYS,
        AlgorithmType::JustReturn    => &JUSTRETURN_KEYS,  // 空
    };
    check_unknown_fields(&def.recognizer, allowed)?;

    // 2. action 別の必須フィールド（allowed_key_under_action 相当）
    match def.action.type {
        ActionType::ClickRect => require(&def.action.specific_rect, "specific_rect")?,
        ActionType::Swipe     => { require(&def.action.special_params, "special_params")?; }
        ActionType::Input     => require(&def.action.input_text, "input_text")?,
        _ => {}
    }

    // 3. 配列長一致（template/threshold/method）
    if let Some(RecognizerSpec::Match(m)) = &def.recognizer {
        check_template_broadcast(m)?;   // templates.len() == thresholds.len()
    }
    Ok(())
}
```

許可キー判定 + regex 有効性 + 配列長一致 + action別必須フィールドを1パスで回すことで、実行時まで潜伏する設定ミスをロード時に一括検出できる。

---

## 移行パスとの対応

この宣言的パイプラインは、[[Design-Decisions]] の移行計画「段階3」に位置づけられる。段階1（解像度正規化と ROI 導入）・段階2（CCOEFF_NORMED 化）が済んだ状態で導入し、`parse_state_from_dir_name`（`template_store.rs:177`）のハードコードを TOML の `state` フィールドへ移行する。これにより状態追加がコード変更不要になる。

段階4（マスクと色 F1）以降は、このスキーマの `mask_gray_range` / `color_scale` フィールドが活きてくる。宣言的スキーマを先に定義しておくことで、認識アルゴリズムの拡張が「TOML フィールドを足すだけ」で済む。

---

## 設計判断のまとめ

> この表は **将来設計の判断軸** を示す。現状実装（フラット `TaskDef`・`sse`/`ccoeff`・5 Action）との対応は「[実装済み範囲](#実装済み範囲フラット-taskdeftask-008-縦スライス)」を参照のこと。

| 項目 | MAA | anaden | 理由 |
|------|-----|--------|------|
| フォーマット | JSON | TOML | Rust ネイティブ・コメント可・依存ゼロ |
| 継承 | 3種（暗黙/baseTask/@） | `base` 1本 | 初期は過剰、テーマ別オーバーレイで代替 |
| 継承打消 | `baseTask:"#none"` | `base = "none"` | 同じ意味、文字列で表現 |
| algorithm 判定 | enum switch | serde untagged enum | 型安全・ロード時検証 |
| 未知キー検出 | `ASST_DEBUG` 限定 | `deny_unknown_fields` + 検証pass | 常時有効・コンパイル時保証 |
| シンボル式 | `@`/`+`/`^`/`*N`/`#next` | `#next` のみ（初期） | 複雑機構は段階導入 |
| 配列ブロードキャスト | threshold/method | 同じ | 簡潔性・MAA互換 |
| 重複除去 | next/sub で切り替え | 同じ規則 | MAA互換・意図的複数回subを許可 |

宣言的パイプラインの導入により、anadenは「認識アルゴリズム層」と「操作フロー層」を明確に分離できる。認識は [[Template-Guide]] と CCOEFF_NORMED 化（[[Design-Decisions]]）に任せ、フローはこの TOML スキーマで表現する。両者が独立して進化できる構造が、MAAノウハウをanadenへ移植する上での核心的価値である。
