# Quick Start

## 前提条件

```bash
# 1. Rust ツールチェーン
rustup update stable

# 2. ADB（Android SDK Platform Tools）
adb version

# 3. cargo-nextest
cargo install cargo-nextest --locked
```

## ビルドとテスト

```bash
# ビルド
cargo build --workspace

# テスト（32 テスト）
cargo nextest run --workspace

# ツールのみビルド
cargo build --bin anaden-tool
```

## デバイス接続

```bash
# USB 接続後、認識確認
adb devices -l

# offline の場合
adb -s <serial> reconnect
```

## 基本操作

```bash
# スクリーンショット取得
cargo run --bin anaden-tool -- capture <DEVICE_SERIAL> templates/captures/test.png

# アナザーエデン起動
cargo run --bin anaden-tool -- launch <DEVICE_SERIAL>

# 連続キャプチャ（2秒×10枚）
cargo run --bin anaden-tool -- record <DEVICE_SERIAL> templates/captures --interval 2 --count 10

# テンプレート抽出（座標指定）
cargo run --bin anaden-tool -- extract <画像> <x> <y> <w> <h> <出力>

# マッチングテスト（1/4ダウンスケール）
cargo run --bin anaden-tool -- match <画像> <テンプレート> 0.85 --scale 4
```
