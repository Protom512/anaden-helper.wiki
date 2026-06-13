# MAAの解像度スケーリングとキャプチャIO

実機の解像度が 1080x2400、1280x720、1920x1080 などバラバラでも、テンプレート画像と ROI は**常に 1280x720(720p, 16:9)** の座標系で記述する——これが MAA の解像度スケーリング層の核心思想です。MAA は `ControlScaleProxy` が接続時に実機解像度から単一の倍率 `m_control_scale` を算出し、入力座標(クリック/スワイプ)は「基準座標 × 倍率 → 実機座標」へ、画面キャプチャは「実機生画像 → 基準サイズへ縮小」へと**逆向き**のスケール変換を行います。ROI のスケーリングは Controller 層では一切行われず、Vision/Task 側は常に「基準解像度へ縮小済みの画像」上で直接 ROI を指定します。

このページでは、MAA のスケーリング層(`controller-scale` 領域)とキャプチャIOの技法を file:line 引用付きで解説し、anaden の 720p 基準座標系設計(`resolution_design`)への落とし込み方を示します。

**このページでわかること**
- なぜ 720p 基準の単一スケール倍率で縦横どちらの解像度も扱えるのか(比ベースの軸選択)
- 入力座標の逆スケーリングと「相対オフセット維持」モードの必要性
- screencap の縮小タイミングと、なぜダウンサンプリングに `INTER_AREA` が必要か
- ROI を Controller 層でスケーリング**しない**設計の根拠
- anaden の Rust 実装で `INTER_AREA` を何で代替するか

関連: [[Architecture]] / [[Design-Decisions]] / [[Template-Guide]] / [[Tool-Reference]] / [[Future-Ideas]] / [[Device-Notes]]

---

## TL;DR

| 処理 | スケール方向 | タイミング | フィルタ |
|------|-------------|-----------|---------|
| 入力座標(click/swipe/inject) | 基準 → 実機 | 呼び出し毎 | 倍率掛け(`int(p*scale)`) |
| 画面キャプチャ(screencap) | 実機 → 基準 | 取得要求時(demand) | `cv::INTER_AREA` |
| ROI | — (スケーリングしない) | — | Vision は縮小済み画像上で直接指定 |

スケール倍率は `double` 1つで十分。縦横の比で「どちらの軸に合わせるか」を判定する(`ControlScaleProxy.cpp:44-58`)。この**比ベースの軸選択**こそが、あらゆる解像度を1本の式で扱える理由です。

---

## なぜ 720p 基準座標系なのか

MAA は全座標系の基準解像度を `AsstTypes.h:28-29` で定数化しています。

```cpp
static constexpr int WindowWidthDefault = 1280;
static constexpr int WindowHeightDefault = 720;
```

テンプレート画像・ROI・`rect_move` オフセット・`colorScales` 領域はすべてこの 720p 座標系で記述されます。これにより:

- **知的資産互換性**: MAA の `resource` 画像や `tasks.json` の `roi` 値を直接参照・比較できる
- **解像度非依存**: Pixel 7a(1080x2400)でも別デバイスでも同じリソースを使い回せる
- **テスト容易性**: テンプレートのサイズ・ROI が機種で変わらない

anaden も MAA と**完全に同一の基準**を採用します。現状の「フル解像度(1080x2400 等)の `DynamicImage` を毎フレーム `detect_scene` に渡す」(`orchestrator.rs:152`)設計は廃止し、認識パイプライン入口で必ず 720p へ正規化します。

---

## 基準解像度ベースの単一スケール倍率計算

### 核心ロジック: 比で軸を選ぶ

`ControlScaleProxy` のコンストラクタ(`ControlScaleProxy.cpp:44-58`)が、実機解像度から基準解像度への変換倍率を計算します。

