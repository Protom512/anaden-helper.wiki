# Maa / MDA の GUI 構成と実行制御モデル — anaden-studio 設計調査

Issue #83 (実行時に GUI がほしい) の後続シャード設計入力として、
`references/MaaAssistantArknights` (以下 MAA) と `references/MDA` の GUI・実行制御モデル
（タスク構成の保存・再実行・履歴・中止）を調査し、anaden-studio への採用/非採用を決定する。

> **このページでわかること**
> - MAA WPF GUI のレイヤ構成 (ViewModel / ConfigFactory / AsstProxy / RunningState)
> - MDA の「interface.json 宣言 + 汎用クライアント + go-service エージェント」分離モデル
> - タスク構成の永続化・中止・再実行・履歴の実装パターン
> - anaden-studio (egui) が何を採用し何を採用しないか (UC-2 AC の根拠)

関連ページ: [[MAA-Pipeline-System]] / [[Architecture]] / [[Design-Decisions]] / [[Tool-Reference]] / [[Home]]

---

## TL;DR 採用/非採用一覧

| 機能 | MAA での実装 | MDA での実装 | anaden-studio | 根拠 |
|------|-------------|-------------|---------------|------|
| 実行制御状態機械 | `RunningState` シングルトン (idle/inited/stopping) | クライアント側 UI 状態 | **採用** (`RunnerStatus` enum) | 中止と異常終了を同一状態機械で扱える |
| 中止 (Stop) | `AsstStop` API + `Stopping` フラグで各コールバックが `SetStopped` | MaaFramework 側 stop | **採用** (子プロセス kill + `RunOutcome::Cancelled`) | anaden は子プロセス実行なので kill で完結 |
| タスク構成の保存 | `ConfigFactory` が `gui.new.json` へデバウンス自動保存 | interface.json + クライアント側プロファイル | **採用** (`StudioSettings` + settings.json) | 戦略選択の再入力を省く (UC-2) |
| 設定ファイル配置 | `%USERPROFILE%` 直下の config dir、`.bak` バックアップ | リソース同梱 | **採用** (app data dir + `ANADEN_STUDIO_*` 環境変数上書き) | CWD 相対はインストール済みバイナリで壊れる |
| 再実行 | タスクキューを残して LinkStart 再押下 | クライアント再実行ボタン | **採用** (履歴から戦略を復元し再 spawn) | UC-2 の中核要求 |
| 実行履歴 | 保存しない (直近ログのみ) | クライアント依存 | **採用・独自拡張** (JSONL + 件数上限) | MAA になくても失敗調査に必須 |
| 多プロファイル (設定切替) | `Root.Configurations` 辞書 + `Current` | なし | **非採用** | anaden は戦略単位で分かれるため設定1式で十分 |
| タスクの並べ替え UI | ドラッグ&ドロップのタスクキュー | グループ単位チェックボックス | **非採用** | pipeline 実行は戦略 1 件選択のモデル |
| タイマー定期実行 | `Timer` (時刻指定で LinkStart) | なし | **非採用** | スコープ外 (UC にない)。将来 [[Future-Ideas]] |
| 通知 (WinRT/通知サービス) | `Services/Notification` 多実装 | なし | **非採用** | CLI ログ表示で代替。将来課題 |
| 宣言的 GUI 定義 | なし (WPF XAML 手書き) | interface.json から UI 自動生成 | **非採用** (固定 UI) | UI バリエーションが戦略選択のみで小さい |

---

## 1. MAA WPF GUI の構成

ソース: `references/MaaAssistantArknights/src/MaaWpfGui/`

### 1.1 レイヤ構成

```
Views (XAML)                       … 表示のみ
  └─ ViewModels/UI/*.cs            … RootViewModel / TaskQueueViewModel /
                                      CopilotViewModel / SettingsViewModel / ToolboxViewModel
      ├─ Configuration/Factory/ConfigFactory.cs   … 設定の永続化 (静的ファクトリ)
      ├─ States/RunningState.cs                   … 実行状態のシングルトン
      └─ Main/AsstProxy.cs                        … MaaCore (C++) への P/Invoke プロキシ
```

