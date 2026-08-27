# Architecture

## 全体構成（Cargo workspace 7 crate）

```
anaden-helper/
├── crates/
│   ├── anaden-core/        ← ドメイン型・trait・Goal（副作用なし）
│   ├── anaden-device/      ← デバイス通信（Android ADB/scrcpy + Windows PC Win32 API）
│   ├── anaden-vision/      ← テンプレートマッチング・画面認識・スケーリング
│   ├── anaden-engine/      ← Sense→Think→Act メインループ・PipelineDriver・回復
│   ├── anaden-strategies/  ← ミニゲーム戦略の実装
│   ├── anaden-cli/         ← CLI エントリポイント（anaden / anaden-tool）
│   └── anaden-studio/      ← GUI ツール（ROI 選択・評価・パイプライン実行・履歴）
├── templates/              ← テンプレート画像・キャプチャ
│   ├── scenes/             ← 画面判定用テンプレート（GameState / Pipeline 別ディレクトリ）
│   └── captures/           ← キャプチャ保存先・プローブ PNG
├── config/                 ← 設定ファイル・宣言的パイプライン TOML
└── docs/                   ← ドキュメント・Wiki
```

## Sense → Think → Act ループ

```
┌────────────────────────────────────────────────────────┐
│                   Orchestrator / Driver                │
│                                                        │
│  ┌──────────┐   ┌────────────┐   ┌──────────────────┐  │
│  │  SENSE   │──▶│   THINK    │──▶│       ACT        │  │
│  │ キャプチャ │   │ 状態判定   │   │ タップ/スワイプ/   │  │
│  │ テンプレ  │   │ 戦略/遷移  │   │ キー/マウス送信   │  │
│  │ 照合      │   │ 行動決定   │   │ 待機             │  │
│  └──────────┘   └────────────┘   └──────────────────┘  │
│       ▲                                   │            │
│       └────────── 誠実検証 / 反復 ─────────┘            │
└────────────────────────────────────────────────────────┘
```

## 依存関係の方向（絶対ルール）

```
anaden-cli ─────────┐
                    ▼
anaden-studio ──▶ anaden-engine
                    ├── anaden-core      （型定義・Goal のみ、I/O なし）
                    ├── anaden-device    （ADB / scrcpy / Win32 API）
                    ├── anaden-vision    （画像認識・スケーリング）
                    └── anaden-strategies（ミニゲーム戦略）
                          └── anaden-core
```

**内側のクレートは外側を知らない。** `anaden-core` は一切の I/O を持たない。

## 各 crate の責務

| crate | 何をするか | 何をしないか |
|---|---|---|
| `anaden-core` | `GameState`, `InputAction`, `Strategy`, `Goal` trait・型の定義 | ファイル I/O、ADB 通信、ネットワーク、Windows API |
| `anaden-device` | Android (ADB / scrcpy) & Windows (PrintWindow / SendInput) 通信・キャプチャ | ゲームロジック、画像認識 |
| `anaden-vision` | テンプレートマッチング（SSE / TM_CCOEFF_NORMD）、720p スケーリング、ROI 抽出 | 入力実行、デバイス通信 |
| `anaden-engine` | メインループ駆動、`PipelineDriver`、状態遷移、エラー回復（再起動/前景化）、誠実検証 | 直接デバイス操作・画像処理アルゴリズム実装 |
| `anaden-strategies` | ミニゲーム固有の操作ロジック | デバイス通信・画像認識の直接呼び出し |
| `anaden-cli` | CLI 引数パース、サブコマンド（`run`, `ensure-open`, `launch`, `legacy`）、ツール提供 | ビジネスロジック |
| `anaden-studio` | GUI（eframe / egui）、ROI 選択・ライブスコア、バッチ評価、パイプライン実行・ログ・履歴 | デバイス低レベルプロトコル実装 |