```mermaid
flowchart TD
    A[実機解像度 width x height] --> B[cur_ratio = width/height]
    B --> C{cur_ratio >= DefaultRatio ?}
    C -- 横長/16:9以上 --> D[高さ基準\nscale = height/720\nscale_width = cur_ratio*720]
    C -- 偏正方形 --> E[幅基準\nscale = width/1280]
    D --> F[m_control_scale 確定]
    E --> F
```

- `cur_ratio >= DefaultRatio(1280/720 ≒ 1.78)`、つまり**横長画面**なら **高さ基準**: `m_control_scale = height/720`、`scale_width = cur_ratio * 720`(`:50-52`)
- そうでなければ(偏正方形) **幅基準**: `m_control_scale = width/1280`(`:54-57`)

### なぜ縦横の判定が必要か

横長画面で「高さを 720 に揃える」と、幅は 1280 を超えます(レターボックス扱い)。逆に偏正方形画面で「幅を 1280 に揃える」と、高さが 720 を超えます。画像が常に画面内に収まる基準サイズへ縮小されるためには、**縦横どちらの軸で揃えるかを比で判定**しなければなりません。

> **設計の鍵**: 倍率は `double` 1つで十分。縦横比の異倍率(縦用・横用を別々に持つ)は不要なため、設計が単純化します。

### anaden への移植

anaden では Controller 相当の構造体に `scale: f64`(基準→実機)と `scale_size: (u32, u32)`(基準側サイズ)を持たせ、接続時に比ベースで算出するロジックを `control_scale_proxy` 相当のモジュールに切り出します。

```rust
// anaden-vision/src/screen_scaler.rs (設計例)
const BASE_WIDTH: u32 = 1280;
const BASE_HEIGHT: u32 = 720;
const DEFAULT_RATIO: f64 = (BASE_WIDTH as f64) / (BASE_HEIGHT as f64); // 1.778...

/// 接続時に一度だけ計算し、以降は不変(MAA ControlScaleProxy.cpp:281-296 相当)
pub struct ScreenScale {
    /// 基準(720p) → 実機 方向の倍率
    pub control_scale: f64,
    /// 縮小後の基準側サイズ
    pub scale_size: (u32, u32),
}

impl ScreenScale {
    pub fn from_device_size(width: u32, height: u32) -> Self {
        let cur_ratio = width as f64 / height as f64;
        let (control_scale, scale_width) = if cur_ratio >= DEFAULT_RATIO {
            // 横長: 高さ基準
            let s = height as f64 / BASE_HEIGHT as f64;
            (s, (cur_ratio * BASE_HEIGHT as f64) as u32)
        } else {
            // 偏正方形: 幅基準
            ((width as f64 / BASE_WIDTH as f64), BASE_WIDTH)
        };
        Self {
            control_scale,
            scale_size: (scale_width, BASE_HEIGHT),
        }
    }
}
```

> **Pixel 7a の例**: 1080x2400(比約 2.22)は基準比(1.78)より横長なので高さ基準。`control_scale = 2400/720 = 3.333`。縮小後サイズは (1080/3.333, 2400/3.333) = (324, 720)。

---

## 入力座標の逆スケーリング(基準 → 実機)

### click: 単純な倍率掛け

`click(Point)` は基準座標に `m_control_scale` を掛けて実機座標へ変換してから下位コントローラへ委譲します(`ControlScaleProxy.cpp:65-73`)。

```cpp
// ControlScaleProxy.cpp:65-73 の趣旨
void click(const Point& p) {
    int x = static_cast<int>(p.x * m_control_scale);
    int y = static_cast<int>(p.y * m_control_scale);
    m_controller->click(Point(x, y));
}
```

`Rect` 版の click は `rand_point_in_rect` 経由で矩形内のランダム点を生成してから Point 版へ流れます(`:74-78`)。

### swipe: 絶対座標モードと相対オフセット維持モード

swipe は**2つのモード**を切り替えます(`ControlScaleProxy.cpp:80-109`)。