- MVVM (Stylet) + 型付き設定クラス。ViewModel は DI コンテナで単一インスタンス化。
- `AsstProxy` が native の MaaCore を wrap し、コールバックイベント
  (`OnTaskChainCompleted` 等) を ViewModel へ流す。**GUI と実行エンジンの境界は
  この 1 プロキシに集約**されている。

### 1.2 実行制御: RunningState + Stop 系

`States/RunningState.cs` は `idle / inited / stopping` のスナップショット状態と
`StateChanged` イベントを持ち、`TaskQueueViewModel` は全コールバックハンドラで
`_runningState.Stopping` を確認して `SetStopped()` へ収束させる
(TaskQueueViewModel.cs:1650-1851 の繰り返しパターン)。

設計ポイント:
- **「中止」と「異常終了」を同じ stopped 収束パスで扱う** — どのイベントが来ても
  停止後の状態遷移は一意。anaden-studio の `RunnerStatus` enum
  (Idle/Running/Stopping/Finished/Failed) と `RunOutcome::Cancelled` の分離はこの考え方の簡約版。
- 二重中止防止: 実行開始前に `if (!idle) { await Stop(); }` (TaskQueueViewModel.cs:940-942)。

### 1.3 設定の永続化: ConfigFactory

`Configuration/Factory/ConfigFactory.cs`:

- 保存先は `ConfigDir/gui.new.json` + `gui.new.json.bak` (書き込み時にバックアップ)。
- プロパティ変更イベント → `CreateSaveTask` で**デバウンス付き非同期保存**
  (ConfigFactory.cs:355-364) — 変更のたびに同期書き込みしない。
- `Root.Configurations: ObservableDictionary<string, SpecificConfig>` + `Current` により
  **名前付きプロファイル切替** (設定の複製 `copyFrom` もあり、ConfigFactory.cs:482)。
- 各タスクの設定は `Configuration/Single/MaaTask/*.cs` に `BaseTask` 派生として型付き定義。

### 1.4 実行履歴

MAA 本体 GUI は**実行履歴を保存しない**。直近実行のログ表示とSerilogによる
ファイルログのみ。履歴系の文字列は通知実装内の重複排除キャッシュ程度
(`Constants/ConfigurationKeys.cs` の history キーは通知履歴)。

→ anaden は失敗調査のために JSONL 履歴 (`history.rs`: `RunRecord` =
開始時刻・戦略・終了状態・exit code・ログ末尾 20 行、最大 50 件) を**独自に採用**した。
MAA に実装例がないため、これは参照先からの転用ではなく追加設計である点に注意。

### 1.5 タスクキューと再実行

- `TaskItemViewModels: ObservableCollection` の順序が実行順。UI で並べ替え。
- 実行は `LinkStart()` → `ConfigFactory.CurrentConfig.TaskQueue` を順に
  `AsstProxy.SerializeTask` して core へ投入 (TaskQueueViewModel.cs:1770-1875)。
- 再実行はキューが設定として残っているため **LinkStart ボタンの再押下のみ**。
  「履歴から復元して再実行」は MAA にはない (直前の構成しか残らない)。

## 2. MDA の構成 (MaaFramework 流)

ソース: `references/MDA/`

MDA は GUI を自前で持たない。MaaFramework の PiCli 互換クライアントが
`assets/interface.json` を読んで UI を自動構成するモデル。

### 2.1 interface.json (interface_version 2)

```jsonc
{
  "interface_version": 2,
  "name": "MDA",
  "controller": [ { "name": "Win32-Window", "type": "Win32",
                    "win32": { "window_regex": "(NIKKE|...)", "screencap": "Background", ... } } ],
  "resource":  [ ... ],
  "agent":     { "child_exec": "agent/go-service" },
  "task":      [ ... ],
  "group":     [ { "name": "preprocess" }, { "name": "daily" }, ... ],  // 5 group
  "import":    [ "tasks/EnterHall.json", ... ]                            // 22 pipeline files
}
```

