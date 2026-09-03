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
└── docs/                   ← ドキュメント・Wiki・ダイアグラム
```

---

## ランタイムアーキテクチャ（4 信頼境界 & 10 コアコンポーネント）

> 💡 **インタラクティブ HTML ダイアグラム**: [`docs/diagrams/runtime-architecture.html`](file:///C:/Users/black/git-repo/anaden-helper/docs/diagrams/runtime-architecture.html)
> （Archify により生成されたダーク／ライトテーマ対応、章別フォーカスビュー、ズーム対応のスタンドアロン SVG/HTML）

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ [User Interface Layer]                                                      │
│   ├── anaden CLI (anaden-cli: Run / Ensure-Open / Tool)                     │
│   └── anaden-studio (anaden-studio: egui Desktop GUI & Live Logs)           │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ (Primary Path: 実行開始)
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Automation Engine & Vision Core]                                           │
│   ├── Pipeline Driver (anaden-engine: Sense→Think→Act 駆動ループ)           │
│   │     ├─▶ Core & Goals (anaden-core: 純粋ドメイン型・Goal 評価・I/O ゼロ)  │
│   │     └─▶ Vision Engine (anaden-vision: SSE / Ccoeff / Lanczos3)          │
│   │           └─▶ Templates & Tasks (720p 基準正規化 TOML/PNG 資産)         │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ (Primary Path: アクション送信)
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Device Adaptation Layer]                                                   │
│   ├── Android Adapter (anaden-device: ADB screencap & scrcpy タッチ注入)     │
│   └── Windows Adapter (anaden-device: Win32 PrintWindow & SendInput)        │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ (Primary Path: デバイス制御)
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Target Game Environments]                                                  │
│   ├── Android (Pixel 7a: 2400×1080 横画面)                                  │
│   └── Windows PC (AnotherEden.exe: RAW 1258×708 クライアント領域)            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 主要実行パス（Primary Path）

1. **User Trigger**: `anaden CLI`（または `anaden-studio`）から `PipelineDriver` を起動。
2. **Sense**: `PipelineDriver` がデバイスアダプタ経由でスクリーンショットを取得し、`VisionEngine` で 720p 基準スケーリング（`Lanczos3`）およびテンプレート照合を実施。
3. **Think**: マッチ信頼度と `anaden-core` のゴール条件・タスク定義に基づき、次アクションと遷移先タスクを決定。
4. **Act**: デバイスアダプタ（Android: `scrcpy` / ADB, PC: `SendInput`）経由でタップ・クリックを発火。
5. **Verify**: 発火後にもう一度画面を取得し、テンプレートの消失を確認（誠実検証）して次サイクルへ。

---

## Sense → Think → Act ループ

> 💡 **インタラクティブ実行シーケンス図**: [`docs/diagrams/sense-think-act.html`](file:///C:/Users/black/git-repo/anaden-helper/docs/diagrams/sense-think-act.html)
> （Archify により生成された Sense / Think / Act / Verify の一連のメッセージパッシング・ライフサイクル詳細図）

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
