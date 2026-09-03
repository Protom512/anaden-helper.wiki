# MAAの宣言的タスクパイプライン（JSON設計）

MAA（MaaAssistantArknights）は、ゲーム攻略の手続きコードを一切書かずに **宣言的JSON（`tasks/*.json`）だけで認識→分岐→終了の状態機械を記述する** 仕組みを持つ。このページでは、そのJSONスキーマ（`algorithm`/`template`/`roi`/`threshold`/`action`/`next`）、3種類の継承機構、多ファイルオーバーレイ、そしてAction種別とnext連鎖の実行時挙動を整理し、anadenのTOMLパイプライン設計（[[Declarative-Tasks-Design]]）へどう落とし込むかを示す。

> **このページでわかること**
> - `tasks/*.json` の共通スキーマとalgorithm別の拡張フィールド
> - template/threshold/method のブロードキャスト規則
> - 同名暗黙継承・baseTask明示継承・`@`プレフィクス Template Task の違い
> - next/sub が「式言語」であること（`@` / `+` / `^` / `*N` / `#next` / `#self`）
> - 多ファイル・多クライアント（CN/JP/EN/kr）のマージ戦略
> - ProcessTaskがNodeStatusでnext/exceeded_next/on_error_nextを切り替える実行時挙動

関連ページ: [[Architecture]] / [[Design-Decisions]] / [[Template-Guide]] / [[Tool-Reference]] / [[Future-Ideas]] / [[Device-Notes]] / [[Quick-Start]] / [[Home]]

---

## TL;DR

| 概念 | MAA の実体 | anaden（TOML）への写像 |
|------|-----------|----------------------|
| タスク1件 | `TaskInfo`（algorithm別struct） | `TaskDef`（共通部+recognizer enumバリアント） |
| 継承 | 3形態（Implicit/BaseTask/Template） | `base = "<parent>"` の1本化（`#none`で打消） |
| next式 | `TaskDataSymbolStream`（DSL） | 文字列リスト＋`#next`/`#self`の最小限評価器 |
| 多クライアント | ディレクトリ再帰マージ+lazy_parseオーバーレイ | ベースTOML＋差分TOMLのdeep merge |
| 実行ループ | `ProcessTask::run()` の `while` + NodeStatus | `loop{}` + `enum NodeStatus` のmatch |
| 検証 | `ASST_DEBUG` の `syntax_check` | `deny_unknown_fields` ＋ 別pass |

結論: anadenはJSONではなく **TOML** を採用し、3種継承を `base` 1フィールドに集約、分配律 `(A+B)@(C+D)` は初期導入しない（過剰）。`#next`/`#self` 相当の最小DSLと `deny_unknown_fields` による検証は必ず持つ。

---

## tasks/*.json のスキーマ

MAAのタスクは1件が1つのJSONオブジェクト。キーがタスク名（＝状態/シーン名）、値がタスク定義。共通フィールド（`TaskInfo`）と、algorithm別の固有フィールドが組み合わさる。

### 共通フィールド（TaskPipelineInfo + TaskInfo）

`AsstTypes.h:622-683` にデータ定義がある。camelCaseでJSONに現れる。

```json
{
  "algorithm": "MatchTemplate",
  "action": "ClickSelf",
  "maxTimes": 3,
  "roi": [520, 320, 240, 80],
  "rectMove": [10, -5, 0, 0],
  "specificRect": [0, 0, 100, 100],
  "specialParams": [200, 1, 3, 0],
  "preDelay": 100,
  "postDelay": 200,
  "next": ["LoadGame", "Stages#next"],
  "exceededNext": ["Fallback"],
  "onErrorNext": ["Recovery"],
  "sub": ["InnerStep1", "InnerStep2"],
  "reduceOtherTimes": ["BlueStartAction"]
}
```

