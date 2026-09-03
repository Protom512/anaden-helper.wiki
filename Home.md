# Another Eden Automation Helper

ADB 経由で接続した Android 端末（Pixel 7a）および Windows PC 版（AnotherEden.exe）の **アナザーエデン** を自動操作・支援するツール群。

## ページ一覧

### 基本・運用

| ページ | 内容 |
|--------|------|
| **[[Architecture]]** | 7 crate の Cargo workspace 構成、**ランタイムアーキテクチャ図（Archify インタラクティブ HTML 連携）**、Sense→Think→Act ループ、依存関係ルール |
| **[[Quick-Start]]** | ビルド、テスト、デバイス接続、基本操作（CLI / Studio GUI / PC版） |
| **[[Tool-Reference]]** | `anaden`（run / legacy / ensure-open / launch）と `anaden-tool` の全サブコマンド詳細 |
| **[[Template-Studio-Guide]]** | `anaden-studio` GUI の使い方。ROI 選択・ライブスコア・バッチ評価・ライブ ADB・パイプラインランナー・実行履歴 |
| **[[Template-Guide]]** | テンプレート収集手順、ベストプラクティス、収集済み一覧 |
| **[[PC-Probe-Acquisition]]** | **PC 版 E2E 用プローブ PNG 取得手順（operator guide・1258×708 RAW 空間）** |
| **[[Performance]]** | **実測ベンチに基づく**「認識→アクション1秒以内」の達成結論・推奨設定・律速対策 |
| **[[Device-Notes]]** | Pixel 7a (ADB / scrcpy) & Windows PC 版の実機情報・座標系・注意点 |
| **[[Design-Decisions]]** | なぜ Rust か、なぜ imageproc か、Lanczos3 スケーリング、720p 基準座標系、Windows API 採用理由 |
| **[[Future-Ideas]]** | Tiny LLM、YouTube 動画からの学習、ハイブリッド推論 |
| **[[review-gate-validation]]** | **review-gate レビュー精度の定量検証 (Issue #76)** — 構造分析 (3軸)・実行基盤・集計ライブラリ・改善 issue #78-#80 |

### MAA 調査・設計アーキテクチャ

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

## プロジェクト概要

- **言語**: Rust（edition 2024）
- **対象環境**:
  - **Android**: Pixel 7a（2400×1080 横画面, ADB / scrcpy）
  - **Windows PC**: AnotherEden.exe（1258×708 RAW 空間, PrintWindow / SendInput）
- **画像認識**: `imageproc`（正規化 SSE + TM_CCOEFF_NORMD + Lanczos3 needle スケール補間 + 720p 基準幅 1280 正規化）
- **GUI ツール**: `anaden-studio`（eframe / egui によるテンプレート作成・評価・パイプライン実行）
- **タスク実行**: 宣言的 TOML パイプライン（`PipelineDriver` + `Goal` 評価 + 誠実検証）

```
Sense → Think → Act
キャプチャ → テンプレート照合 → ゲーム状態判定 → 行動決定 → タップ/スワイプ/キー入力
```
