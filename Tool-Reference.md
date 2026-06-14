# Tool Reference

## `anaden`（メイン CLI）

```bash
cargo run --bin anaden -- --device <DEVICE_SERIAL> --templates ./templates/scenes
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--device <serial>` | `localhost:5555` | ADB デバイスシリアル |
| `--templates <dir>` | `./templates/scenes` | テンプレートディレクトリ |
| `--interval <ms>` | `500` | メインループの間隔 |
| `--threshold <float>` | `0.85` | 信頼度閾値 |
| `--timeout <secs>` | `0` | 最大実行時間（0=無制限） |
| `--config <file>` | なし | TOML 設定ファイル |

## `anaden-tool`（開発・デバッグ用）

### `capture` — スクリーンショット取得

```bash
cargo run --bin anaden-tool -- capture <serial> [output.png]
```

### `extract` — テンプレート領域抽出

```bash
cargo run --bin anaden-tool -- extract <画像> <x> <y> <w> <h> <出力.png>
```

### `match` — テンプレートマッチングテスト

```bash
cargo run --bin anaden-tool -- match <画像> <テンプレート> [閾値] [--scale N]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `閾値` | `0.85` | 信頼度閾値（0.0〜1.0） |
| `--scale N` | `4` | ダウンスケール倍率（4=1/4に縮小） |

### `launch` — アナザーエデン起動

```bash
cargo run --bin anaden-tool -- launch <serial>
```

### `record` — 連続キャプチャ

```bash
cargo run --bin anaden-tool -- record <serial> [出力dir] [--interval N] [--count N]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--interval N` | `2` | キャプチャ間隔（秒） |
| `--count N` | `10` | キャプチャ枚数 |

### `detect` — テンプレート投票判定

`SceneDetector` でディレクトリ内の全テンプレートを投票し、最も信頼度の高いシーンを判定する。

```bash
cargo run --bin anaden-tool -- detect <画像> [--templates <dir>] [--threshold <float>]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--templates <dir>` | `./templates/scenes` | テンプレートディレクトリ |
| `--threshold <float>`（`-c`） | `0.85` | 信頼度閾値 |

> 注: `detect` の `--threshold`（CLI 既定 0.85）は anaden 本体 CLI と同じ **anaden-tool 認証側** の既定値。後述 `run-pipeline` が読む `TaskDef` の TOML 閾値省略時既定値は **0.95**（`MatchConfidence::DEFAULT_THRESHOLD`）で別物。

### `explore` — テンプレート自動収集

ADB 接続先でキャプチャを繰り返し、類似画像をグループ化・抽出・検証してテンプレートとして保存する。

```bash
cargo run --bin anaden-tool -- explore <serial> [--output <dir>] [--interval N] [--duration N]
```

| オプション | デフォルト | 説明 |
|-----------|-----------|------|
| `--output <dir>`（`-o`） | `./templates/scenes` | テンプレート出力ディレクトリ |
| `--interval <秒>`（`-i`） | `3` | キャプチャ間隔（秒） |
| `--duration <秒>`（`-d`） | `60` | 収集時間（0=無制限、Ctrl+C で停止） |

### `run-pipeline` — 宣言的パイプライン1ステップ実行

`*.toml` で宣言したタスク（[[Declarative-Tasks-Design]]）を1ステップだけ実行し、認識結果・入力コマンド・次タスクを表示する。**1ステップのみ・デバイスへ発火しない**（実際の Tap/Swipe は行わない）。

```bash
cargo run --bin anaden-tool -- run-pipeline <screenshot.png> <pipeline_dir> <start_task> [--algorithm sse|ccoeff]
```

| 引数・オプション | 必須 | 説明 |
|-----------------|------|------|
| `<screenshot>` | ✓ | スクリーンショット画像（元解像度PNG）。内部で `ScreenScaler` により幅1280（720p基準）へ正規化する |
| `<pipeline_dir>` | ✓ | `*.toml` を格納したパイプラインディレクトリ（各1ファイル=1タスク） |
| `<start_task>` | ✓ | 開始タスク名（`PipelineState` の初期 current） |
| `--algorithm sse\|ccoeff` | — | algorithm 上書き。未指定時は TOML の `algorithm` を尊重。不正値は即エラー |

実行後の表示:

- マッチ時 — `✅ マッチ: <task> / 入力: Tap(x,y)|Swipe(from→to)|なし / 次: <next_task>`
- 非マッチ時 — `❌ 非マッチ: <task> は現在の画面で検出されませんでした`

> **TOML 例** — `pipeline_dir` に置く `*.toml` の書き方は [[Declarative-Tasks-Design]] の「実装済み範囲」セクション（フラット `TaskDef`・インライン `action`）。`[task.<name>]` 名前空間や `[transition]`/`[match]` サブテーブルは**未実装**（記述すると読込エラーになる）。閾値省略時は `0.95`。