- **algorithm**: 認識方法。`MatchTemplate` / `OcrDetect` / `FeatureMatch` / `JustReturn`（`AsstTypes.h:453-475`、小文字化して照合、未知はInvalid）。
- **action**: 認識成功時の副作用。`ClickSelf` / `ClickRect` / `Swipe` / `DoNothing` / `Stop` / `Input`（`AsstTypes.h:492-518`）。空文字列は `DoNothing` 扱い。
- **roi**: 認識範囲 `[x, y, w, h]`（720p基準座標）。省略時は全面走査。
- **maxTimes**: 実行回数上限。省略時 `INT_MAX`（実質無限）（`AsstTypes.h:671`）。
- **next / exceededNext / onErrorNext**: 遷移先リスト（後述の式言語）。それぞれ Success / Runout / RetryFailed の各ステータスで切り替わる。
- **sub**: 別ProcessTaskを再帰実行するサブフロー群。
- **reduceOtherTimes**: 自タスク実行後に、指定タスクの実行回数をデクリメントする（多重カウント補正）。

### algorithm 別の固有フィールド（多態的生成）

`algorithm` 文字列に応じて異なる構造体を生成し、共通フィールドに加えて固有フィールドを保持する（`TaskData.cpp:483-503`）。これが「algorithm別タスク型の多態的生成」。

| algorithm | 生成される構造体 | 固有フィールド | 定義 |
|-----------|----------------|---------------|------|
| `MatchTemplate` | `MatchTaskInfo` | `template` / `templThreshold` / `method` / `maskRange` / `colorScales` | `AsstTypes.h:712-731` |
| `OcrDetect` | `OcrTaskInfo` | `text` / `fullMatch` / `ocrReplace` / `binThreshold` | `AsstTypes.h:689-706` |
| `FeatureMatch` | `FeatureMatchTaskInfo` | `detector` / `count` / `ratio`（templは文字列1つだけ） | `AsstTypes.h:736-748` |
| `JustReturn` | 平の `TaskInfo` | （なし・認識をスキップする制御ノード） | `TaskData.cpp:497-499` |

> 認識アルゴリズムごとに必要パラメータが全く異なるため、単一structでは無駄フィールドだらけになる。algorithmで型を分けることで静的型安全性とメモリ効率を両立している。

### template/threshold/method の配列化とブロードキャスト

`TaskData.cpp:575-655` で実装される重要な規則。1タスクに複数テンプレートを指定でき、`threshold`/`method` は **単一値でも配列でも与えられる**。単一値は全テンプレートへブロードキャスト填めされる。

- **template省略時のデフォルト**: `name + ".png"`（`TaskData.cpp:578`）。ただしImplicit継承時は基底を引き継ぐ。
- **templThreshold省略時**: 基底の末尾値でresize（`TaskData.cpp:588-593`）。単一数値なら全テンプレートへ `as_double` で拡張（`TaskData.cpp:594-599`）。配列ならそのまま。
- **method**: 同様に `Ccoeff` / `RGBCount` / `HSVCount` をブロードキャスト。
- **サイズ検証**: 最終的に `templ_names.size() == templ_thresholds.size() == methods.size()` を検証（`TaskData.cpp:610-655`）。不一致は `generate_match_task_info` がnullptrを返しロード失敗。

> 「いずれか1つにマッチすればよい」を1タスクで表現するため。同じ閾値で複数テンプレートを試すのが一般的なので、単一値のブロードキャストでJSONを簡潔に書ける。

---

## 3種の継承機構

MAAの継承は核心機能。`TaskDerivedType` enum（`AsstTypes.h:534-555`）が4形態（Raw/BaseTask/Implicit/Template）を区別する。

### 同名暗黙継承（Implicit）

同名タスクが複数ファイルに現れたとき、2回目以降は **フィールド単位で上書きマージ** される（`TaskData.cpp:95-101` のlazy_parse）。これが基本のオーバーレイ動作。

### baseTask明示継承と `#none` 打消

`baseTask` キーで任意のタスクを継承元に指定する。同名暗黙マージを抑制し、`baseTask` の全フィールドを引き継いだ上で一部だけ上書きする。

