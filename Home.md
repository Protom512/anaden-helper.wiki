# Another Eden Automation Helper

Windows PC 版（AnotherEden.exe）の **アナザーエデン** を自動操作・支援するツール群。
テンプレート画像認識による宣言的パイプライン実行と、ゲームを操作しながらシナリオを作れる
実演オーサリング GUI を提供します。

> **Android 端末サポートは Issue #188 (2026-09-10) で削除**しました。実機検証の結果
> 実用に耐えないと判断したためです（経緯は [Device-Notes](Device-Notes)）。

## ページ一覧

### 基本・運用

| ページ | 内容 |
|--------|------|
| **[[Architecture]]** | crate の Cargo workspace 構成、**ランタイムアーキテクチャ図（Archify インタラクティブ HTML 連携）**、Sense→Think→Act ループ、依存関係ルール |
| **[[Quick-Start]]** | ビルド、テスト、基本操作（CLI / Studio GUI） |
| **[[Tool-Reference]]** | `anaden`（run / ensure-open / launch）と `anaden-tool` の全サブコマンド詳細 |
| **[[Template-Studio-Guide]]** | `anaden-studio` GUI の使い方。ROI 選択・ライブスコア・バッチ評価・**実演オーサリングモード**・テンプレ品質ゲート・パイプラインランナー・実行履歴 |
| **[[Template-Guide]]** | テンプレート収集手順、ベストプラクティス、収集済み一覧 |
| **[[PC-Probe-Acquisition]]** | **PC 版 E2E 用プローブ PNG 取得手順（operator guide・1258×708 RAW 空間）** |
| **[[Performance]]** | **実測ベンチに基づく**認識性能・推奨設定・律速対策 |
| **[[Device-Notes]]** | Windows PC 版の実機情報・座標系・注意点（Android 時代の記録を含む歴史資料） |
| **[[Design-Decisions]]** | なぜ Rust か、なぜ imageproc か、Lanczos3 スケーリング、720p 基準座標系、Windows API 採用理由 |
| **[[Future-Ideas]]** | 残課題と構想（戦闘・フリー移動・Vision LLM など。※日替わりデイリーは Daily-Automation-Design として設計済み・実装予定） |
| **[[review-gate-validation]]** | **review-gate レビュー精度の定量検証 (Issue #76)** — 構造分析 (3軸)・実行基盤・集計ライブラリ・改善 issue #78-#80 |

### デイリー自動化設計 (2026-11, 設計書 v1)

アルテマ攻略wiki 深掘り調査に基づく**観測駆動 FSM** 設計 (マクロ再生ではない)。対象: ねこにっき / ねこの手特急券スキップ周回 / メビウスの迷宮 / 週次交換。実装トラッキング: [Issue #256](https://github.com/Protom512/anaden-helper/issues/256)。

| ページ | 内容 |
|--------|------|
| **[[Daily-Automation-Design]]** | 全体設計 — 公式日課週課・リソース経済 (カードキー/特急券/ツブラの玉)・設計原則・フレームワークギャップ |
| **[[Daily-Automation-ticket-digest]]** | 特急券スキップ周回 (優先度 1 — 戦闘ゼロ・日次価値最大) |
| **[[Daily-Automation-neko-nikki]]** | ねこにっき (優先度 2 — ヒント73種固定文のテンプレート照合・歩行ナビ) |
| **[[Daily-Automation-weekly-exchange]]** | ノポウ・ロイヤルカンパニー週次交換 (優先度 3) |
| **[[Daily-Automation-roguelike]]** | メビウスの迷宮 4層周回 (優先度 4, エピック — ランダムマップ探索制御が新規要求) |
| **[[Daily-Automation-ui-atlas]]** | UIアトラス — テンプレート (アンカー) 収集仕様 |
| **[[Daily-Automation-map-data]]** | **マップ図の事前取得と移動グラフデータ** — areas.toml スキーマ・73 エリア進捗表 |
| **[[Daily-Automation-ad-farm]]** | **アナダン通常周回 (主系)** — 自動戦闘レイヤー + 自動移動レイヤーの共通設計。特急券スキップに依存しない周回 |
| **[[Daily-Automation-feasibility]]** | **フィージビリティ評価 — プリミティブ実証 E0-E7** (2026-11: live照合 conf 0.9957・タップ効果・移動・オート戦闘無入力勝利を PASS。残: E5/E6/E7) |

データ (機械可読 TOML は wiki リポジトリ `daily-automation-data/` に配置): [ねこにっき ヒント73件](https://raw.githubusercontent.com/wiki/Protom512/anaden-helper/daily-automation-data/nekonikki_hints.toml) / [アナダン天冥対応](https://raw.githubusercontent.com/wiki/Protom512/anaden-helper/daily-automation-data/ad_tenmei.toml) / [移動ルート](https://raw.githubusercontent.com/wiki/Protom512/anaden-helper/daily-automation-data/nav_routes.toml) / [特急券計画雛形](https://raw.githubusercontent.com/wiki/Protom512/anaden-helper/daily-automation-data/ticket_digest_plan.toml)

### MAA 調査・設計アーキテクチャ（歴史資料）

MaaAssistantArknights (MAA) の設計を精読して抽出したノウハウと、anaden-vision / anaden-engine のアーキテクチャ設計。

| ページ | 内容 |
|--------|------|
| **[[MAA-Matching-Algorithms]]** | TM_CCOEFF_NORMD・マスク・FFT/スパース/OpenCV 3経路・色 F1・特徴点・ハッシュ。anaden の SSE 方式との対比 |
| **[[MAA-Recognition-Advanced]]** | PaddleOCR/ONNX の OCR パイプライン、戦闘画面の複合認識、動的 ROI |
| **[[MAA-Resolution-Scaling]]** | ControlScaleProxy の座標スケーリング、screencap IO、720p 基準座標系 |
| **[[MAA-Pipeline-System]]** | 宣言的 JSON/TOML タスクのスキーマ、baseTask 継承、Action/next 連鎖の実行時挙動 |
| **[[OpenCV-Integration]]** | opencv crate（主軸）+ 純 Rust 自前 CCOEFF（フォールバック）のハイブリッド判断 |
| **[[Vision-Engine-Design]]** | VisionEngine trait と認識アルゴリズム Strategy 化の設計図・移行パス |
| **[[Declarative-Tasks-Design]]** | TOML ベース宣言的タスク設計（Rust コード変更なしで操作フロー追加） |
| **[[Maa-MDA-GUI-Reference]]** | MAA / MDA 型 GUI（ホーム画面・タスク選択・ランナー）の設計参考 |

## プロジェクト概要

- **言語**: Rust（edition 2024）
- **対象環境**: **Windows PC 版のみ**（AnotherEden.exe・1258×708 RAW 空間, PrintWindow / SendInput）
- **画像認識**: `imageproc`（正規化 SSE + TM_CCOEFF_NORMD + Lanczos3 needle スケール補間 + 720p 基準幅 1280 正規化）
- **テンプレート品質ゲート**: 無構造テンプレ検出（輝度 stddev ≥ 20.0・Issue #184）+
  needle/roi 幅 fit 検証（Issue #187）+ テンプレートバンク一括監査テスト（Issue #187/#192）
- **GUI ツール**: `anaden-studio`（eframe / egui によるテンプレート作成・評価・実演オーサリング・パイプライン実行）
- **タスク実行**: 宣言的 TOML パイプライン（`PipelineDriver` + `Goal` 評価 + 誠実検証）

```
Sense → Think → Act
キャプチャ → テンプレート照合 → ゲーム状態判定 → 行動決定 → タップ/スワイプ/キー入力
```
