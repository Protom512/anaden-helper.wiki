# Device Notes

## 1. Android デバイス情報（Pixel 7a）

| 項目 | 値 |
|---|---|
| デバイス | Google Pixel 7a |
| シリアル | `<DEVICE_SERIAL>` |
| ゲーム中の解像度 | **2400×1080（横画面）** |
| ゲームのパッケージ名 | `net.wrightflyer.anothereden` |
| メイン Activity | `net.wrightflyer.toybox.AppActivity` |
| ゲームバージョン | `ver 3.15.50 (980)` |

### ADB / scrcpy の注意点

| 問題 | 対策 |
|---|---|
| `adb shell screencap -p` で PNG が壊れる（Windows の CR/LF 変換） | **`adb exec-out screencap -p`** を使う |
| デバイスが `offline` になる | `adb -s <serial> reconnect` で復旧 |
| ゲーム起動時の Activity 名が `MainActivity` ではない | `net.wrightflyer.toybox.AppActivity` |
| `adb shell input tap` をゲームが無視・ドロップする | `--input scrcpy`（`TYPE_INJECT_TOUCH_EVENT`）を使用（`capture-scrcpy` feature） |

---

## 2. Windows PC 版（AnotherEden.exe）

| 項目 | 値 |
|---|---|
| プラットフォーム | Windows 10 / 11（64bit OS） |
| プロセス名 | `AnotherEden.exe`（32bit cocos2d-x アプリケーション） |
| ランチャーパス | `C:\Program Files\Wright Flyer Studios\ANOTHER EDEN\Launcher\Launcher.exe` |
| 実測 RAW キャプチャ寸法 | **1258×708**（DPI 設定に依存しない内部クライアント領域） |
| キャプチャ方式 | `PrintWindow`（GDI / `windows-rs`） |
| 入力方式 | `SendInput`（マウス合成入力） |
| アンチチート挙動 | `wfsdrv` は `PrintWindow` / `SendInput` をブロックしない（実機実証済） |

---

## 3. パフォーマンス測定（Pixel 7a 実測）

| 測定項目 | 値 | 備考 |
|---|---|---|
| スクリーンショット取得（screencap） | ~797ms | ADB 経由の支配的ボトルネック |
| タップ送信（adb input） | ~106ms | |
| 720p 基準正規化（2400×1080 → 1280×576） | ~23ms | |
| テンプレートマッチング（ROI, ds=2〜4） | ~4〜5ms | 認識自体は高速で 1s 以内ループを達成可能 |

> 詳細な 30 回計測中央値ベンチマークと最適化構成については [[Performance]] を参照。