- `baseTask` 含むタスクはlazy_parseで同名暗黙マージをスキップし、`baseTask` を記録（`TaskData.cpp:81-94`）。
- `baseTask == "#none"` なら継承を完全に打ち消して新規タスク化（`baseTask` キーを削除、`TaskData.cpp:90-92`）。
- `generate_raw_task_and_base`（`TaskData.cpp:413-417`）で `baseTask` を見つけると再帰的に基底を生成し、`TaskDerivedType::BaseTask` として扱う。

実装例:

```json
"RoguelikeRecruitElite0": { "baseTask": "RoguelikeRecruitElite" }  // base.json:128-135
"BattleQuickFormationSkillPage": { "baseTask": "#none" }            // YoStarJP tasks.json:6-8
```

> 国際版や派生モードで、CN版タスクの一部だけ差し替えたい場面が頻発する。`#none` は「同名CNタスクを継承せずゼロから定義」を可能にし、国際差分の制御を柔軟にする。

**罠**: 同名タスクでも `baseTask` を含むタスクはマージ方法が異なる。`baseTask` 無しはフィールド上書きマージ、`baseTask` 有りは完全置き換え。`#none` は `baseTask` 専用の打消し記号であり、普通のnextリストには使えない（そこでは別の意味/エラー）。

### `@` プレフィクス Template Task と暗黙生成

タスク名に `@` を含むと（例 `Roguelike@CloseAnnos`）、`@` 以降を基底とするTemplate Taskとして扱い、`@` 以前をprefixとする。基底タスクが存在しなくても暗黙生成を試みる。

- `generate_raw_task_and_base`（`TaskData.cpp:420-424`）で名前を `@` で走査し、右側baseが生成可能なら `prefix=左側` として `TaskDerivedType::Template` 生成。
- `allow_implicit`（`TaskData.cpp:385-391`）で `A@B@C` 形式時に中間Bが無くても右端から順に解決を試みる。
- `append_prefix`（`TaskData.cpp:960-1002`）でprefix付与。baseリスト内に既に同一prefixがあれば付与しない（重複防止、PR#2116）。`#` で始まる名前は `@` を挟まず直結。

実例: `next: ["Roguelike@CloseAnnos#next"]`（Roguelike base.json:8）。

> 「Roguelike」「Sami」などモード名でテンプレートタスク群を名前空間分離しつつ、共通基底タスクを流用するため。prefixにより異なるモードで同名ファイルでもテンプレート画像を切り替えられる。

---

## next/sub は式言語である

ここがMAAのDSL最大の威力。`next`/`sub` 等のタスクリストは単なる名前配列ではなく **式言語**（`TaskDataSymbolStream.cpp`）としてコンパイルされる。

### 演算子一覧

| 演算子 | 意味 | 例 |
|--------|------|----|
| `@` | prefix結合 | `Roguelike@CloseAnnos` |
| `+` | 和集合 | `A + B` |
| `^` | 差集合 | `(A + B) ^ C` |
| `*N` | 反復 | `A*3` |
| `()` | グルーピング | `(A + B)@(C + D)` |
| `#next` | 自タスクのnextを展開 | `Stages#next` |
| `#self` | 自タスク名 | — |
| `#back` | 呼び出し元へ戻る | — |
| `#none` | 空要素 | — |

式文法は `TaskDataSymbolStream.cpp:82-116` のコメントにEBNF定義。核心は **分配律**: `(A+B)@(C+D) = A@C + A@D + B@C + B@D`（`decode_vtasks`、`TaskDataSymbolStream.cpp:219-231`）。`+` は和、`^` は差集合（`decode_tasks`、`TaskDataSymbolStream.cpp:135-159`）。

`compile_tasklist`（`TaskData.cpp:913-958`）で最終的に文字列リストへ解決する。

### 重複制御に注意

- `next` / `exceededNext` / `onErrorNext`: `allow_duplicate=false` で重複除去（`TaskData.cpp:534-538`）。
- `sub` / `reduceOtherTimes`: `allow_duplicate=true` で重複許可。

意図的に同じタスクを複数回 `sub` に入れたい場合は挙動が変わるので注意。

### `^` 演算子の自己除去の罠