- **通常時**: 両端点を座標スケールする(`:101-104`)—— 絶対終点モード
- **`high_resolution_swipe_fix` 有効時**: 相対オフセット(`dx = p2.x - p1.x`)はスケール**せず**、スケール済み起点にそのまま加算して終点を作る(`:93-100`)—— 相対移動量維持モード

```mermaid
flowchart LR
    subgraph 通常モード
        P1[起点 p1] -->|x1*scale, y1*scale| P1r[実機起点]
        P2[終点 p2] -->|x2*scale, y2*scale| P2r[実機終点]
    end
    subgraph high_resolution_swipe_fix
        P1b[起点 p1] -->|scale 済| P1br[実機起点]
        DX[dx=p2.x-p1.x 未scale] -->|そのまま加算| P2br[実機起点 + dx]
    end
```

**なぜ相対オフセットを維持するのか**: 高解像度実機で終点までスケールすると、意図したピクセル距離(例:決まったドット数のスワイプ)が倍に拡大されてしまいます。カルーセル送り量など「ドット距離が挙動に直結する操作」では、絶対終点ではなく**相対移動量を維持**する必要があります。

> **注意**: `dx`/`dy` 自体には scale が掛からない点に注意(`ControlScaleProxy.cpp:93-100`)。このモードの終点は絶対座標ではなく「スケール済み起点 + 未スケールの相対オフセット」で作られます。

### inject_input_event: フェーズ別の選択的スケーリング

`inject_input_event` はタッチフェーズで座標変換の有無を切り替えます(`ControlScaleProxy.cpp:152-165`)。

- `TOUCH_DOWN` / `TOUCH_MOVE`: point に scale を掛ける
- `UP 系`(TOUCH_UP 等): 座標変換**しない**

### anaden への移植

入力抽象化でも「絶対座標変換」と「相対移動量維持」の 2 モードを切り替え可能にすべきです。Rust では `enum` で `TouchPhase` を表現し、Down/Move のみ座標変換をかけます。

```rust
// anaden-engine/src/input.rs (設計例)
#[derive(Clone, Copy)]
pub enum TouchPhase { Down, Move, Up }

pub trait InputSink {
    /// 基準座標(720p)を受け取り、実機座標へ変換して委譲
    fn click(&self, p: LogicalPoint, scale: &ScreenScale);
    fn swipe(&self, p1: LogicalPoint, p2: LogicalPoint,
             scale: &ScreenScale, keep_relative: bool);
    fn inject(&self, phase: TouchPhase, p: LogicalPoint, scale: &ScreenScale);
}

impl InputSink for PlatformInput {
    fn click(&self, p: LogicalPoint, scale: &ScreenScale) {
        let dev = p.to_device(scale); // int(p.x*scale), int(p.y*scale)
        self.raw_click(dev);
    }
    fn swipe(&self, p1: LogicalPoint, p2: LogicalPoint,
             scale: &ScreenScale, keep_relative: bool) {
        let d1 = p1.to_device(scale);
        let d2 = if keep_relative {
            // 相対オフセットは未スケールのまま加算(MAA high_resolution_swipe_fix)
            LogicalPoint::new(d1.x + (p2.x - p1.x), d1.y + (p2.y - p1.y))
        } else {
            p2.to_device(scale)
        };
        self.raw_swipe(d1, d2);
    }
    fn inject(&self, phase: TouchPhase, p: LogicalPoint, scale: &ScreenScale) {
        match phase {
            TouchPhase::Down | TouchPhase::Move => self.raw_inject(phase, p.to_device(scale)),
            TouchPhase::Up => self.raw_inject(phase, p.to_device(scale)), // UP は座標不問
        }
    }
}
```

下位のプラットフォーム実装は**実機座標のみ**を扱い、基準座標→実機座標の変換は proxy 層で一元化します(単一責任)。

---

## screencap 取得方式の自動選別(最速方式探索)

### 初回ベンチマーク + 方式固定

