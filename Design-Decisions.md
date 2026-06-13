# Design Decisions

## なぜ Rust か

- 画像処理のパフォーマンス要件（リアルタイム自動操作）
- 型安全性による GameState の堅牢な管理
- 将来的に WASM やネイティブ拡張への道がある

## なぜ `imageproc`（OpenCV ではない）か

- Windows 環境で OpenCV のネイティブライブラリ依存を回避
- アナザーエデンの固定解像度 UI はテンプレートマッチングで十分
- 純 Rust で `cargo build` 一発で通る
- 精度不足が出たら `anaden-vision` 内部だけ差し替え可能

## ダウンスケール戦略

- **問題**: 2400×1080 の全画素マッチングは O(W×H×w×h) で数十分かかる
- **解決**: 1/4（600×270）に縮小してからマッチング
- **精度**: 実測 99%+。ゲーム UI の変化は 4px 精度で十分に識別可能
- **座標**: マッチ位置 × 4 で元解像度に復元。タップ精度は ±4px

## 認識アルゴリズム

`imageproc::template_matching::MatchTemplateMethod::SumOfSquaredErrorsNormalized` を使用。

- SSE は 0.0（完全一致）〜 大きい値（不一致）
- 信頼度 = `1.0 - SSE`
- デフォルト閾値: 0.85（85%以上でマッチと判定）
