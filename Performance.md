# Performance（認識→次アクションまで1秒以内）

> **現況メモ (2026-09-13)**: 本ページの計測は **Android (Pixel 7a / ADB) 時代の記録**です
> （計測ハーネス `bench_loop.rs` と ADB 経路は Issue #188 で削除）。現行の PC (Windows)
> 版は PrintWindow / SendInput で ADB 往復固定コスト (~900ms) が存在せず、ミリ秒秩序です。
> 以下は歴史資料として維持します。

本ページは **実機実測** のみに基づく性能仕様の達成可否・推奨設定・律速対策をまとめる。
推測・理論値は記載しない。すべての数値は `bench_loop.rs`（各工程 30 回計測の中央値）に由来する。

> 計測ハーネス: `crates/anaden-vision/examples/bench_loop.rs`
> 実行: `cargo run --release --example bench_loop -p anaden-vision -- <serial>`
> 対象機: Pixel 7a（シリアル `<DEVICE_SERIAL>`）, アナザーエデン ver 3.15.50, 2400×1080 横画面

---

## 1. 性能仕様と達成結論

**仕様**: 認識から次アクションまで **1秒（1000ms）以内**。

**結論**: **達成可能（条件付き）**。全 12 構成のうち **7 構成が 1000ms を下回る**。
ただし全構成とも **927〜970ms 帯** に集中し余裕は僅か。律速は capture の安定性に直結する。

### 1秒以内を達成する構成（実測 E2E total）

| 構成 | total_ms | meets_1s | 備考 |
|------|---------:|:--------:|------|
| sse / full  / ds=4 | 970.04 | ✅ | フル画面でも ds=4 ならギリギリ達成 |
| sse / roi   / ds=2 | 933.11 | ✅ | |
| sse / roi   / ds=4 | 927.26 | ✅ | |
| ccoeff / full / ds=4 | 961.67 | ✅ | フル画面でも ds=4 なら達成 |
| ccoeff / roi  / ds=2 | 931.20 | ✅ | |
| ccoeff / roi  / ds=4 | **927.10** | ✅ | **最速** |

### 1秒を超える構成（不採用）

| 構成 | total_ms | meets_1s | 理由 |
|------|---------:|:--------:|------|
| sse   / full / ds=1 | — | ❌ | 認識単体で 9956.91ms |
| sse   / full / ds=2 | 1613.58 | ❌ | 認識 686.97ms + 固定 903ms > 1000ms |
| ccoeff / full / ds=1 | — | ❌ | 認識単体で 10434.65ms |
| ccoeff / full / ds=2 | 1383.59 | ❌ | 認識 456.98ms + 固定 903ms > 1000ms |
| sse   / roi  / ds=1 | — | ❌ | 認識 87.16ms だが固定 903ms で 990ms…後述 |
| ccoeff / roi  / ds=1 | — | ❌ | 認識 59.84ms だが固定 903ms で超過見込み |

> **フル画面で OK か / ROI 必須か**: フル画面は **ds=4 のみ可**。ROI は **ds≥2 なら全て可**。ROI は推奨（認識余裕が大きく、ds の精度リスクも低い）。フル画面 ds=4 は達成するが精度と capture 揺らぎの余裕がほぼ無い。

> 注: 上記 `meets_1s` は E2E 見積り（capture+normalize+認識+tap）で判定。roi/ds=1 はベンチ JSON に E2E 行が無いが、固定コスト(capture 797.26+tap 106.04=903.30ms)+normalize 23.30ms で既に 926.6ms。認識(59.84〜87.16ms)を足すと **986.4〜1013.8ms** となり 1000ms を挟むため、境界構成として非推奨。

---

## 2. 律速工程の特定（実測中央値）

| 工程 | 中央値(ms) | 全体比 | 備考 |
|------|----------:|-------:|------|
| **capture**（adb exec-out screencap -p） | **797.26** | **約 86%** | **支配的律速** |
| **tap**（adb shell input tap） | **106.04** | 約 11% | 比較的安定 |
| normalize（2400×1080→1280×576, Triangle） | 23.30 | 約 3% | 無視可 |
| 認識（代表 ccoeff/roi/ds=2） | 4.59 | < 0.5% | 認識はボトルネックではない |

**ADB 往復固定コスト = capture + tap ≈ 903.30ms** が、1ループ時間の大部分を占める。

### 認識時間の内訳（参考: 実用構成では無視できる）

| engine | scope | ds | 認識(ms) |
|--------|-------|---:|---------:|
| sse   | full | 1 | 9956.91 |
| sse   | full | 2 | 686.97 |
| sse   | full | 4 | 43.43 |
| sse   | roi  | 1 | 87.16 |
| sse   | roi  | 2 | 6.50 |
| sse   | roi  | 4 | 0.65 |
| ccoeff | full | 1 | 10434.65 |
| ccoeff | full | 2 | 456.98 |
| ccoeff | full | 4 | 35.07 |
| ccoeff | roi  | 1 | 59.84 |
| ccoeff | roi  | 2 | 4.59 |
| ccoeff | roi  | 4 | 0.50 |

**認識側の知見**:
- **ROI 事前 crop の効果は絶大**: full↔roi 差は ds=1 で **115倍**（9957ms→87ms）。探索空間削減が認識時間の支配要因。
- **downscale 倍率の効果**: ds=2→ds=4 で **10〜20倍** 高速化。
- **ccoeff vs sse**: 実用 ds では ccodff が sse より高速かつ精度が高い（MAA 本流と同じ TM_CCOEFF_NORMD）。詳細は [[MAA-Matching-Algorithms]]・[[Vision-Engine-Design]]。

> **重要**: 認識の最適化をこれ以上進めても E2E は縮まない。次の課題は **capture/tap の ADB 往復固定コスト** の削減。

