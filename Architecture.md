# Architecture

> 2026-09-13 時点の実装に同期（Issue #188 で Android 経路を削除・PC (Windows) 専用化。
> Issue #190 で実演オーサリングモードを追加）。

## 全体構成（Cargo workspace 7 crate）

```
anaden-helper/
├── crates/
│   ├── anaden-core/        ← ドメイン型・trait・Goal（副作用なし）
│   ├── anaden-device/      ← Windows PC Win32 API（PrintWindow / SendInput）+ ensure・エラー型
│   ├── anaden-vision/      ← テンプレートマッチング・画面認識・スケーリング・テンプレ品質検証
│   ├── anaden-engine/      ← Sense→Think→Act メインループ・PipelineDriver
│   ├── anaden-strategies/  ← パイプラインカタログ（strategy 定義）
│   ├── anaden-cli/         ← CLI エントリポイント（anaden / anaden-tool）
│   └── anaden-studio/      ← GUI ツール（ROI 選択・評価・実演オーサリング・パイプライン実行・履歴）
├── templates/              ← テンプレート画像・キャプチャ
│   ├── scenes/             ← 画面判定用テンプレート（GameState / Pipeline 別ディレクトリ）
│   ├── pipelines/          ← 宣言的パイプライン TOML + needle PNG
│   └── captures/           ← キャプチャ保存先・プローブ PNG
└── docs/                   ← ドキュメント・Wiki・ダイアグラム
```

---

## ランタイムアーキテクチャ（3 信頼境界）

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ [User Interface Layer]                                                      │
│   ├── anaden CLI (anaden-cli: run / ensure-open / launch / tool)            │
│   └── anaden-studio (anaden-studio: egui Desktop GUI・実演オーサリング)      │
└──────────────────────────────────────────────┬──────────────────────────────┘
                                               │ (Primary Path: 実行開始)
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Automation Engine & Vision Core]                                           │
│   ├── Pipeline Driver (anaden-engine: pipeline_runner 純粋 tick +           │
│   │     pipeline_driver Win32 発火の単層構成)                                │
│   │     ├─▶ Core & Goals (anaden-core: 純粋ドメイン型・Goal 評価・I/O ゼロ)  │
│   │     └─▶ Vision Engine (anaden-vision: SSE / Ccoeff / Lanczos3           │
│   │           + template_quality 品質検証)                                  │
│   │           └─▶ Templates & Tasks (720p 基準正規化 TOML/PNG 資産)         │
└──────────────────────────────────────────────┬──────────────────────────────┘
                                               │ (Primary Path: アクション送信)
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Device Adaptation Layer]                                                   │
│   └── Windows Adapter (anaden-device: Win32 PrintWindow & SendInput)        │
└──────────────────────────────────────────────┬──────────────────────────────┘
                                               │ (Primary Path: デバイス制御)
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Target Game Environment]                                                   │
│   └── Windows PC (AnotherEden.exe: RAW 1258×708 クライアント領域)            │
└─────────────────────────────────────────────────────────────────────────────┘
```

（Android Adapter は Issue #188 で削除。旧 orchestrator / recovery / state_machine の
命令型並行実装も解消され、engine は pipeline_runner + pipeline_driver の単層構成です。）

### 主要実行パス（Primary Path）

1. **User Trigger**: `anaden CLI`（または `anaden-studio`）から `PipelineDriver` を起動。
2. **Sense**: `PipelineDriver` が Win32 アダプタ経由でスクリーンショットを取得し、`VisionEngine` で 720p 基準スケーリング（`Lanczos3`）およびテンプレート照合を実施。
3. **Think**: マッチ信頼度と `anaden-core` のゴール条件・タスク定義に基づき、次アクションと遷移先タスクを決定。
4. **Act**: Win32 アダプタ（`SendInput`）経由でタップ・クリックを発火。
5. **Verify**: 発火後にもう一度画面を取得し、テンプレートの消失を確認（誠実検証）して次サイクルへ。

### 実演オーサリングパス（Issue #190）

`anaden-studio` のライブビューで: クリック → `AuthoringInputInjector`（Win32 SendInput・
トグル制御・既定無効）でゲームへ入力 + `AuthoringSession`（純状態機械）へ tap 記録 →
次フレームでドラッグした認識領域から needle クロップ + `TaskDef`（click_self）確定 →
`to_scenario()` で `ScenarioEditorState` へ → 既存保存経路（`save_scenario_with_warnings`）
で pipeline ディレクトリとして保存 → `anaden run` でそのまま実行可能。

---

## Sense → Think → Act ループ

```
┌────────────────────────────────────────────────────────┐
│                PipelineDriver (単層)                    │
│                                                        │
│  ┌──────────┐   ┌────────────┐   ┌──────────────────┐  │
│  │  SENSE   │──▶│   THINK    │──▶│       ACT        │  │
│  │ キャプチャ │   │ 状態判定   │   │ タップ/スワイプ/   │  │
│  │ テンプレ  │   │ 戦略/遷移  │   │ キー/マウス送信   │  │
│  │ 照合      │   │ 行動決定   │   │ 待機             │  │
│  └──────────┘   └────────────┘   └──────────────────┘  │
│       ▲                                   │            │
│       └────── 誠実検証 / NoMatch リカバリ(再起動) ──────┘  │
└────────────────────────────────────────────────────────┘
```

## 依存関係の方向（絶対ルール）

```
anaden-cli ─────────┐
                    ▼
anaden-studio ──▶ anaden-engine
                    ├── anaden-core      （型定義・Goal のみ、I/O なし）
                    ├── anaden-device    （Win32 API）
                    ├── anaden-vision    （画像認識・スケーリング・品質検証）
                    └── anaden-strategies（パイプラインカタログ）
                          └── anaden-core
```

**内側のクレートは外側を知らない。** `anaden-core` は一切の I/O を持たない。

## 各 crate の責務

| crate | 何をするか | 何をしないか |
|---|---|---|
| `anaden-core` | `GameState`, `InputAction`, `Strategy`, `Goal` trait・型の定義 | ファイル I/O、ネットワーク、Windows API |
| `anaden-device` | Windows (PrintWindow / SendInput) 通信・キャプチャ・起動 ensure・`DeviceError` | ゲームロジック、画像認識 |
| `anaden-vision` | テンプレートマッチング（SSE / TM_CCOEFF_NORMD）、720p スケーリング、ROI 抽出、**テンプレ品質検証**（stddev / needle-roi fit） | 入力実行、デバイス通信 |
| `anaden-engine` | メインループ駆動、`PipelineDriver`（純粋 tick + Win32 発火）、NoMatch リカバリ（再起動・前景化）、誠実検証 | 直接デバイス操作・画像処理アルゴリズム実装 |
| `anaden-strategies` | パイプラインカタログ（strategy 定義・to_run_args） | デバイス通信・画像認識の直接呼び出し |
| `anaden-cli` | CLI 引数パース、サブコマンド（`run`, `ensure-open`, `launch`）、ツール提供（`extract` / `match` / `detect` / `run-pipeline`） | ビジネスロジック |
| `anaden-studio` | GUI（eframe / egui）、ROI 選択・ライブスコア、バッチ評価、**実演オーサリング**、パイプライン実行・ログ・履歴 | デバイス低レベルプロトコル実装 |