ADB 経由のスクショは方式によって速度が環境依存で数倍違いうる(nc ソケット転送、gzip 圧縮、JPEG エンコードなど)。`AdbController::screencap` は `method` が `UnknownYet` のとき、各方式を時刻計測しながら順に試行します(`AdbController.cpp:569-676`)。

- 各方式(RawByNc / RawWithGzip / Encode / 各種 Extras)を計測
- 最短 `min_cost` の方式を `m_adb.screencap_method` に固定
- 対応する `DecodeFunc`(`decode_raw` / `decode_raw_with_gzip` / `decode_encode`)を切り替えて呼び出し(`:517-566`)
- 確定後は 2 回目以降は `switch` で固定方式のみ実行(`:701-744`)

**なぜ自動選別するのか**: 自動化ループでは毎フレーム取得するため、初回のコストで実質全体の性能が決まります。

### anaden への移植

anaden で複数のキャプチャ経路(Win32 GDI/DXGI、adb、エミュ別固有)をサポートするなら、同様の「初回ベンチマーク + 方式固定」パターンが有効です。方式切替は enum とトレイトオブジェクトで抽象化します。

```rust
// anaden-vision/src/capture.rs (設計例)
pub enum CaptureMethod { RawByNc, RawWithGzip, Encode /*, ...*/ }

pub trait CaptureSource {
    fn capture(&self, dst: &mut image::RgbaImage) -> Result<()>;
}

/// 初回ベンチマークで最速方式を確定し保持
pub struct CaptureBenchmark {
    method: Option<CaptureMethod>,
    sources: Vec<(CaptureMethod, Box<dyn CaptureSource>)>,
}

impl CaptureBenchmark {
    pub fn best(&mut self) -> &dyn CaptureSource {
        if self.method.is_none() {
            // 各方式を計測し min_cost のものを固定(MAA AdbController.cpp:569-697 相当)
            self.method = Some(self.measure_fastest());
        }
        // 以降は固定方式のみ
        // ...
    }
}
```

---

## Raw RGBA ピクセル列のヘッダ推定と RGBA → BGR 変換

`screencap -p` の生データは、先頭 8 バイトがリトルエンディアンの幅・高さです。`decode_raw`(`AdbController.cpp:522-529`)はこれを復元します。

### ヘッダ長の逆算

```cpp
// AdbController.cpp:534-541 の趣旨
size_t std_size = 4 * width * height;          // ピクセル部サイズは確定
size_t header_size = data.size() - std_size;   // 総サイズ - 既知ペイロード で逆算
cv::Mat raw(data, CV_8UC4);                    // header_size を先頭オフセットとして
```

> **堅牢さの秘訣**: `screencap` の raw モードはヘッダ長が環境(12 or 16 バイト)で揺らぎますが、ピクセル部サイズは `W*H*4` で確定しているため、**総サイズからヘッダ長を逆算**すれば環境差を吸収できます。ヘッダ長を固定しないこの手法は、anaden で生ピクセル列を扱う場合にもそのまま有効です。

### 妥当性検査と色変換

復元した画像は妥当性検査を経て OpenCV 標準の BGR へ変換されます。

1. 先頭 4 バイト ×2 から `uint32_t` の `width`/`height` を復元(`:522-529`)
2. `m_width`/`m_height` と不一致なら拒否(`:530-533`)
3. 末尾ピクセルの `alpha == 255` を検査して妥当性確認(`:545-548`)
4. `cv::cvtColor(RGBA2BGR)` で 3 チャネル化して返す(`:549-550`)

> **色順の取り違えは致命的**: RGBA と BGRA の取り違えは認識精度を壊します。末尾ピクセルの `alpha` 検査のような健全性チェックを併用すべきです。テンプレート matcher に渡す前には必ず BGR へ変換が必要です。

### CRLF/LF 行尾変換の遅延確定

Windows 由来の ADB バイナリは stdout を CRLF(`\r\n`)に変換してしまい、raw ピクセル列が壊れることがあります。`screencap(cmd, decode_func)` はデコード失敗時に**初めて** LF 変換を試みる遅延アプローチを採ります(`AdbController.cpp:803-843`)。

