# Quick Start

## 前提条件

```bash
# 1. Rust ツールチェーン（edition 2024 対応）
rustup update stable

# 2. ADB（Android SDK Platform Tools）※ Android 実機利用時
adb version

# 3. cargo-nextest
cargo install cargo-nextest --locked
```

## ビルドとテスト

```bash
# 全ワークスペースのビルド
cargo build --workspace

# 全テストの実行
cargo nextest run --workspace

# 各バイナリの個別ビルド
cargo build --bin anaden        # メイン CLI
cargo build --bin anaden-tool   # 開発・検証ツール
cargo build --bin anaden-studio # GUI ツール
```

## デバイス接続（Android の場合）

```bash
# USB 接続後、認識確認
adb devices -l

# offline の場合
adb -s <serial> reconnect
```

## 基本操作

### 1. 宣言的パイプラインの実行（メイン CLI: `anaden`）

```bash
# Android 実機でパイプライン実行
cargo run --bin anaden -- run <pipeline_dir> <start_task> <serial>

# PC 版 (Windows) でパイプライン実行（ADB 不要）
cargo run --bin anaden -- run <pipeline_dir> <start_task> --target windows

# ゲームの起動状態確認・自動前景化
cargo run --bin anaden -- ensure-open <serial>
```

### 2. GUI ツール（`anaden-studio`）

```bash
# Studio GUI 起動（ROI 選択、ライブスコア、バッチ評価、パイプライン実行・ログ）
cargo run --bin anaden-studio
```

### 3. 開発・検証ツール（`anaden-tool`）

```bash
# スクリーンショット取得
cargo run --bin anaden-tool -- capture <serial> templates/captures/test.png

# アナザーエデン起動
cargo run --bin anaden-tool -- launch <serial>

# テンプレート抽出（座標指定: x, y, width, height）
cargo run --bin anaden-tool -- extract <画像> <x> <y> <w> <h> <出力>

# マッチングテスト（1/4 ダウンスケール）
cargo run --bin anaden-tool -- match <画像> <テンプレート> 0.85 --scale 4

# ディレクトリ内全テンプレートによるシーン投票判定
cargo run --bin anaden-tool -- detect <画像> --templates ./templates/scenes

# パイプライン1ステップ Dry-run（入力発火なしで認識・次タスク遷移のみ確認）
cargo run --bin anaden-tool -- run-pipeline <画像> <pipeline_dir> <start_task>
```
