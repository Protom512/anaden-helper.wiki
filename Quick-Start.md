# Quick Start

> 2026-09-13 時点の実装に同期。anaden-helper は **PC (Windows) 専用**です
> （Android 端末サポートは Issue #188 で削除 — 経緯は [Device-Notes](Device-Notes)）。

## 前提条件

```bash
# 1. Rust ツールチェーン（edition 2024 対応）
rustup update stable

# 2. cargo-nextest
cargo install cargo-nextest --locked

# 3. Windows 版ゲームクライアント（キャプチャは Win32 / 入力は SendInput）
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

## 基本操作

### 1. 宣言的パイプラインの実行（メイン CLI: `anaden`）

```bash
# パイプライン実行（PC 版・ADB/--target 等は不要）
cargo run --bin anaden -- run <pipeline_dir> <start_task>

# 例: login パイプライン
cargo run --bin anaden -- run templates/pipelines/login LoginTapTitlePc --max-iters 10 --interval 2

# ゲームの起動状態確認・自動起動（CI gate）
cargo run --bin anaden -- ensure-open
```

### 1b. デイリールーチンの連続実行（`anaden routine`・Issue #199）

複数 pipeline を1日のルーチンとして順次実行します（定義は
`templates/routines/<name>.toml`・サンプル `daily.toml` 同梱）。

```bash
# 定義検証のみ（dry-run・デバイスに触れない）
cargo run --bin anaden -- routine templates/routines/daily.toml --dry-run

# 実行 + evidence 採取（.omc/logs/{run-id}/ にサマリ・メタデータを永続化）
cargo run --bin anaden -- routine templates/routines/daily.toml \
  --evidence-run-id routine-20260914-093000
```

終了コードは 0=全ステップ完了 / 2=失敗・中断あり / 1=定義読込・検証エラー。
GUI の戦略タブ末尾「ルーチン」セクションからも同じ実行ができます
（evidence 採取チェックは既定 ON・Issue #202）。
引数の詳細は [Tool-Reference](Tool-Reference)。

### 2. GUI ツール（`anaden-studio`）

```bash
# Studio GUI 起動（ROI 選択、ライブスコア、バッチ評価、パイプライン実行・ログ、実演オーサリング）
cargo run --bin anaden-studio
```

実演オーサリングモード（Issue #190）: ライブビュー上のクリックでゲームを操作しながら
（トグル制御・既定は無効）、ドラッグで認識領域を指定してシナリオを積み上げられます。
詳細は [Template-Studio-Guide](Template-Studio-Guide)。

### 3. 開発・検証ツール（`anaden-tool`）

```bash
# テンプレート抽出（座標指定: x, y, width, height）
cargo run --bin anaden-tool -- extract <画像> <x> <y> <w> <h> <出力>

# マッチングテスト（1/4 ダウンスケール）
cargo run --bin anaden-tool -- match <画像> <テンプレート> 0.85 --scale 4

# ディレクトリ内全テンプレートによるシーン投票判定
cargo run --bin anaden-tool -- detect <画像> --templates ./templates/scenes

# パイプライン1ステップ Dry-run（入力発火なしで認識・次タスク遷移のみ確認）
cargo run --bin anaden-tool -- run-pipeline <画像> <pipeline_dir> <start_task>
```

（ADB 依存の `capture` / `launch` / `record` / `explore` サブコマンドは Issue #188 で削除）