`TaskDataSymbolStream.cpp:149-158` より:

- `self_name + #self ^ #self = #none`
- `self_name + #self ^ self_name = #self`

直感と逆転しやすい。式を書くときは要注意。

> 派生タスクのnextを手書きで全列挙するのは冗長。`#next` で「基底のnextを引き継ぎつつ前置prefix」と表現でき、継承チェーン全体のnext推移を自動解決できる。

---

## 多ファイル・多クライアントのマージ

### load によるディレクトリ再帰マージ

`TaskData::load`（`TaskData.cpp:236-268`）はディレクトリを `recursive_directory_iterator` で走査して全 `.json` を1オブジェクトへマージする。同一ファイル群内での **同名タスクキーは重複エラー**（`merged.emplace` で検出）。

### lazy_parse によるオーバーレイ

`lazy_parse`（`TaskData.cpp:95-101`）で、既に存在する同名タスクには `[key]=value` でフィールド上書き。これが「CNベース＋JP差分」のオーバーレイ。

実例（YoStarJP/Roguelike/base.json:2-4）:

```json
"RoguelikeChooseSupportBtnOcr": { "text": ["サポー"] }  // textだけ差し替え
```

`ocrReplace`（YoStarJP tasks.json:48-）でOCR結果をCN正規化して共有ロジックへ流す:

```json
"ocrReplace": [["日語正規表現", "中国語"]]
```

> CN/JP/EN/krでUI文言・レイアウトが異なり、テンプレート画像・ROI・文言だけ差し替えれば認識ロジックは共通化できる。マージで「CNベース＋JP差分」を表現し、リポジトリ重複を防ぐ。

---

## ASST_DEBUG による構文検証

宣言的JSONは型チェックが効かないため、未知キーのtypoや無効regexが実行時まで潜伏する。Debugビルド限定（`#ifdef ASST_DEBUG`）でロード時に一括検出する（`TaskData.cpp:106-216` と `syntax_check` `TaskData.cpp:1060-1171`）。

- **allowed_key_under_algorithm**（`TaskData.cpp:1064-1109`）: algorithm別の許可キーセット。
- **allowed_key_under_action**（`TaskData.cpp:1112-1116`）: action別（`ClickRect`→`specificRect`、`Swipe`→`specificRect`+`rectMove`、`Input`→`inputText`）。
- **Doc例外**: `Doc`/`doc` を含むキーや `xxx_Doc`/`xxx_doc` 付きキーは例外許可（`TaskData.cpp:1118-1126`）。
- **regex検証**: `ocrReplace` のregexは `boost::regex` で実コンパイル検証（`TaskData.cpp:190-202`）。
- **colorScales必須**: `RGBCount`/`HSVCount` 法は `colorScales` 必須（`TaskData.cpp:179-188` と `generate_match_task_info` 両方で検証）。

> リリースビルドでは未知キー・不正regex・colorScales欠落は検出されず実行時まで潜伏する。開発中はDebugビルドで検証必須。anadenがRustでserdeデシリアライズなら `deny_unknown_fields` で同等機能が容易（ただしaction別の条件付き必須キー検証は別途自前で要実装）。

---

## Action種別とnext連鎖の実行時挙動

JSONが読み込まれた後の実行は `ProcessTask` が担う。task-flowの心臓部は `ProcessTask::run()` の `while` ループ（`ProcessTask.cpp:86-125`）。

### 状態機械の1反復

```mermaid
flowchart TD
    A[find_and_run_task] --> B{NodeStatus}
    B -->|Success| C[next へ切替]
    B -->|Runout 回数上限| D[exceededNext へ切替]
    B -->|RetryFailed 認識全滅| E[onErrorNext へ切替]
    B -->|Interrupted 停止要求| F[終了]
    C --> G{リスト空?}
    D --> G
    E --> G
    G -->|空| H[完了]
    G -->|非空| I[sleep task_delay]
    I --> A
```

