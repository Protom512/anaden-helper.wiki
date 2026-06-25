# Another Eden Automation Helper

ADB 経由で接続した Android 端末上の **アナザーエデン** を自動操作するツール。

## ページ一覧

### 基本

| ページ | 内容 |
|--------|------|
| **[[Architecture]]** | 6 crate の Cargo workspace 構成、Sense→Think→Act ループ、依存関係 |
| **[[Quick-Start]]** | ビルド、テスト、デバイス接続、基本操作 |
| **[[Tool-Reference]]** | `anaden` と `anaden-tool` の全コマンド詳細 |
| **[[Template-Studio-Guide]]** | `anaden-studio` GUI の使い方。ROI 選択・ライブスコア・バッチ評価・ライブ ADB |
| **[[Template-Guide]]** | テンプレート収集手順、ベストプラクティス、収集済み一覧 |
| **[[PC-Probe-Acquisition]]** | **PC 版 E2E 用プローブ PNG 取得手順（operator guide・どの画面をどう取得するか）** |
| **[[Performance]]** | **実測ベンチに基づく**「認識→アクション1秒以内」の達成結論・推奨設定・律速対策 |
| **[[Device-Notes]]** | Pixel 7a の実機情報、ADB の注意点、パフォーマンス測定 |
| **[[Design-Decisions]]** | なぜ Rust か、なぜ imageproc か、ダウンスケール戦略 |
| **[[Future-Ideas]]** | Tiny LLM、YouTube 動画からの学習、ハイブリッド推論 |

### MAA 調査・再設計（2026-06-13 追加）

MaaAssistantArknights のコードを精読して抽出したノウハウと、anaden-vision の再設計図。

| ページ | 内容 |
|--------|------|
| **[[MAA-Matching-Algorithms]]** | TM_CCOEFF_NORMD・マスク・FFT/スパース/OpenCV 3経路・色 F1・特徴点・ハッシュ。anaden の SSE 方式との対比 |
| **[[MAA-Recognition-Advanced]]** | PaddleOCR/ONNX の OCR パイプライン、戦闘画面の複合認識、動的 ROI |
| **[[MAA-Resolution-Scaling]]** | ControlScaleProxy の座標スケーリング、screencap IO、720p 基準座標系 |
| **[[MAA-Pipeline-System]]** | 宣言的 JSON タスクのスキーマ、baseTask 継承、Action/next 連鎖の実行時挙動 |
| **[[OpenCV-Integration]]** | opencv crate（主軸）+ 純 Rust 自前 CCOEFF（フォールバック）のハイブリッド判断 |
| **[[Vision-Engine-Design]]** | VisionEngine trait と認識アルゴリズム Strategy 化の再設計図・移行パス |
| **[[Declarative-Tasks-Design]]** | TOML ベース宣言的タスク設計（Rust コード変更なしで操作フロー追加） |

## 概要

- **言語**: Rust（edition 2024）
- **対象**: アナザーエデン ver 3.15.50 on Pixel 7a（2400×1080 横画面）
- **画像認識**: 現状 `imageproc` の正規化 SSE（1/2 ダウンスケール）。→ **MAA 方式（TM_CCOEFF_NORMD + マスク + 720p 基準 ROI）への移行を計画中**（[[Vision-Engine-Design]] 参照）
- **テスト**: 43 テスト全通過

```
Sense → Think → Act
キャプチャ → テンプレート照合 → ゲーム状態判定 → 行動決定 → タップ/スワイプ
```
