# Device Notes

## デバイス情報

| 項目 | 値 |
|---|---|
| デバイス | Google Pixel 7a |
| シリアル | `<DEVICE_SERIAL>` |
| ゲーム中の解像度 | **2400×1080（横画面）** |
| ゲームのパッケージ名 | `net.wrightflyer.anothereden` |
| メイン Activity | `net.wrightflyer.toybox.AppActivity` |
| ゲームバージョン | `ver 3.15.50 (980)` |

## ADB の注意点

| 問題 | 対策 |
|---|---|
| `adb shell screencap -p` で PNG が壊れる（Windows の CR/LF 変換） | **`adb exec-out screencap -p`** を使う |
| デバイスが `offline` になる | `adb -s <serial> reconnect` で復旧 |
| ゲーム起動時の Activity 名が `MainActivity` ではない | `net.wrightflyer.toybox.AppActivity` |

## パフォーマンス

| 測定項目 | 値 |
|---|---|
| スクリーンショット取得 | ~500ms |
| テンプレートマッチング（1/4 DS） | ~1s / テンプレート（小テンプレート） |
| フル解像度マッチング | **実用不可**（2400×1080 は遅すぎる） |
