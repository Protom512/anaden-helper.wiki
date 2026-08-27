# PC プローブ取得手順 (Operator Guide)

PC 版（Windows / AnotherEden.exe）の E2E テスト（`pc_*_templates_match_real_capture_above_threshold`）は、実機 PrintWindow キャプチャ（**probe PNG**）を実測ベース照合に使う。これらは `pc-e2e` feature gate の背後にあり、プローブ未整備では `#[ignore]` で skip される（偽 green なし）。本ページは **operator が実機 PC 上でプローブを取得する手順**を示す。

> 対象読者: AnotherEden.exe が動く Windows PC を手元に持つ人（Issue #12 の HARD-blocker を解除する唯一のレバー）。

## 前提

- Windows 11 + AnotherEden.exe（`C:\Program Files\Wright Flyer Studios\ANOTHER EDEN\Launcher\Launcher.exe` 起動 → AnotherEden.exe 32bit cocos2d-x）。
- wfsdrv アンチチートは **PC 版では SendInput/PrintWindow を弾かない**（実証済）。
- リポジトリを release ビルドできること（`cargo build --release -p anaden-device`）。

## プローブ一覧

| probe PNG | 画面状態 | ステータス |
|-----------|---------|-----------|
| `templates/captures/title_pc_probe.png` | **タイトル画面**（"Tap to Start" 表示中・ロード前）。右下に version 帯、左上にロゴ角マーク | ✅ 取得済（PR #93 でコールドスタート基盤整備） |
| `templates/captures/field_pc_probe.png` | **フィールド HUD 画面**（ゲーム内フィールド・HUD 表示中） | ✅ 取得済（参考規範） |
| `templates/captures/menu_pc_probe.png` | **トップレベルメニュー**（7 アイコン bottom bar 表示中） | ✅ 取得済（参考規範） |
| `templates/captures/exit_pc_probe_with_datatransfer.png` | **タイトル終了・引継ぎダイアログ画面** | ✅ 取得済 |

## 取得手順（各 probe 共通）

1. **ゲームを対象画面へ静止**: 上表の画面状態まで手動で進め、**アニメーションが落ち着いた固定フレーム**で止める（点滅 "Tap to Start" 等のアニメ中帧を避けること）。
2. **PrintWindow キャプチャ**（1258×708 RAW 空間・そのまま保存）:

   ```bash
   cargo run --release -p anaden-device --example probe_windows_capture -- \
     --process AnotherEden.exe \
     --out templates/captures/title_pc_probe.png
   ```

   - `--process AnotherEden.exe` はデフォルト。`--out` を対象 probe 名に変える。
   - `--lum-threshold <f64>` は任意（暗黒画面判定閾値・既定値で通常不要）。
3. **寸法検証**: 取得 PNG が **1258×708**（PC RAW 空間）であることを確認。異なる場合は DPI 設定または対象ウィンドウの解像度を見直す（`docs/pc-capture-dimensions.md` 参照）。
4. **force-track**: `templates/captures/` は `.gitignore` 対象だが、probe は例外で追跡する（既存の field/menu プローブと同じ）:

   ```bash
   git add -f templates/captures/title_pc_probe.png
   ```
5. **実効ゲート実行**（pc-e2e feature で ignore を突破・実プローブ照合）:

   ```bash
   cargo nextest run -p anaden-vision --features pc-e2e --run-ignored all
   ```

   - プローブ配置前は `#[ignore]` で skip（通常実行時）。配置後 `--features pc-e2e --run-ignored all` で実行され、プローブ不在時は **fail-loud panic**、配置済みなら **conf >= threshold 実効検証**へ昇格。

## title_pc プローブ取得後の追加ステップ（Issue #13 受け入れ）

`title_pc` の ROI（`version_label` `[1046,668,112,28]` / `title_logo_corner` `[140,60,60,60]`）は現状 **20:9 キャプチャからの暫定マーカ**。プローブ取得後、実測 conf が 0.80 未満なら RAW 1258×708 空間で再導出する:

```bash
cargo run --release -p anaden-vision --example analyze_title_regions -- \
  templates/captures/title_pc_probe.png <y0,y1> [x_min x_max]
```

列分散 run の出力 `[x_start,x_end,w,center]` を `templates/scenes/title_pc/*.toml` の `roi` へ反映し、`threshold` を実測 conf に合わせる。詳細は `crates/anaden-vision/examples/analyze_title_regions.rs` と README「PC 版 title cold-start 再開手順」Step 4-5。

## 関連

- [[Template-Guide]] — テンプレート収集の一般手順（Android 版含む）
- [[Device-Notes]] — 実機情報・座標系
- Issue #12 — title_pc_probe.png 取得を追う P1 issue
- `docs/pc-capture-dimensions.md` — PC 版キャプチャ実測寸法（1258×708）と RAW 座標系不変量
