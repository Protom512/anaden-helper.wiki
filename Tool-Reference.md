# Tool Reference

## 1. `anaden`（メイン CLI）

4つのサブコマンドを持ちます:
- `run`: 宣言的パイプラインを ADB 実機または Windows PC 上でライブ実行（`PipelineDriver` 駆動）
- `ensure-open`: ゲームの起動・前景化状態を確認し、未起動なら起動する（CI gate）
- `launch`: 無条件起動（リカバリ用途）
- `legacy`: 旧来の命令型 `Orchestrator` ループ（後方互換）

### `anaden run` — 宣言的パイプライン実行

```bash
# Android 実機で実行
cargo run --bin anaden -- run <pipeline_dir> <start_task> [serial] [オプション...]

# Windows PC 版で実行（serial 不要）
cargo run --bin anaden -- run <pipeline_dir> <start_task> --target windows [オプション...]
```

| 引数・オプション | デフォルト | 説明 |
|-----------------|-----------|------|
| `pipeline_dir` | (必須) | `*.toml` を格納したパイプラインディレクトリ |
| `start_task` | (必須) | 開始タスク名（`PipelineState` の初期 current） |
| `serial` | 省略可 | ADB デバイスシリアル（`--target windows` 時は不要） |
| `--target <android\|windows>` | `android` | 実行ターゲットプラットフォーム |
| `--algorithm <sse\|ccoeff>` | TOML指定依存 | 認識アルゴリズムの上書き |
| `--interval <秒>` | `1` | ループ間隔 |
| `--max-iters <回数>` | `100` | 最大サイクル数 |
| `--width <px>` | 実測値 | デバイス実横解像度（rescale 用） |
| `--ensure-open <bool>` | `true` | 開始時にゲームが未起動/非前景なら自動起動して前景化を待つ |
| `--ensure-open-wait-secs <秒>` | `30` | 前景化待ちタイムアウト |
| `--recover-launch <bool>` | `true` | NoMatch 連続時のゲーム自動再起動リカバリ |
| `--recover-nomatch-threshold <回数>` | `5` | 再起動判定の NoMatch 連続回数 |
| `--capture <screencap\|scrcpy>` | `screencap` | キャプチャ方式（`scrcpy` は常駐受信・feature 必要） |
| `--input <adb\|scrcpy>` | `adb` | 入力方式（`scrcpy` は input 無視回避用・feature 必要） |
| `--verify-after-fire <bool>` | `true` | 発火後検証（誠実検証: テンプレ消失確認で偽成功を排除） |
| `--goal <toml_str>` | なし | インライン TOML でゴール条件を指定（例: `--goal 'name="farm"\n[stop]\nLoopCount={target=50}'`） |
| `--goal-file <path>` | なし | TOML ファイルからゴール条件を読み込み |
| `--evidence-run-id <run_id>` | なし | UC-2 E2E 証跡採取（生ログ・各サイクルスクショ・メタデータを永続化） |

### `anaden ensure-open` — 起動確認・前景化

ゲームが起動・前景化されているか確認し、未起動なら起動して前景化を待機します（CI gate 用途）。

```bash
# Android 実機
cargo run --bin anaden -- ensure-open [serial] [--wait-secs <secs>]

# Windows PC 版（serial 不要）
cargo run --bin anaden -- ensure-open --target windows [--wait-secs <secs>]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `serial` | 省略可 | ADB デバイスシリアル（`--target android` 時） |
| `--target <android\|windows>` | `android` | 実行ターゲットプラットフォーム |
| `--wait-secs <secs>` | `30` | 起動・前景化待ちのタイムアウト秒数 |

### `anaden launch` — 無条件起動

起動状態チェックを行わず直接起動コマンドを発行します（強制リカバリ用途）。

```bash
cargo run --bin anaden -- launch [serial] [--target <android|windows>] [--wait-secs <secs>]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `serial` | 省略可 | ADB デバイスシリアル（`--target android` 時） |
| `--target <android\|windows>` | `android` | 実行ターゲットプラットフォーム |
| `--wait-secs <secs>` | `30` | 起動・前景化待ちのタイムアウト秒数 |

