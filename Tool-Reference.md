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
