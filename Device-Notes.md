# Device Notes

> **Android 端末サポートは Issue #188 (2026-09-10) で削除**しました。実機検証の結果、
> ゲームのチート対策が `adb shell input tap` を無視し、scrcpy control / minitouch 等の
> 入力注入が必須となって全体として実用に耐えないと判断したためです。
> §1 は当時の実機記録として**歴史資料**として残します（現行コードに Android 経路は存在しません）。

## 1. Android デバイス情報（Pixel 7a）— 歴史資料（Issue #188 で削除済み）

| 項目 | 値 |
|---|---|
| デバイス | Google Pixel 7a |
| シリアル | `<DEVICE_SERIAL>` |
| ゲーム中の解像度 | **2400×1080（横画面）** |
| ゲームのパッケージ名 | `net.wrightflyer.anothereden` |
| メイン Activity | `net.wrightflyer.toybox.AppActivity` |
| ゲームバージョン | `ver 3.15.50 (980)` |

### ADB / scrcpy の注意点（当時の記録）

| 問題 | 対策 |
|---|---|
| `adb shell screencap -p` で PNG が壊れる（Windows の CR/LF 変換） | **`adb exec-out screencap -p`** を使う |
| デバイスが `offline` になる | `adb -s <serial> reconnect` で復旧 |
| ゲーム起動時の Activity 名が `MainActivity` ではない | `net.wrightflyer.toybox.AppActivity` |
| `adb shell input tap` をゲームが無視・ドロップする | チート対策によるもの。scrcpy control（`TYPE_INJECT_TOUCH_EVENT`）注入が必要だった |

---

## 2. Windows PC 版（AnotherEden.exe）— 現行サポート対象

| 項目 | 値 |
|---|---|
| プラットフォーム | Windows 10 / 11（64bit OS） |
| プロセス名 | `AnotherEden.exe`（32bit cocos2d-x アプリケーション） |
| ランチャーパス | `C:\Program Files\Wright Flyer Studios\ANOTHER EDEN\Launcher\Launcher.exe` |
| 実測 RAW キャプチャ寸法 | **1258×708**（DPI 設定に依存しない内部クライアント領域） |
| キャプチャ方式 | `PrintWindow`（GDI / `windows-rs`） |
| 入力方式 | `SendInput`（マウス合成入力） |
| アンチチート挙動 | `wfsdrv` は `PrintWindow` / `SendInput` をブロックしない（実機実証済み） |

実機 E2E 実績: login パイプライン発火（Issue #182/#183 — 発火 1 回・run-180-live-e2e）・
実演オーサリングの全チェーン実証（オーサリング→保存→load→実機キャプチャ→マッチ conf 0.998→SendInput・Issue #190・run-issue-190-e2e）。

---

## 3. パフォーマンス測定（歴史資料: Pixel 7a 実測）

| 測定項目 | 値 | 備考 |
|---|---|---|
| スクリーンショット取得（screencap） | ~797ms | ADB 経由の支配的ボトルネック |
| タップ送信（adb input） | ~106ms | |
| 720p 基準正規化（2400×1080 → 1280×576） | ~23ms | |
| テンプレートマッチング（ROI, ds=2〜4） | ~4〜5ms | 認識自体は高速で 1s 以内ループを達成可能 |

> 詳細な 30 回計測中央値ベンチマークと最適化構成については [[Performance]] を参照。