### `anaden legacy` — 旧来 Orchestrator 実行

```bash
cargo run --bin anaden -- legacy --device <DEVICE_SERIAL> --templates ./templates/scenes
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--device <serial>` | `localhost:5555` | ADB デバイスシリアル |
| `--templates <dir>` | `./templates/scenes` | テンプレートディレクトリ |
| `--interval <ms>` | `500` | メインループの間隔 |
| `--threshold <float>` | `0.85` | 信頼度閾値 |
| `--timeout <secs>` | `0` | 最大実行時間（0=無制限） |
| `--config <file>` | なし | TOML 設定ファイル |

---

## 2. `anaden-studio`（GUI ツール）

テンプレート作成（Authoring）、バッチ評価（Batch）、パイプライン実行（Runner）、実行履歴（History）を提供する統合デスクトップ GUI。

```bash
cargo run --bin anaden-studio
```

- **作成モード**: スクリーンショットやライブ ADB からマウスドラッグで ROI を選択し、正例／負例に対する識別力・ヒートマップをリアルタイム確認して保存。
- **バッチ評価モード**: 保存済みテンプレート群をテスト画像ディレクトリに一括適用し、混同行列・正答率・感度・特異性を算出。
- **パイプラインランナー**: GUI 上でパイプライン戦略・引数を選択し、バックグラウンド実行・リアルタイムログ（stdout/stderr 分離）・ステータスサマリを確認。
- **実行履歴**: 過去の実行結果（成功／失敗／終了コード／実行時間）を一覧・詳細確認。

---

## 3. `anaden-tool`（開発・デバッグ用 CLI）

### `capture` — スクリーンショット取得

```bash
cargo run --bin anaden-tool -- capture <serial> [output.png]
```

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

### `explore` — テンプレート自動収集

ADB 接続先で定期キャプチャを行い、類似画面のクラスタリング・テンプレート自動抽出を行います。

```bash
cargo run --bin anaden-tool -- explore <serial> [--output <dir>] [--interval N] [--duration N]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--output <dir>`（`-o`） | `./templates/scenes` | テンプレート出力先 |
| `--interval <秒>`（`-i`） | `3` | キャプチャ間隔 |
| `--duration <秒>`（`-d`） | `60` | 収集秒数（0=無制限、Ctrl+C で停止） |

### `launch` — ゲーム起動

```bash
cargo run --bin anaden-tool -- launch <serial>
```

### `record` — 連続キャプチャ

```bash
cargo run --bin anaden-tool -- record <serial> [output_dir] [interval] [count]
```

| 引数 | デフォルト | 説明 |
|------|-----------|------|
| `<serial>` | (必須) | ADB デバイスシリアル |
| `[output_dir]` | `templates/captures` | 保存先ディレクトリ |
| `[interval]` | `2` | キャプチャ間隔（秒） |
| `[count]` | `10` | 連続キャプチャ枚数 |

### `run-pipeline` — 宣言的パイプライン 1 ステップ Dry-run

デバイスへ実際に入力（Tap/Swipe）を発火せず、画面認識・コマンド生成・次タスク遷移のみを検証します。

```bash
cargo run --bin anaden-tool -- run-pipeline <screenshot.png> <pipeline_dir> <start_task> [--algorithm sse|ccoeff]
```

| 引数・オプション | 必須 | 説明 |
|-----------------|------|------|
| `<screenshot>` | ✓ | スクリーンショット画像（元解像度 PNG）。内部で `ScreenScaler` により幅 1280（720p 基準）へ正規化 |
| `<pipeline_dir>` | ✓ | `*.toml` を格納したパイプラインディレクトリ（各 1 ファイル = 1 タスク） |
| `<start_task>` | ✓ | 開始タスク名（`PipelineState` の初期 current） |
| `--algorithm sse\|ccoeff` | — | 認識アルゴリズムの上書き。未指定時は TOML の `algorithm` を尊重 |

実行後の表示例:
- マッチ時: `✅ マッチ: <task> / 入力: Tap(x,y)|Swipe(from→to)|なし / 次: <next_task>`
- 非マッチ時: `❌ 非マッチ: <task> は現在の画面で検出されませんでした`