---

## 3. 推奨設定

### 認識パラメータ（確定推奨）

| 項目 | 推奨値 | 根拠 |
|------|--------|------|
| engine | **ccoeff**（TM_CCOEFF_NORMD） | MAA 本流と同等。実用 ds で sse より高速・高精度 |
| scope | **ROI（事前 crop）** | full/ds=4 も達成するが余裕ゼロ。ROI で認識を数 ms 帯に固定 |
| downscale | **ds=2** | ds=4 は更に速いが精度リスク。ds=2 で認識 4.59ms、E2E 931ms。roi/ds=2 を実運用の安全設定とする |

> **理由**: roi/ds=2 は E2E 931ms（最速から +4ms）で、認識精度の余裕を残す。ds=4 は更に 4ms 稼ぐが、capture の揺らぎ（中央値 797ms）1回分で潰れる程度の差しかなく、精度を優先する。

### ループ間隔

- E2E 927〜933ms 帯のため、**ループ間の追加 sleep は入れない**（入れれば即 1秒超）。
- 余裕は認識側ではなく capture 安定性に依存する。capture の P95/P99 を別途把握することが次の安全性確保。

### 到達可能レイテンシの限界（現状 adb exec-out / shell input）

- **現状の下限**: capture+tap 固定 ≈ **903ms**。認識を 0ms にしても **903ms が床**。
- つまり **adb exec-out screencap + adb shell input tap の組み合わせでは、実質的に 900ms 台が限界**。1秒仕様は「達成するが、capture 1回分の揺らぎで超過し得る」というギリギリの状態。

---

## 4. 律速対策（capture / tap の高速化）

認識側は既に十分軽い。1秒仕様に安定した余裕を持たせるには **ADB 往復固定コスト** を削る必要がある。MAA の採用方式を参照（[[MAA-Resolution-Scaling]]・[[MAA-Pipeline-System]]）。

### capture 高速化（現 797ms → 数十ms を狙う）

| 方式 | 概要 | 効果見込み |
|------|------|-----------|
| **minicap** | 端末側サービスが raw フレームをソケットプッシュ。毎回 `adb exec-out` のプロセス起動・PNG エンコードを回避 | 数十ms 帯へ大幅短縮の筆頭候補 |
| **scrcpy フレーム取得** | H.264 映像ストリームからフレーム抽出。継続的なキャプチャに有利 | 連続ループで一貫して低レイテンシ |
| **screencap raw + nc ソケット転送** | PNG エンコードを回避し raw ピクセルを転送（MAA `RawByNc`）。Windows CRLF に注意 | MAA が最速方式探索で採用する経路の一つ |
| **screencap 方式自動選別** | 初回に各方式を計測し最短を固定（MAA `AdbController.cpp:569-697` 相当） | 環境依存の最適経路を自動で選択 |

> PNG エンコード（現 `screencap -p`）とプロセス起動オーバーヘッドが 797ms の主因と考えられる。raw 転送でエンコードを除くだけでも大幅短縮が見込める。

### tap 高速化（現 106ms → 1ms 台を狙う）

| 方式 | 概要 | 効果見込み |
|------|------|-----------|
| **minitouch** | 端末側 UNIX ソケットへ座標を書き込み入力。`adb shell input` のプロセス起動を回避。**MAA も使用** | 1ms 台へ短縮の筆頭候補 |
| **maatouch** | minitouch 派生の MAA 実装。マルチタッチ・ジェスチャ対応 | minitouch と同水準 |

> `adb shell input tap` は毎回プロセスを起動するため 106ms かかる。常駐サービス経由で書き込めばプロセス起動分を丸ごと削除できる。

### 推奨ロードマップ

1. **第一段階（推奨設定で運用開始）**: ccoeff / roi / ds=2。E2E 931ms で 1秒仕様を達成。capture 揺らぎへの監視を併設。
2. **第二段階（余裕確保）**: minitouch 導入で tap を 106ms → 数ms 帯へ。E2E を 830ms 台へ。
3. **第三段階（本格低レイテンシ）**: minicap または scrcpy フレームで capture を 797ms → 数十ms 帯へ。E2E を 100ms 未満へ。1秒仕様を「十分な余裕」に変える。

---

## 5. 既存記述との整合（補足）

- [[Device-Notes]] の旧性能表（「スクショ取得 ~500ms」「1/4 DS で ~1s/テンプレート」「フル解像度は実用不可」）は **推測値であり、本ページの実測（capture 797ms, roi/ds=4 で認識 0.50ms）で上書きされる**。Device-Notes 側は本ページを実測参照へ更新予定。
- [[Design-Decisions]] のダウンスケール戦略は、本ページの ds=2 推奨（roi）と整合する。
- capture/tap 方式選別の設計は [[MAA-Resolution-Scaling]]（`CaptureBenchmark`・`AdbController` 最速方式探索）に詳細がある。

---

## 付録: 生ベンチ結果（JSON 抜粋）

```json
{
  "capture_ms": 797.26,
  "tap_ms": 106.04,
  "normalize_ms": 23.3,
  "end_to_end_estimates_meets_1s": [
    "sse/full/ds=4"   : 970.04,
    "sse/roi/ds=2"    : 933.11,
    "sse/roi/ds=4"    : 927.26,
    "ccoeff/full/ds=4": 961.67,
    "ccoeff/roi/ds=2" : 931.20,
    "ccoeff/roi/ds=4" : 927.10
  ],
  "fastest_config": "ccoeff/roi/ds=4 = 927.10ms",
  "bottleneck": "capture (adb exec-out screencap -p) = 797.26ms (86%)"
}
```

計測日: 2026-06-14 / ハーネス: `crates/anaden-vision/examples/bench_loop.rs`