- CRLF 設定時は事前に `convert_lf` を呼ぶ(`:803-809`)
- デコード失敗時、まだ変換していなければ `convert_lf` を試み(`:825-829`)
- 成功すれば再デコード(`:830`)、成功で `end_of_line` を CRLF に確定(`:841`)
- 一度変換済みデータは再変換しない(`tried_conversion` フラグ `:820-823`)

**なぜ遅延か**: どの行末形式かは実行時まで分からないため、正常環境のオーバーヘッドを避けるためです。「成功すればその形式を記憶、失敗時のみ変換して再試行」の二段構えは、初回コストを抑えつつ堅牢に復旧できる良い手本です。anaden が外部プロセスの stdout からバイナリを取る場合、行末変換の罠は必ず踏みます。

---

## 画像縮小は取得時に(demand)INTER_AREA で行う

### 生キャッシュ + 需要時縮小の分離

`screencap` は生画像を**生解像度のまま**キャッシュし、画像取得要求時に限って基準サイズへ縮小して返します。この分離が重要です。

```mermaid
flowchart LR
    A[screencap] -->|unique_lock| B[m_cache_image\n生解像度のまま保持\nController.cpp:477-482]
    B -->|get_image 要求| C{raw=true ?}
    C -- YES --> D[生画像の clone を返す\nController.cpp:463-467]
    C -- NO --> E[get_resized_image_cache\nController.cpp:469]
    E --> F[cv::resize m_cache_image\nm_scale_size, INTER_AREA\nController.cpp:139-151]
```

- `screencap`: `m_controller->screencap(m_cache_image, ...)` で生画像を生解像度のまま保持(`Controller.cpp:477-482`)
- `get_image` 通常時: `get_resized_image_cache` を呼び(`Controller.cpp:469`)、同関数は `cv::resize(m_cache_image, resized_mat, m_scale_size, INTER_AREA)` で基準サイズへ縮小(`Controller.cpp:139-151`)
- `raw=true` のみ: 生画像の `clone` を返す(`:463-467`)
- `m_image_mutex`(`shared_mutex`)で読み書きを保護(`:143, :464, :480`)

### なぜ INTER_AREA なのか

テンプレートマッチや OCR は 720p 基準でチューニングされているため、認識前には**必ず**基準サイズへ正規化が必要です。`INTER_AREA` はダウンサンプリングに最適(エイリアス抑制)で、最近傍や `LINEAR` でなくこれを選ぶことが認識精度に直結する重要な選択です。

> **落とし穴**: `get_image` は screencap 失敗時に `m_cache_image` を「`m_scale_size` の空 Mat」で上書きしてしまいます(`Controller.cpp:457-458`)。直前の有効キャッシュが消えるため、失敗後の `get_image_cache` は空画像を返す点に注意が必要です。

### anaden への移植: Rust で INTER_AREA を何にするか

Rust の `image` クレートには `INTER_AREA` の直訳がありません。ダウンサンプリングには `image::imageops::FilterType::Lanczos3`(エイリアス抑制が最も強い)または `Triangle` を選定します。設計文書では `Lanczos3` を `INTER_AREA` の近似として推奨しています。

```rust
// anaden-vision/src/screen_scaler.rs (設計例)
use image::imageops::FilterType;
use image::DynamicImage;

/// 生キャプチャを実機解像度から 720p 基準へ縮小(MAA Controller.cpp:139-151 相当)
/// Rust に INTER_AREA 直訳がないため Lanczos3 をエイリアス抑制近似として使用
pub fn downscale_to_base(img: &DynamicImage, scale_size: (u32, u32)) -> DynamicImage {
    img.resize_exact(scale_size.0, scale_size.1, FilterType::Lanczos3)
}

/// 生画像は Arc<RwLock<DynamicImage>> で保持し、取得メソッドで需要時縮小
pub struct CaptureCache {
    raw: parking_lot::RwLock<DynamicImage>,  // 生解像度のまま(MAA m_cache_image 相当)
}

impl CaptureCache {
    /// raw=false なら縮小画像、raw=true なら生 clone(MAA get_image 相当)
    pub fn get_image(&self, raw: bool, scale_size: (u32, u32)) -> DynamicImage {
        let guard = self.raw.read();
        if raw {
            guard.clone()
        } else {
            downscale_to_base(&guard, scale_size)
        }
    }
}
```

