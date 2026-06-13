# Template Guide

## 収集手順

```
1. アナザーエデンを起動
   cargo run --bin anaden-tool -- launch <DEVICE_SERIAL>

2. 画面をキャプチャ
   cargo run --bin anaden-tool -- capture <DEVICE_SERIAL> templates/captures/screen.png

3. 特徴的な領域を抽出（50x50程度の小さい領域が推奨）
   cargo run --bin anaden-tool -- extract templates/captures/screen.png 30 15 120 35 templates/scenes/title/ver_label.png

4. マッチング精度を確認
   cargo run --bin anaden-tool -- match templates/captures/screen.png templates/scenes/title/ver_label.png 0.85 --scale 4

5. 別キャプチャで交差検証
   cargo run --bin anaden-tool -- capture <DEVICE_SERIAL> templates/captures/screen2.png
   cargo run --bin anaden-tool -- match templates/captures/screen2.png templates/scenes/title/ver_label.png 0.85 --scale 4
```

## ベストプラクティス

- **小さく**: 50x50〜150x50 程度。大きすぎるとマッチングが重い
- **特徴的**: テキスト、アイコン、一意な UI 要素を選ぶ
- **変化に強い**: アニメーションしない要素を選ぶ（ボタンテキスト > キャラ絵）
- **GameState 別ディレクトリ**: `templates/scenes/title/`, `templates/scenes/battle/` 等

## 収集済みテンプレート

| GameState | テンプレート | サイズ | 信頼度 |
|---|---|---|---|
| TitleScreen | `title/ver_label.png` | 120×35 | 99.3% |
| TitleScreen | `title/support_text.png` | 150×40 | 99.9% |
| TitleScreen | `title/wfs_mark.png` | 120×25 | 100% |
