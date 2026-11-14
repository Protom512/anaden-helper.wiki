# Tool Reference

> 2026-09-14 時点の実装に同期 (Issue #188 で Android 経路を削除・PC (Windows) 専用化済み。
> Issue #199/#202 で `routine` サブコマンドを追加。各記述は
> `crates/anaden-cli/src/main.rs` / `routine.rs` / `template_tool.rs` の clap 定義と突合している)。

## 1. `anaden`（メイン CLI）

6つのサブコマンドを持ちます (`crates/anaden-cli/src/template_tool.rs` の `enum Commands`):
- `run`: 宣言的パイプラインを Windows PC 上でライブ実行（`PipelineDriver` 駆動・Win32 キャプチャ/入力）
- `routine`: 複数パイプラインを1日のルーチンとして連続実行（Issue #199・後述）
- `ensure-open`: ゲームの起動・前景化状態を確認し、未起動なら起動する（CI gate）
- `launch`: 無条件起動（リカバリ用途）
- `plan-tenmei`: 天命（PlanTenmei）計画生成
- `plan-expand`: 計画の展開（PlanExpand）

かつて存在した `legacy`（旧 Orchestrator ループ）と `--target android` / `--capture scrcpy` /
ADB 系オプションは Issue #188 で削除されました。

### `anaden run` — 宣言的パイプライン実行

```bash
cargo run --bin anaden -- run <pipeline_dir> <start_task> [オプション...]

# 例: login パイプラインを実機 E2E 証跡付きで 10 サイクル実行
cargo run --bin anaden -- run templates/pipelines/login LoginTapTitlePc \
  --max-iters 10 --interval 2 --recover-launch false --evidence-run-id run-180-live-e2e
```