- タスク定義本体 (`assets/tasks/*.json`) は pipeline JSON (「MAA の宣言的タスクパイプライン」参照)。
- UI 側は group 単位のチェックボックスと task パラメータフォームを
  interface.json の `controller`/`task`/`group` スキーマから**自動生成**する。
  実行制御 (開始/中止/進捗) は全てクライアント (PiCli 系) 側の共通実装。

### 2.2 agent (go-service) と focus 通知

`agent/go-service` は子プロセスとして起きる Go サービス。UI への中間状況表示は
`pkg/maafocus.Print` が pipeline ノード通知 (`_GO_SERVICE_FOCUS_` ノードの focus payload)
として流し、クライアント側が描画する (docs: https://maafw.com PipelineProtocol #node-notifications)。

設計ポイント: **実行中の内部状態可視化を「ログ行」ではなく構造化 focus イベントで UI に届ける**。
大容量時は `PrintLargeContent` で素の stdout へフォールバックする運用兼用の切り分けも参考になる。

anaden-studio では「stdout/stderr reader スレッド → GUI ログ表示」(Issue #83 シャード 2) が
相当するが、focus 相当の構造化イベント (例: 現在実行中の pipeline ノード名) は将来拡張候補。

### 2.3 MDA モデルの評価

- 強み: GUI コードを一切書かずにタスク追加できる。スキーマ検証
  (`tools/validate_schema.py`) とビルドスクリプト群でリソース品質を機械担保。
- 弱み: UI がスキーマの表現力に制限される。anaden-studio は
  テンプレート編集 (canvas/batch/scoring) などスキーマ自動生成に合わない機能を持つため
  **宣言的 UI 自動生成は非採用**。

## 3. anaden-studio への写像 (現状実装との対応)

| 参照パターン | anaden-studio 実装 ( crates/anaden-studio/src/ ) |
|-------------|--------------------------------------------------|
| MAA: 実行エンジン境界を 1 プロキシへ | `runner.rs` `PipelineRunnerApp` (spawn/stop/status) + `childproc.rs` |
| MAA: RunningState 状態機械 | `runner.rs` `RunnerStatus` enum + `history_ui.rs` `ButtonState` |
| MAA: ConfigFactory 自動保存 | `settings.rs` `StudioSettings::save/load` (明示保存 + 環境変数でパス解決) |
| MAA: プロファイル辞書 | 非採用 — 設定 1 式 (`settings.json`) |
| MAA: なし / MDA: なし | `history.rs` `RunHistory` (JSONL, max 50, env `ANADEN_STUDIO_HISTORY`) |
| MAA: キュー再押下での再実行 | `history_ui.rs` `HistoryAction` (履歴選択 → 戦略復元 → 再 spawn) |
| MDA: focus イベント | 非採用 (将来: ログ行の構造化タグ) |

### パス解決ルール (estimate 承認条件より)

設定・履歴ファイルは **CWD 相対にしない**。app data ディレクトリ基準 + 明示上書き:

- `ANADEN_STUDIO_HISTORY` … 履歴 JSONL のパス上書き
- 設定も同様の環境変数による明示上書きを許可

インストール済みバイナリ (任意の CWD から起動) でも同一ファイルを指すことが
`history_path()` の単体テストで担保される。

## 4. 非スコープ (この調査で明示的に外すもの)

- スケジューラ/タイマー実行 (MAA `Timer` 相当)
- 通知サービス統合 (MAA `Services/Notification`)
- 多プロファイル切替 UI
- interface.json 的な宣言的 UI 生成
- 手動 E2E を除く GUI クラッシュ挙動の自動検証は headless 状態機械テストで代替
  (eframe ウィンドウ生成は CI で実行しない)

---

## まとめ

- **採用**: 実行状態機械と中止の収束パターン (MAA)、設定の app-data 永続化と
  再実行 UX (MAA)、構造化イベント可視化の考え方 (MDA, 将来)。
- **独自追加**: JSONL 実行履歴 (両参照先に存在しない)。
- **非採用**: プロファイル切替・タスク並べ替え・タイマー・通知・宣言的 UI 生成
  (いずれも anaden のユースケース UC-1〜3 の範囲外、または過剰)。

このページは Issue #83 の履歴/設定/再実行シャード実装の設計根拠 (UC-2 AC) である。
