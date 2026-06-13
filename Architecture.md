# Architecture

## 全体構成（Cargo workspace 6 crate）

```
anaden-helper/
├── crates/
│   ├── anaden-core/        ← ドメイン型・trait（副作用なし）
│   ├── anaden-device/      ← ADB 通信（スクリーンショット・入力）
│   ├── anaden-vision/      ← テンプレートマッチング・画面認識
│   ├── anaden-engine/      ← Sense→Think→Act メインループ
│   ├── anaden-strategies/  ← ミニゲーム戦略の実装
│   └── anaden-cli/         ← CLI エントリポイント + ツール
├── templates/              ← テンプレート画像・キャプチャ
│   ├── scenes/             ← 画面判定用テンプレート（GameState 別ディレクトリ）
│   └── captures/           ← キャプチャ保存先
├── config/                 ← 設定ファイル
└── docs/                   ← ドキュメント
```

## Sense → Think → Act ループ

```
┌──────────────────────────────────────────────────┐
│                   Orchestrator                     │
│                                                    │
│  ┌─────────┐   ┌──────────┐   ┌──────────────┐  │
│  │  SENSE   │──▶│  THINK   │──▶│     ACT      │  │
│  │ キャプチャ│   │ 状態判定  │   │ タップ/スワイプ│  │
│  │ テンプレ  │   │ 戦略選択  │   │ 待機          │  │
│  │ ート照合  │   │ 行動決定  │   │              │  │
│  └─────────┘   └──────────┘   └──────────────┘  │
│       ▲                               │          │
│       └──────── フィードバック ────────┘          │
└──────────────────────────────────────────────────┘
```

## 依存関係の方向（絶対ルール）

```
anaden-cli
  └── anaden-engine
        ├── anaden-core      （型定義のみ、I/O なし）
        ├── anaden-device    （ADB 通信）
        ├── anaden-vision    （画像認識）
        └── anaden-strategies（ミニゲーム戦略）
              └── anaden-core
```

**内側のクレートは外側を知らない。** `anaden-core` は一切の I/O を持たない。

## 各 crate の責務

| crate | 何をするか | 何をしないか |
|---|---|---|
| `anaden-core` | GameState, InputAction, Strategy trait の定義 | ファイル I/O、ADB 通信、ネットワーク |
| `anaden-device` | ADB 経由のスクリーンショット取得・入力送信 | ゲームロジック、画像認識 |
| `anaden-vision` | テンプレートマッチング → GameState 変換 | 入力実行、ADB 通信 |
| `anaden-engine` | メインループの駆動・状態遷移・エラー回復 | 直接デバイス操作・画像処理 |
| `anaden-strategies` | ミニゲーム固有の操作ロジック | デバイス通信・画像認識の直接呼び出し |
| `anaden-cli` | 設定読み込み・依存関係の組み立て | ビジネスロジック |