ビジョン層も「生キャプチャは実解像度、認識パイプライン入口で基準解像度へ縮小」の分離を採用すべきです。`orchestrator` ループでは、`ScreenScaler` がキャプチャを 720p へ縮小してから `VisionContext` を構築します。

---

## ROI スケーリングは行わない(設計の核心)

ここが MAA 設計で**最も重要な決定**の一つです。

> ROI のスケーリングは Controller 層では**一切行われない**。画像は取得時に基準解像度へ縮小済みなので、Vision/Task 側は縮小後画像の `cols`/`rows` 上で ROI を直接扱う。実機解像度の ROI を Controller に渡してはならない。

### なぜこれでうまくいくのか

画像が既に 720p に縮小されているため、Vision 側が扱う座標系は常に統一されています。ROI は 720p 座標系の `ScreenRegion(x, y, w, h)` で宣言し、`ctx.full_rgb` の `cols`/`rows` に直接使えます。

```rust
// anaden-vision の VisionContext は既に 720p 縮小済み画像を保持
pub struct VisionContext<'a> {
    pub full_rgb: &'a DynamicImage,  // 720p へ縮小済み(Lanczos3)
    pub gray: GrayImage,              // 1 回だけ to_luma8
    // ...
}

// ROI は 720p 基準座標系のままで直接 crop 可能
fn crop_roi(ctx: &VisionContext, roi: ScreenRegion) -> DynamicImage {
    ctx.full_rgb.crop_imm(roi.x, roi.y, roi.w, roi.h)
}
```

Pixel 7a(1080x2400)の場合、`ScreenScaler` が 720p へ縮小(`scale ≒ 0.667`、高さ基準)した時点で**全座標系が統一**され、`spec.roi` も `derived_rois` も 720p 上の相対座標として記述できます。`rect_move` のオフセット`(dx, dy, w, h)`も 720p 座標系の整数ピクセルです。

### 認識結果から入力への変換

認識で得られた `VisionHit.region` は**基準座標のまま**で `GameState` に紐付き、Act 層(クリック等)がそれを実機座標へ逆スケールします。**入力だけが実機座標に変換される**——これがスケール方向の整理です。

```mermaid
flowchart TD
    CAP[実機キャプチャ 1080x2400] -->|Lanczos3 縮小| BASE[720p 基準画像]
    BASE --> VISION[Vision/ROI\n基準座標のまま扱う]
    VISION -->|認識ヒット region| HIT[VisionHit.region 基準座標]
    HIT --> ACT[Act 層]
    ACT -->|region × control_scale| INPUT[実機座標\nクリック/スワイプ]
```

> **注意: スケール方向の混同**: `ControlScaleProxy` の `m_control_scale` は「基準(720p 系) → 実機」方向の倍率です。click は基準座標を掛けて実機へ、画像は逆方向(実機 → 基準)に縮小します。2 つの処理でスケール方向が**逆**なので混同しやすい点に注意。

### レターボックス時の幅超過に注意

`m_scale_size` は 16:9 でないと高さ基準でも幅基準でも余白が生じ、width が 1280 を超えたり height が 720 を超えることがあります。例えば横長画面では `scale_width > 1280` になります。これを前提に Vision 側の一部(MAA では `SupportListAnalyzer.cpp:330` など)は `image.cols - WindowWidthDefault` でオフセット補正しています。anaden では、`scale_size.0` が常に 1280 でない可能性を前提に、テンプレートも 720p 比で作ることで吸収します。