- `to_be_recognized` を `next`/`exceeded_next`/`on_error_next` へ差し替え（`ProcessTask.cpp:86-125`）。
- 空リストで完了、`sleep(m_task_delay)` でウェイト後さらに次へ。
- `cur_task_ptr` は `on_error_next` 解決のため直前タスクを保持（`ProcessTask.cpp:84,91-95`）。

### Action種別の分岐実行

`run_action(const HitDetail&)` が `switch(task->action)` で分岐（`ProcessTask.cpp:193-233`）。

| Action | 挙動 | 戻り値 |
|--------|------|--------|
| `ClickSelf` | `hits.rect` に `rect_move` を加えて `exec_click_task` | Success |
| `ClickRect` | `task->specific_rect` をクリック | Success |
| `Swipe` | `special_params[0..3]` = `(duration, extra_swipe, slope_in, slope_out)` で `exec_swipe_task` | Success |
| `Input` | `input_text` を入力 | Success |
| `DoNothing` | 何もしない | Success |
| `Stop` | — | **Interrupted**（タスク全体終了） |

> アクションの種類と認識ロジック（algorithm）を分離し、認識結果（rect）と静的設定（specific_rect/rect_move）を組み合わせて座標を決める。StopをInterruptedで伝播させることで、アクション実行時点でもタスク全体を終了できる。

### 2段階の停止条件

「見つからない」リトライ上限と「実行回数上限」を別ステータスで扱う（`ProcessTask.cpp:243-253,320-330,348-368`）。

- **RetryFailed**: `find_and_run_task` が `m_retry_times` 回 `find_first` を試し全滅。→ `on_error_next`。
- **Runout**: `calc_time_limit` で `max_times` を算出し、`exec_times >= max_times` で（`TimesLimitType::Pre` なら実行前・`Post` なら実行後に）返却。→ `exceeded_next`。

> 「画面が変わらず永遠にクリックし続ける」のを防ぐ `max_times` と、「一時的な認識失敗」を吸収するretryを分離することで、前者は正常終了として別フローへ、後者はエラー処理へ進める。

### JustReturn ショートサーキット

`algorithm=JustReturn` のタスクは画面キャプチャ・認識をスキップして即座にヒット扱いにする（`ProcessTask.cpp:148-151`）。Swipe遷移用タスクは `algorithm: JustReturn + action: Swipe` で「必ず実行される固定アクション」を実現（Roguelike base.json:1155-1162）。

> 「認識せず必ずスワイプする」「遅延だけ入れたい」等の純粋な制御ノードを、コストの高い画像認識なしでチェーンに挿入できる。これがnextチェーンで分岐せず直線的な遷移を作る基本要素。

### 再帰的subタスクとreduce_other_times

`run_task` は `task->sub` の各要素について `ProcessTask(*this, {sub}).run()` を再帰呼び出し（`ProcessTask.cpp:300-311`）。実行後、`task->reduce_other_times` 内のタスク名の `m_exec_times` をデクリメント（`ProcessTask.cpp:288-293`）。

例: 理智薬使用タスクが「青い開始行動」の回数を-1して、前回のクリックが実は薬画面だったことを反映。

> 画面遷移の曖昧さ（同じ見た目で別状態）を回数カウントの事後補正で吸収する。subで局所フローをカプセル化しつつ、回数リミットを跨いで整合性を保てる。

### 中断可能sleep

全待機処理は中断可能。`InstHelper::sleep()` はmillisecondを最大5秒チャンクに分け、各チャンク後に `need_exit()` をチェック（`InstHelper.cpp:28-50`）。停止要求時はfalseを返し、各所のsleepの戻り値falseが `NodeStatus::Interrupted` に伝播（`ProcessTask.cpp:120,274,296,358`）。

> ユーザーの停止要求に対し、長いsleep中でも最大5秒以内に応答できる。

---

## anaden（TOML）への落とし込み

詳細は [[Declarative-Tasks-Design]] に譲るが、要点を示す。

### フォーマットはTOML

MAAがJSONなのはJSエコシステム互換のため。anadenはRustネイティブのため **TOML** を採用する（workspace依存 `toml 0.8` 追加ゼロ、コメント可、入れ子を `[[task.x.color_scale]]` でフラット化）。スキーマ例:

```toml
[task.TitleScreen]
algorithm = "match_template"   # match_template | ocr | feature | just_return
state = "TitleScreen"
roi = [520, 320, 240, 80]      # 720p 基準座標

[task.TitleScreen.match]
threshold = 0.85               # 単一値は全テンプレへブロードキャスト
method = "ccoeff"
templates = ["title_center", "tap_to_start"]

[[task.TitleScreen.color_scale]]
lower = [200, 180, 60]
upper = [255, 230, 120]

[task.TitleScreen.action]
type = "click_self"
rect_move = [0, 0, 0, 0]

[task.TitleScreen.transition]
next = ["LoadGame", "Stages#next"]
max_times = 5
post_delay_ms = 500
```

### 継承はbase 1フィールドに集約

3種継承を簡素化する:

```toml
[task.LoadGame]
base = "TitleScreen"   # (1) 親を引き継ぎ子で上書き（Option フィールド単位フォールバック）
state = "Loading"

[task.FishingRestart]
base = "#none"          # (2) 継承打消。同名があってもゼロから新規定義
algorithm = "just_return"
```

`@` プレフィクス Template Task は「テーマ別オーバーレイ」として `pipelines/<theme>/<scene>.toml` の上書きマージで表現し、分配律 `(A+B)@(C+D)` は導入しない（初期は過剰）。展開フェーズで名前→`TaskDef` の `HashMap` を構築し、循環は `CycleDetected` エラー。

### Rust struct と検証

`rust_mapping_hints` に従う:

```rust
// algorithm別のenumバリアント（serde untagged）で allowed_key_under_algorithm 相当を
// コンパイル時・ロード時に両立。deny_unknown_fields で未知キー拒否。
struct TaskDef {
    base: Option<String>,            // baseTask。None で新規、"#none" で打消
    algorithm: AlgorithmType,        // 文字列→enum、未知は Invalid
    state: GameState,
    recognizer: RecognizerSpec,      // match/ocr/feature の untagged enum
    action: ActionSpec,
    transition: TransitionSpec,      // next/exceeded_next/on_error_next (Vec<String>)
}

enum AlgorithmType { MatchTemplate, Ocr, Feature, JustReturn, Invalid }

// next式の最小DSL。nom/winnow 等でトークン化。
enum Symbol { Name(String), At, Add, Sub, Mul, SharpSelf, SharpNext, SharpBack, SharpNone }
```

### 移行の優先順位

`migration_path` に基づく:

1. **解像度正規化とROI導入**（依存追加なし・最大効果）
2. **CCOEFF_NORMED化**（opencv feature flag、純Rustフォールバック）
3. **宣言的パイプライン（task.toml）と状態追加のノーコード化** ← このページが支える段階
4. マスクと色F1
5. 前フレームキャッシュとTemplatePlanCache
6. （将来）FFT/スパース高速経路・ONNX層

各段階で `cargo nextest run` で既存テストが壊れないことを確認しながら、認識アルゴリズム層だけ差し替え `GameState`/`GameStateMachine`/`Orchestrator` は維持する。

---

## まとめ

MAAの宣言的パイプラインは「JSONで状態機械を完全に記述する」野心的设计だが、その核心は3点に集約される:

1. **algorithm別の多態的構造体**（認識パラメータの型安全な分離）
2. **3種継承 ＋ 式言語next**（差分記述と継承チェーンの自動解決）
3. **NodeStatus状態機械による実行**（Success/Runout/RetryFailed/Interrupted で遷移先を切替）

anadenはTOMLでこれを再構成し、継承を `base` 1フィールドに、式言語を `#next`/`#self` 最小限に、検証を `deny_unknown_fields` に落とし込む。これにより「状態追加のたびにコード変更と再コンパイルが必要」という現状の弱点を解消する。

次の設計詳細は [[Declarative-Tasks-Design]]、認識アルゴリズム本体は [[Template-Guide]]、全体アーキテクチャは [[Architecture]] を参照。