| 引数・オプション | デフォルト | 説明 |
|-----------------|-----------|------|
| `pipeline_dir` | (必須) | `*.toml` を格納したパイプラインディレクトリ |
| `start_task` | (必須) | 開始タスク名（`PipelineState` の初期 current） |
| `--algorithm <sse\|ccoeff>` | TOML指定依存 | 認識アルゴリズムの上書き |
| `--interval <秒>` | `1` | ループ間隔 |
| `--max-iters <回数>` | `100` | 最大サイクル数 |
| `--width <px>` | 初回キャプチャ実測 | 画面実横解像度（rescale 用） |
| `--ensure-open <bool>` | `true` | 開始時にゲームが未起動なら自動起動して生存確認を待つ |
| `--ensure-open-wait-secs <秒>` | `30` | 起動・生存確認待ちタイムアウト |
| `--recover-launch <bool>` | `true` | NoMatch 連続時のゲーム自動再起動リカバリ |
| `--recover-nomatch-threshold <回数>` | `5` | 再起動判定の NoMatch 連続回数（`0` で無効） |
| `--recover-grace-secs <秒>` | `180` | 再起動後の起動猶予 (boot-wait・Issue #210)。この期間は NoMatch streak を数えない（起動途中のゲームを再Killする再起動ストーム防止）。テンプレートがマッチすれば即座に通常動作へ復帰 |
| `--verify-after-fire <bool>` | `true` | 発火後検証（誠実検証: 発火後に再度キャプチャし、テンプレが残存＝クリック不活性なら FiredUnverified を返す） |
| `--goal <toml_str>` | なし | インライン TOML でゴール条件を指定（例: `--goal 'name="farm"\n[stop]\nLoopCount={target=50}'`） |
| `--max-recovery-attempts <回数>` | `5` | リカバリ（再起動）サイクルの上限 (`DEFAULT_MAX_RECOVERY_ATTEMPTS`) |
| `--jitter` | なし | クリック座標にジッターを載せる |
| `--jitter-seed <u64>` | なし | ジッターのシード固定（再現実験用） |
| `--report-file <path>` | なし | 実行レポートの書き出し先を指定 |
| `--no-persist` | なし | `.anaden-run/` への成果物永続化を止める |
| `--goal-file <path>` | なし | TOML ファイルからゴール条件を読み込み（`--goal` と排他） |
| `--evidence-run-id <run_id>` | なし | UC-2 E2E 証跡採取（生ログ・各サイクルスクショ・メタデータを `.omc/logs/{run-id}/` に永続化） |

### `anaden routine` — 複数 pipeline の連続実行（Issue #199）

routine 定義 (`templates/routines/<name>.toml`) の `[[steps]]` を定義順に PipelineDriver
で実行し、ステップ別 + 全体サマリを表示します。デイリールーチン（ログイン → フィールド遷移等）の
背骨となるサブコマンドです。サンプル定義 `templates/routines/daily.toml` が同梱されています。

```bash
cargo run --bin anaden -- routine <routine_path> [オプション...]

# 例: デイリールーチンを実行 + evidence 採取
cargo run --bin anaden -- routine templates/routines/daily.toml \
  --evidence-run-id routine-20260914-093000

# 定義検証のみ (dry-run・デバイスに触れない)
cargo run --bin anaden -- routine templates/routines/daily.toml --dry-run
```

| 引数・オプション | デフォルト | 説明 |
|-----------------|-----------|------|
| `routine_path` | (必須) | routine 定義 TOML のパス (例: `templates/routines/daily.toml`) |
| `--dry-run` | なし | 定義検証 + ステップ一覧表示のみで実行しない (デバイスに触れない・常に exit 0) |
| `--evidence-run-id <run_id>` | なし | `routine-summary.txt` + `routine-metadata.json` を `.omc/logs/{run-id}/` へ永続化。無効な run-id (空・`/`/`\`/`..` 含む) は warn のみで採取なし |

**routine 定義 TOML スキーマ** (`anaden-engine` の `RoutineDef`・`deny_unknown_fields`):

```toml
name = "daily"

[[steps]]
name         = "login"                      # ステップ表示名 (サマリ・履歴で参照)
pipeline_dir = "templates/pipelines/login"  # `run` と同一規約 (相対 / 絶対 / bare name)
start_task   = "LoginTapTitlePc"            # pipeline の TaskDef `name` と一致必須
max_iters    = 150                          # 最大サイクル数 (既定 100)
interval     = 2                            # ループ間隔秒 (既定 1)
on_failure   = "stop"                       # "stop" (既定・残りステップ中止) | "skip" (次へ継続)
```

- `pipeline_dir` は `run` と同一の候補順で解決されます: パス自体 → workspace ルート相対 →
  `templates/pipelines/<name>` (bare name 指定可)。
- 起動保証 (ゲーム未起動なら自動起動・30 秒) は routine 冒頭で 1 回のみ。失敗しても
  warn で継続します (`run` と同じ soft-fail 契約)。
- 各ステップは `run` と同じ構成で実行します: 誠実検証 (発火後検証) ON・
  NoMatch 連続 5 回でゲーム再起動リカバリ。再起動は Issue #210 対策を含みます:
  既存ゲームプロセスを終了待ちしてからランチャーを 1 回だけ起動し (二重起動防止)、
  再起動後 180 秒 (固定・`run` の `--recover-grace-secs` 既定と同値) は NoMatch streak を
  数えない起動猶予 (boot-wait) に入ります。猶予中もキャプチャは継続し、タイトル
  テンプレートがマッチすれば即座に通常動作へ復帰します (マッチ = 起動完了のシグナル)。
- Ctrl+C で routine 全体を協調的キャンセル (実行中ステップはその場で打ち切り・
  サマリは aborted、exit 2)。

**終了コード契約**（`run` と異なるので注意）:
- `0`: 全ステップが失敗なく実行完了
- `2`: 失敗ステップあり / 中断（`on_failure=stop`・割り込み・`skipped` ステップあり）。
  MaxIterations 到達かつ一度も発火していないステップ (no_fire) も失敗扱いです
  (Issue #210 — サイクルを使い切って何も起こせなかったステップを「完了」と報告しない)
- `1`: routine 読込・検証失敗等のハードエラー

GUI (`anaden-studio`) の戦略タブ末尾「ルーチン」セクションからも実行できます。
evidence 採取チェック (既定 ON) を付けたまま実行すると
`--evidence-run-id routine-<YYYYMMDD-HHMMSS>` が自動付与され、実行履歴の詳細から
evidence ディレクトリ (`.omc/logs/<run-id>/`) を確認できます (Issue #202)。
詳細は [Template-Studio-Guide](Template-Studio-Guide)。

### `anaden ensure-open` — 起動確認・前景化

ゲームが起動・前景化されているか確認し、未起動なら起動して生存を確認します（独立 CI gate）。

```bash
cargo run --bin anaden -- ensure-open [--wait-secs <secs>]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--wait-secs <secs>` | `30` | 起動・前景化待ちのタイムアウト秒数 |
| `--readiness <bool>` | `true` | 起動後の生存確認（TCP ソケット/フレーム変化）を行う |

**終了コード契約（run とは異なる）**: AlreadyOpen / Launched → `0`（成功）・Timeout → `2`（gate 失敗）・ハードエラー → `1`・**NotReady → `3`**（`contract.rs:11` `EXIT_NOT_READY`。splash-hang 検出 = フレーム不変かつ TCP ソケット 0 で fail-closed、`main.rs:600`）。非ゼロ = timeout と短絡しないこと — CI gate は `3` を明示扱いすること。`run` は Timeout を soft warn として継続するが、本サブコマンドは非ゼロ終了します。

### `anaden launch` — 無条件起動

起動状態チェックを行わず直接起動コマンドを発行します（強制リカバリ用途）。

```bash
cargo run --bin anaden -- launch [--wait-secs <secs>]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--wait-secs <secs>` | `30` | 起動・前景化待ちのタイムアウト秒数 |

---

## 2. `anaden-studio`（GUI ツール）

テンプレート作成・バッチ評価・パイプライン実行・実行履歴に加え、**実演オーサリングモード**
（Issue #190）を提供する統合デスクトップ GUI。

```bash
cargo run --bin anaden-studio
```

- **作成モード**: スクリーンショットやライブキャプチャからマウスドラッグで ROI を選択し、
  正例／負例に対する識別力・ヒートマップをリアルタイム確認して保存。
  保存時に**無構造テンプレ警告**（輝度 stddev < 20.0 の単色画像 = ccoeff で原理的に
  match しない・Issue #184）と **needle/roi 幅警告**（Issue #187）が出ます（fail-visible）。
- **実演オーサリングモード** (Issue #190): ライブビュー上のクリックがそのままゲームへ
  SendInput 注入され（トグル制御・既定無効）、ドラッグで認識領域を指定して
  テンプレート保存＋ステップ記録。このループを積み上げて1本のシナリオとして保存できる。
  詳細は [Template-Studio-Guide](Template-Studio-Guide)。
- **バッチ評価モード**: 保存済みテンプレート群をテスト画像ディレクトリに一括適用し、
  混同行列・正答率・感度・特異性を算出。
- **パイプラインランナー**: GUI 上でパイプライン戦略・引数を選択し、バックグラウンド実行・
  リアルタイムログ（stdout/stderr 分離）・ステータスサマリを確認。
- **実行履歴**: 過去の実行結果（成功／失敗／終了コード／実行時間）を一覧・詳細確認。

スクリプト模擬オーサリングの example もあります（`crates/anaden-studio/examples/authoring_demo.rs`）。

---

## 3. `anaden-tool`（開発・デバッグ用 CLI）

4サブコマンド（ADB 依存の `capture` / `launch` / `record` / `explore` は Issue #188 で削除）。

### `extract` — テンプレート領域抽出

```bash
cargo run --bin anaden-tool -- extract <screenshot.png> <x> <y> <w> <h> <output.png>
```

### `match` — テンプレートマッチングテスト

```bash
cargo run --bin anaden-tool -- match <screenshot.png> <template.png> [threshold] [--scale N]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `threshold` | `0.95` | 信頼度閾値（0.0〜1.0） |
| `--scale N`（`-s`） | `4` | ダウンスケール倍率（4=1/4に縮小） |

### `detect` — テンプレート投票判定

`SceneDetector` でディレクトリ内の全テンプレートを照合し、最も信頼度の高いシーンを判定します。

```bash
cargo run --bin anaden-tool -- detect <screenshot.png> [--templates <dir>] [--threshold <float>]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--templates <dir>`（`-t`） | `./templates/scenes` | テンプレートディレクトリ |
| `--threshold <float>`（`-c`） | `0.85` | 信頼度閾値 |

### `run-pipeline` — 宣言的パイプライン 1 ステップ Dry-run

画面へ実際に入力を発火せず、画面認識・コマンド生成・次タスク遷移のみを検証します。

```bash
cargo run --bin anaden-tool -- run-pipeline <screenshot.png> <pipeline_dir> <start_task> [--algorithm sse|ccoeff]
```

| 引数・オプション | 必須 | 説明 |
|-----------------|------|------|
| `<screenshot>` | ✓ | スクリーンショット画像（元解像度 PNG）。内部で `ScreenScaler` により正規化 |
| `<pipeline_dir>` | ✓ | `*.toml` を格納したパイプラインディレクトリ（各 1 ファイル = 1 タスク） |
| `<start_task>` | ✓ | 開始タスク名（`PipelineState` の初期 current） |
| `--algorithm sse\|ccoeff` | — | 認識アルゴリズムの上書き。未指定時は TOML の `algorithm` を尊重 |

実行後の表示例:
- マッチ時: `✅ マッチ: <task> / 入力: Tap(x,y)|Swipe(from→to)|なし / 次: <next_task>`
- 非マッチ時: `❌ 非マッチ: <task> は現在の画面で検出されませんでした`
