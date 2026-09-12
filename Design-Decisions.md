# Design Decisions

## 1. なぜ Rust か

- 画像処理・テンプレートマッチングのパフォーマンス要件（1秒以内ループの達成）
- 型安全性と堅牢なエラーハンドリング（`Result`/`Option`）による `GameState` 管理
- シングルバイナリ配布と高速な起動・並行処理（`tokio`, `rayon`）

## 2. なぜ `imageproc`（純 Rust）か

- Windows / Linux 環境で OpenCV の C++ ネイティブライブラリ依存やビルドトラブルを回避
- アナザーエデンの固定解像度・アスペクト比 UI は正規化テンプレートマッチングで高精度に識別可能
- 純 Rust で `cargo build` 一発で通り、CI/CD やローカル開発が容易
- 将来的な拡張性: `VisionEngine` trait により必要に応じてエンジンを透過的に差し替え可能

## 3. スケーリングと Lanczos3 補間

- **720p 基準正規化**: 解像度差（歴史: Android 2400×1080 / 現行 PC 1258×708 — Android は Issue #188 で削除）を吸収するため、基準幅 1280 の正規化座標系を採用（MAA `ControlScaleProxy` 準拠）。
- **Needle 補間に Lanczos3 を採用**: テンプレート画像（needle）をターゲット画面解像度に合わせてスケール変換する際、Nearest や Bilinear では微細な文字（version ラベル等）のエッジが劣化し confidence が低下する。高品質な `Lanczos3` フィルタを採用することで高信頼度マッチングを実現。
- **ダウンスケール探索**: 探索領域（ROI）に対して 2 倍〜4 倍のダウンスケールを適用し、マッチング計算コストを削減（実測 ~4ms / ROI）。

## 4. 認識アルゴリズム（SSE + TM_CCOEFF_NORMD）

- `SseVisionEngine`: `imageproc` の `SumOfSquaredErrorsNormalized`（0.0: 完全一致）。信頼度 = `1.0 - SSE`。
- `CcoeffVisionEngine`: `TM_CCOEFF_NORMED`（-1.0〜1.0）。背景の明度変化や輝度シフトに対してロバスト。

## 5. Windows API ネイティブプローブ（windows-rs）

- Windows PC 版（AnotherEden.exe）に対し、外部ツールを介さず Rust ネイティブ（`windows-rs`）で `PrintWindow`（キャプチャ）および `SendInput`（入力送信）を完結。
- DPI アウェアネス設定を適用し、4K などの高 DPI 環境でも論理ピクセルずれを排除。

## 6. 宣言的パイプラインと誠実検証

- **TOML 宣言的タスク**: 操作手順を TOML ファイルで定義し、Rust コードの再コンパイルなしに新しい自動化フローを追加可能。
- **発火後検証（誠実検証）**: タップなどの入力発火後に再度画面をキャプチャし、該当テンプレートが消失・画面変化したかを確認。ボタン空振りや誤認識による「偽成功」を排除。