---

## 矩形内ランダム点の正規分布サンプリング(補助技法)

`Rect` を指定された click/swipe では、矩形内の中心付近にガウス分布で偏らせたランダム点を生成し、BOT 検知回避とクリック安定性を両立します(`rand_point_in_rect`, `ControlScaleProxy.cpp:172-202`)。

- 幅/高さ <= 2 の過小矩形は中心点を即返し(`:175-177`)
- それ以外は標準偏差を `width/3`, `height/3` とした正規分布(`:179-185`)で点を引き、**最大 8 回の拒否再サンプリング**で矩形内に入るまで再試行(`:188-197`)
- 外れ続ければ警告ログとともに中心点へフォールバック(`:199-201`)

**なぜ中心集中の正規分布か**: 常に矩形の中心を正確にクリックすると、BOT 検知に引っかかったり、狭いヒットボックスで外すことがあります。中心に集中しつつ揺らぎを持たせることで、人間らしい操作として成立させつつ外れリスクを抑えます。anaden でクリック座標にランダム性を持たせるなら、一様乱数より中心集中の正規分布の方が外れにくく、拒否再サンプリングの上限(8 回)と過小矩形の特別扱いはデッドロック/無限ループ対策として妥当です。

---

## 下位層のガード方針の非対称(注意点)

MAA の下位コントローラでは click と swipe の範囲外ガード方針が非対称です:

- `AdbController::click` は座標範囲外を**ログ出力するのみで拒否しない**(`AdbController.cpp:385-387`)
- `swipe` は**起点のみ clamp** し、終点の範囲外は許容する(`AdbController.cpp:417-421`)

anaden に移植する際は、この非対称性を意図的に踏襲するか、あるいはより厳密なガードに統一するかを明示的に決定すべきです。

---

## まとめ: anaden の解像度スケーリング設計

| 設計項目 | MAA | anaden |
|---------|-----|--------|
| 基準解像度 | 1280x720(`AsstTypes.h:28-29`) | 同一(完全互換) |
| 倍率計算 | 比ベース軸選択(`ControlScaleProxy.cpp:44-58`) | `ScreenScale::from_device_size` |
| 入力逆スケール | `int(p*scale)`(`:65-73`) | `LogicalPoint::to_device(scale)` |
| swipe 相対モード | `high_resolution_swipe_fix`(`:93-100`) | `keep_relative: bool` |
| 画像縮小 | `cv::INTER_AREA`(`Controller.cpp:139-151`) | `image::FilterType::Lanczos3` |
| 縮小タイミング | 取得要求時(demand) | 同一 |
| ROI スケーリング | 行わない(Vision が縮小済み画像を扱う) | 同一 |
| キャプチャ方式選別 | 初回ベンチマーク + 固定(`AdbController.cpp:569-697`) | `CaptureBenchmark` |

**移行の第 1 歩**(`resolution_design` / `migration_path` より): `ScreenScaler` を `anaden-vision` に追加し、`orchestrator.rs:152` の「フル解像度渡し」を廃止します。キャプチャを 720p へ `Lanczos3` 縮小してから `VisionContext` に渡すよう変更するだけで、ROI 導入と合わせて**精度と速度の両方に最大効果**が得られます。これは依存追加なしで実施できる、コストパフォーマンスの最も高い施策です。

---

### 関連ページ

- [[Architecture]] — anaden 全体アーキテクチャとレイヤ構成
- [[Design-Decisions]] — 720p 基準採用など主要な設計判断
- [[Template-Guide]] — 720p キャプチャからのテンプレート切り出し
- [[Tool-Reference]] — MAA ファイル参照のインデックス
- [[Future-Ideas]] — FFT/スパース高速経路など将来の最適化
- [[Device-Notes]] — Pixel 7a を含む実機別の解像度・スケール一覧
