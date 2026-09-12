# Template Guide

> 2026-09-13 時点の実装に同期（Android 経路は Issue #188 で削除・`anaden-tool` の
> ADB 系サブコマンド `capture` / `launch` は廃止済み）。

## 収集手順

```
1. アナザーエデン (PC 版) を起動
   cargo run --bin anaden -- ensure-open

2. 画面をキャプチャ（実演オーサリングのライブビューで固定、または
   PC-Probe-Acquisition のプローブ取得手順）
   → キャプチャ PNG を templates/captures/ へ保存

3. 特徴的な領域を抽出（小さい領域が推奨・138x20 程度の ID 帯でも実用実績あり）
   cargo run --bin anaden-tool -- extract templates/captures/screen.png 30 15 120 35 templates/scenes/title/ver_label.png

4. マッチング精度を確認
   cargo run --bin anaden-tool -- match templates/captures/screen.png templates/scenes/title/ver_label.png 0.85 --scale 4

5. 別キャプチャで交差検証
   cargo run --bin anaden-tool -- match templates/captures/screen2.png templates/scenes/title/ver_label.png 0.85 --scale 4
```

GUI（anaden-studio）の作成モード・実演オーサリングモードを使う手順は
[[Template-Studio-Guide]] を参照（品質警告付きで保存でき、シナリオまで一気に作れます）。

## ベストプラクティス

- **小さく**: 50x50〜150x50 程度。大きすぎるとマッチングが重い
- **特徴的**: テキスト、アイコン、一意な UI 要素を選ぶ
- **変化に強い**: アニメーションしない要素を選ぶ（ボタンテキスト > キャラ絵）
- **単色にしない**: ほぼ単色（輝度 stddev < 20.0）のテンプレートは ccoeff で原理的に
  match しない（Issue #182 の実バグ）。保存時に GUI が警告する（Issue #184）
- **GameState 別ディレクトリ**: `templates/scenes/title/`, `templates/scenes/battle/` 等

## 収集済みテンプレート

| GameState | テンプレート | サイズ | 信頼度 |
|---|---|---|---|
| TitleScreen | `title/ver_label.png` | 120×35 | 99.3% |
| TitleScreen | `title/support_text.png` | 150×40 | 99.9% |
| TitleScreen | `title/wfs_mark.png` | 120×25 | 100% |

（一覧は歴史記録。現行の全テンプレートは `templates/scenes/`・`templates/pipelines/` と
監査テスト `crates/anaden-vision/tests/template_bank_audit.rs` のレポートを参照）
