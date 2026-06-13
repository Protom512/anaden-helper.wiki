# Another Eden Automation Helper

ADB 経由で接続した Android 端末上の **アナザーエデン** を自動操作するツール。

## ページ一覧

| ページ | 内容 |
|--------|------|
| **[[Architecture]]** | 6 crate の Cargo workspace 構成、Sense→Think→Act ループ、依存関係 |
| **[[Quick-Start]]** | ビルド、テスト、デバイス接続、基本操作 |
| **[[Tool-Reference]]** | `anaden` と `anaden-tool` の全コマンド詳細 |
| **[[Template-Guide]]** | テンプレート収集手順、ベストプラクティス、収集済み一覧 |
| **[[Device-Notes]]** | Pixel 7a の実機情報、ADB の注意点、パフォーマンス測定 |
| **[[Design-Decisions]]** | なぜ Rust か、なぜ imageproc か、ダウンスケール戦略 |
| **[[Future-Ideas]]** | Tiny LLM、YouTube 動画からの学習、ハイブリッド推論 |

## 概要

- **言語**: Rust（edition 2024）
- **対象**: アナザーエデン ver 3.15.50 on Pixel 7a（2400×1080 横画面）
- **画像認識**: `imageproc` によるテンプレートマッチング（1/4 ダウンスケール）
- **テスト**: 32 テスト全通過

```
Sense → Think → Act
キャプチャ → テンプレート照合 → ゲーム状態判定 → 行動決定 → タップ/スワイプ
```
