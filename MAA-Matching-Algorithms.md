# MAAのマッチングアルゴリズム（CCOEFF・マスク・FFT・色数え）

> **現況メモ (2026-11-14)**: 本ページの「anaden は SSE のみ」は過去の記録です。純 Rust `CcoeffVisionEngine` 実装済み (`crates/anaden-vision/src/ccoeff.rs:12`)。opencv crate 依存は現行 Cargo.toml に存在しません。本ページは MAA 側の技法解体と移植方針の記録として読むこと。

MAA（MaaAssistantArknights）のテンプレートマッチングは、単一のアルゴリズム `cv::TM_CCOEFF_NORMED` を固定採用しつつ、マスクの有無と密度に応じて **FFT / スパース直積算 / OpenCV** の3経路を切り替えることで、精度と速度を両立しています。さらに HSV/RGB の色数え上げによる **F1 スコア** を形状マッチ結果に掛け合わせ、輝度だけでは区別できない色相の違いを補います。このページでは MAA のマッチング中核（`Matcher.cpp`, `MaskedCcoeffMatcher.cpp`）の技法を解体し、anaden が現状持つ SSE（SumOfSquaredErrorsNormalized）方式との差分と Rust への移植方針を示します。

**このページでわかること**

- なぜ MAA が `TM_CCOEFF_NORMED` 一本に絞るのか（輝度・コントラスト不変性）
- マスク生成（GrayRange/ColorRange の和集合 + モルフォロジー閉演算）の仕組み
- マスク付きマッチングの3経路（FFT / スパース / OpenCV）切替ロジック
- HSV/RGB 色数え上げ F1 スコアの計算方法
- anaden の SSE 方式との本質的違いと Rust 移植設計

関連: [[Architecture]] / [[Design-Decisions]] / [[Template-Guide]] / [[Future-Ideas]]

---

## TL;DR

| 項目 | MAA | anaden（現状） | 移植方針 |
|------|-----|----------------|----------|
| 基本アルゴリズム | `TM_CCOEFF_NORMED` 固定（`Matcher.cpp:188`） | `SSE Normalized` のみ（`matcher.rs:72`） | CCOEFF_NORMED に統一 |
| 輝度不変性 | 平均除去で照明変動に強い | 輝度シフトで即不一致 | 平均除去を移植 |
| 色情報 | RGB 3チャネル保持 | `to_luma8` で破棄（`matcher.rs:67`） | RGB 保持 + 色 F1 |
| マスク | GrayRange/ColorRange 和集合 | なし | `MaskBuilder` を追加 |
| 高速経路 | FFT/スパース/OpenCV の3経路 | なし | 段階導入（OpenCV→FFT） |
| 色 F1 | HSV/RGB の F1 乗算 | なし | `ColorCountScorer` を追加 |

**結論**: anaden の最も致命的な弱点は matcher.rs:72 の「SSE Normalized のみ」です。MAA は全マッチを `cv::TM_CCOEFF_NORMED`（`Matcher.cpp:188`）に固定し、テンプレートと画像の双方の平均を引くことで輝度・コントラスト不変を実現しています。まずは CCOEFF_NORMED 化と色 F1 で精度を、ROI 絞りで速度を確保し、ボトルネック次第で FFT/スパース経路を自前実装するのが現実的な順序です。

---

## TM_CCOEFF_NORMED: なぜこのアルゴリズム一本なのか

### CCOEFF の数式と意味

正規化相互係数（CCOEFF_NORMED）は、テンプレート `T` と画像ウィンドウ `I` の双方から**平均を引いた上で**正規化相互相関をとる指標です。

```
γ(x,y) = Σ(T'(x',y') · I'(x+x', y+y')) / sqrt(ΣT'² · ΣI'²)

T' = T - mean(T)    （テンプレートの平均を除去）
I' = I - mean(I)    （ウィンドウの平均を除去）
```

MAA の `Matcher.cpp:187-188` には次の通り固定されています。

```cpp
// src/MaaCore/Vision/Matcher.cpp:187-188
// 目前所有的匹配都是用 TM_CCOEFF_NORMED
// （現在の全マッチは TM_CCOEFF_NORMED 使用）
int match_algorithm = cv::TM_CCOEFF_NORMED;
```

> 中国語コメントは「現在の全マッチは TM_CCOEFF_NORMED 使用」という意味です。

### 平均除去がもたらす不変性

平均を引くことで以下の変動に対してマッチ結果が**不变**になります。

| 変動種別 | 効果 | 実際の影響 |
|----------|------|------------|
| 輝度シフト（全体が明るい/暗い） | `I' = I - mean(I)` で相殺 | 照明ムラ・時間帯変化に強い |
| コントラスト変化 | 分母 `sqrt(ΣI'²)` で正規化 | 画面の明るさ設定差を吸収 |

これに対し **SSE（二乗誤差）** は絶対値の差をそのまま二乗するため、輝度シフト1つで即座に不一致になります。anaden が `matcher.rs:72` で SSE Normalized のみを採用しているのは、照明変動への耐性が著しく低い根本的な弱点です。

### anaden の SSE との対比

```rust
// anaden-vision/src/matcher.rs:67-72（現状の弱点）
// to_luma8 で RGB を破棄 → 色での識別が不可能
let img = image::to_luma8(haystack);
let tmpl = image::to_luma8(template);
// SSE Normalized のみ → 輝度シフトに弱い
let score = sse_normalized(&img, &tmpl);
```

```mermaid
graph LR
    A[キャプチャ画像] --> B{アルゴリズム}
    B -->|MAA| C[CCOEFF_NORMED<br/>平均除去]
    B -->|anaden現状| D[SSE Normalized<br/>絶対差]
    C --> E[照明変動に強い<br/>色保持]
    D --> F[照明変動に弱い<br/>色破棄]
```

---

## マスク生成: 輪郭マッチの要

### GrayRange / ColorRange の和集合

MAA はテンプレート画像から特定の色域を抽出して2値マスクを生成します。`Matcher.cpp:190-219` の `calc_mask` ラムダが中心です。

```cpp
// src/MaaCore/Vision/Matcher.cpp:190-219（要約）
auto calc_mask = [&](/* ... */) {
    cv::Mat mask = cv::Mat::zeros(templ.size(), CV_8UC1);
    for (auto& range : ranges) {
        cv::Mat current_mask;
        if (range is GrayRange) {
            // グレースケールで輝度範囲
            cv::inRange(templ_gray, lo, hi, current_mask);
        } else { // ColorRange
            // BGR で色範囲
            cv::inRange(templ, lo, hi, current_mask);
        }
        // 和集合をとる（白か黒の線のような離合集を扱う）
        cv::bitwise_or(mask, current_mask, mask);
    }
    if (with_close) {
        // 3x3 モルフォロジー閉演算で小穴を埋める
        auto kernel = cv::getStructuringElement(cv::MORPH_RECT, cv::Size(3,3));
        cv::morphologyEx(mask, mask, cv::MORPH_CLOSE, kernel);
    }
    return mask;
};
```

| 構成要素 | 役割 | 実例 |
|----------|------|------|
| `GrayRange` | グレースケールの輝度範囲 | 線画の輪郭（黒〜濃灰） |
| `ColorRange` | BGR の色範囲 | 赤い線 + 白い線の和集合 |
| `bitwise_or` | 複数範囲の和集合 | 「白か黒の線」のような離合集 |
| `MORPH_CLOSE` | 3x3 閉演算 | ノイズで空いた小穴を埋める |

### マスク生成元の切替（mask_src）

マスクを「テンプレートから」作るか「画像から」作るかで経路が分岐します（`Matcher.cpp:226-230`）。

```mermaid
graph TD
    A[mask_src?] -->|false<br/>テンプレートから生成| B[MaskedCcoeffMatcher<br/>FFT/スパース/OpenCV]
    A -->|true<br/>画像から生成| C[OpenCV mask 付き<br/>matchTemplate]
    B --> D{should_fallback?}
    D -->|はい| C
    D -->|いいえ| E[FFT またはスパース]
```

> **Gotcha**: `mask_src=false` かつマスクが全面有効（全画素マスク）の場合は「実質マスク無し」とみなして単純 `matchTemplate` にフォールバックします（`Matcher.cpp:236-239`）。`MaskedCcoeffMatcher` は `mask_src=false` の場合のみ呼ばれます（`Matcher.cpp:235`）。

### Rust 設計例: MaskBuilder

```rust
// anaden-vision/src/engine.rs（設計案）
use image::{GrayImage, ImageBuffer, Rgb, RgbImage};

/// MAA AsstTypes.h:557-563 の GrayRange/ColorRange 型に相当
pub enum MaskSpec {
    GrayRanges(Vec<(u8, u8)>, bool /*with_close*/),
    ColorRanges(Vec<([u8; 3], [u8; 3])>, bool),
}

/// inRange + bitwise_or + optional close。imageproc または自前で実装。
pub fn build_mask(template: &RgbImage, spec: &MaskSpec) -> GrayImage {
    let (w, h) = template.dimensions();
    let mut mask: GrayImage = ImageBuffer::from_pixel(w, h, image::Luma([0u8]));

    match spec {
        MaskSpec::GrayRanges(ranges, with_close) => {
            for &(lo, hi) in ranges {
                for px in template.enumerate_pixels() {
                    let gray = luma_of(px.2);
                    if gray >= lo && gray <= hi {
                        mask.get_pixel_mut(px.0, px.1).0[0] = 255; // bitwise_or 相当
                    }
                }
            }
            if *with_close { close_3x3(&mut mask); }
        }
        MaskSpec::ColorRanges(ranges, with_close) => {
            for &(lo, hi) in ranges {
                for px in template.enumerate_pixels() {
                    if in_color_range(px.2, &lo, &hi) {
                        mask.get_pixel_mut(px.0, px.1).0[0] = 255;
                    }
                }
            }
            if *with_close { close_3x3(&mut mask); }
        }
    }
    mask
}
```

---

## 3経路切替: FFT / スパース / OpenCV

MAA が真に差別化しているのは、OpenCV の `mask` 付き `matchTemplate` が遅い（特に Android）問題を回避するための **自前実装** です。マスク密度と結果サイズに応じて最適経路を選びます（`MaskedCcoeffMatcher.cpp:173-201`）。

### 経路選択ロジック

```mermaid
graph TD
    A[マスク付きマッチ要求] --> B{should_fallback_to_opencv?}
    B -->|result<1000 & mask<2000<br/>高速化維持| C[OpenCV フォールバック]
    B -->|K<2000 & K*result<3e7| D[スパース直積算]
    B -->|それ以外| E[FFT 経路]
    C --> F[matchTemplate<br/>mask 付き]
    D --> G[非零画素のみ<br/>直接畳み込み]
    E --> H[xcorr via cv::dft<br/>冗長 FFT 削減]
```

```cpp
// src/MaaCore/Vision/MaskedCcoeffMatcher.cpp:173-201（要約）
bool should_fallback_to_opencv(int mask_pixels, int result_positions) {
    // result_positions<1000 && mask<2000 は高速化を維持
    if (result_positions < 1000 && mask_pixels < 2000) return true;

    int K = mask_pixels;
#ifdef __ANDROID__
    // Android は OpenCV SIMD が遅い → より積極的に自前経路
    return K * result_positions < 8e6;
#else
    // Windows は OpenCV が速い → 閾値を緩く
    return K * result_positions < 2.5e7;
#endif
}
```

> **Gotcha**: `should_fallback_to_opencv` の閾値は、ソースコメントで「謎のチューニング値（実測ベース）」と書かれたマジックナンバーです（`MaskedCcoeffMatcher.cpp:175`）。Windows と Android で OpenCV の SIMD 性能差が大きいため `#ifdef __ANDROID__` で閾値を変えています。

### 経路1: スパース直積算（薄マスク高速経路）

マスクの非零画素だけをリスト化し、直接相関和として畳み込みます（`MaskedCcoeffMatcher.cpp:251-309`）。

```cpp
// src/MaaCore/Vision/MaskedCcoeffMatcher.cpp:251-303（要約）
// K<SPARSE_K_LIMIT(2000) かつ K*result_positions<SPARSE_WORK_LIMIT(3e7) のとき選択
struct SparseEntry { int dx, dy; double T_prime[3]; };

// TemplatePlan 構築時に mask>0.5 の画素だけを集める
for (非零画素) {
    sparse_entries.push_back({dx, dy, {T_prime[0], T_prime[1], T_prime[2]}});
}

// match 内で各 SparseEntry について全(y,x)位置をループし蓄積
for (auto& entry : sparse_entries) {
    for (int y = 0; y < rh; y++) {
        for (int x = 0; x < rw; x++) {
            // CV_64F で catastrophic cancellation を防止
            numerator += entry.T_prime[c] * I_c(y+dy, x+dx);
            sum_MI_c += I_c(y+dy, x+dx);
            sum_MI2_c += I_c(y+dy, x+dx) * I_c(y+dy, x+dx);
        }
    }
}
// 分散: sigma_I_sq = sum_MI2 - (sum_MI_c^2)/mask_area
// 相関係数: result = numerator / sqrt(sigma_I_sq * sigma_T_sq)
```

**なぜスパースが速いのか**: マスクが薄い（例: 基建タスクの輪郭）場合、全画素の FFT より非零画素だけの直接畳み込みの方が計算量が小さく済みます。スパースさは `TemplatePlan` の `K` で評価できます。

> **Gotcha**: 分散計算は `CV_64F`（倍精度）で行い、catastrophic cancellation（桁落ち）を防ぎます（`MaskedCcoeffMatcher.cpp:256`）。結果は `CV_32F` で返りますが、FFT 経路も内部は `CV_64F` で計算して最後に `convertTo` します（`MaskedCcoeffMatcher.cpp:396-398`）。

### 経路2: FFT 経路（冗長 FFT 削減）

`cv::dft` で相互相関（xcorr）を実装し、OpenCV 標準の冗長な FFT を削ります（`MaskedCcoeffMatcher.cpp:311-399`）。

```cpp
// src/MaaCore/Vision/MaskedCcoeffMatcher.cpp:336-374（要約）
// xcorr: mulSpectrums(dft_A, dft_B, spectrum, 0, true) → 逆 dft(DFT_SCALE)
auto xcorr_into = [&](Mat& dft_A, Mat& dft_B, Mat& dest) {
    Mat spectrum;
    cv::mulSpectrums(dft_A, dft_B, spectrum, 0, true);
    cv::idft(spectrum, dest, cv::DFT_SCALE);
};

// チャネル和の線形性による FFT 削減（最も価値のある最適化）
// Σ_c(M ⋆ I_c²) = M ⋆ (Σ_c I_c²)  ← I_sq_sum を1回の FFT で済ませる
Mat I_sq_sum = I_c0² + I_c1² + I_c2²;  // 先にチャネル和
Mat I_sq_dft = dft(I_sq_sum);           // FFT 1回

// 3チャネルで T'_c との xcorr と sum_MI_c² を累積
for (int c = 0; c < 3; c++) {
    numerator += xcorr(T_prime_c_dft, I_c_dft);
    sum_MI_c2 += xcorr(M_dft, I_c_dft);  // M と T'_c の FFT は plan にキャッシュ
}
```

| 最適化 | 内容 | 効果 |
|--------|------|------|
| スペクトルキャッシュ | `T'_c`, `M` の FFT を plan に保持 | 呼び出し跨ぎで不変 |
| チャネル和の線形性 | `I_sq_sum` を1回 FFT | FFT 回数を大幅削減 |
| `getOptimalDFTSize` | DFT サイズを最適化 | FFT 計算量を最小化 |

> **Gotcha**: FFT 経路は `CV_64F` で `cv::patchNaNs` が使えないため、`cv::compare(result, result, nan_mask, CMP_NE)` で NaN 検出して `setTo(0.0)` します（`MaskedCcoeffMatcher.cpp:388-390`）。`Matcher::analyze` 側でも `inRange` で NaN を弾く二重防御があります（`Matcher.cpp:31`）。

### 経路3: OpenCV フォールバック

上記2経路の条件を満たさない場合は OpenCV 標準の mask 付き `matchTemplate` に落とします（`Matcher.cpp:282`）。

```cpp
// src/MaaCore/Vision/Matcher.cpp:282
cv::matchTemplate(image_match, templ_match, matched,
                  match_algorithm, mask_opt.value());
```

### Rust 設計例: 経路セレクタ

```rust
// anaden-vision/src/engine.rs（設計案）

/// MAA should_fallback_to_opencv(MaskedCcoeffMatcher.cpp:173) 相当
pub enum CcoeffPath { OpenCv /*密 mask*/, Sparse /*薄 mask*/, Fft /*中間*/, NoMask }

pub fn select_path(
    mask: &Option<MaskSpec>,
    result_positions: usize,
    mask_pixels: usize,
) -> CcoeffPath {
    match mask {
        None => CcoeffPath::NoMask,
        Some(_) if mask_pixels < 2000 && result_positions < 1000 => CcoeffPath::Sparse,
        // anaden は初期は OpenCV フォールバック優先
        _ => CcoeffPath::OpenCv,
    }
}

/// スパース経路の Rust 実装（設計案）
pub struct SparseEntry { pub dx: i32, pub dy: i32, pub t_prime: [f64; 3] }

pub fn sparse_match(
    image: &[f64], img_w: usize, img_h: usize,
    entries: &[SparseEntry], threshold: f64,
) -> Option<(usize, usize, f64)> {
    // Vec<(i32, i32, [f64;3])> で非零画素を持ち、内側ループは SIMD に頼る
    // 分散計算は f64 で catastrophic cancellation を防止
    let mut best = (0usize, 0usize, 0.0f64);
    for y in 0..img_h {
        for x in 0..img_w {
            let mut numerator = 0.0f64;
            let mut sum_mi = [0.0f64; 3];
            for e in entries {
                let idx = ((y as i32 + e.dy) as usize) * img_w + ((x as i32 + e.dx) as usize);
                for c in 0..3 {
                    numerator += e.t_prime[c] * image[idx * 3 + c];
                    sum_mi[c] += image[idx * 3 + c];
                }
            }
            // result = numerator / sqrt(sigma_I_sq * sigma_T_sq)
            // ...（分散計算は省略）
        }
    }
    None // 実装は省略
}
```

---

## HSV/RGB 色数え上げ: F1 スコアによる色制約

CCOEFF は輝度ベースの指標なので、色相の違い（赤ボタン vs 青ボタン）を区別できません。MAA は HSV/RGB 色空間でアクティブ画素を数え、**F1 スコア** を CCOEFF 結果に掛け合わせます（`Matcher.cpp:287-323`）。

### F1 スコアの計算

```cpp
// src/MaaCore/Vision/Matcher.cpp:287-322（要約）
// 1. テンプレートと画像のアクティブ画素を2値化
cv::Mat templ_active = calc_mask(templ, color_scales, ...);
cv::Mat image_active = calc_mask(image, color_scales, ...);
cv::threshold(templ_active, templ_active, 0, 1, cv::THRESH_BINARY);
cv::threshold(image_active, image_active, 0, 1, cv::THRESH_BINARY);

// 2. tp = TM_CCORR による共起画素数
cv::Mat tp_mat;
cv::matchTemplate(image_active, templ_active, tp_mat, cv::TM_CCORR);

// 3. tp_fn = テンプレートのアクティブ画素総数
int tp_fn = cv::countNonZero(templ_active);

// 4. sum_active = 画像のアクティブ画素のウィンドウ和（積分図で一括算出）
cv::Mat integral_img;
cv::integral(image_active, integral_img, CV_64F);
// sum_active_i = integral_img からウィンドウ和を取得

// 5. F1 = 2*tp / (sum_active_i + tp_fn)
cv::Mat count_result = 2.0 * tp_mat / (sum_active + tp_fn);

// 6. pure_color なら CCOEFF 結果を 1.0 で上書き
if (pure_color) matched = 1.0;

// 7. 最終 matched = matched * count_result
matched = matched.mul(count_result);
```

> **Gotcha**: `pure_color=true` のときは CCOEFF 結果を 1.0 で上書きし、純粋に色の F1 だけで判定します（`Matcher.cpp:318-320`）。`color_scales` が空でないときだけ F1 乗算が有効です。

### HSV 変換の1回キャッシュ

HSV モードの場合、`Matcher.cpp:175-181` で BGR→HSV 変換を1回だけ計算して再利用します。

```cpp
// src/MaaCore/Vision/Matcher.cpp:175-181（要約）
cv::Mat image_hsv;
if (method == HSVCount) {
    cv::cvtColor(image, image_hsv, cv::COLOR_BGR2HSV);  // 1回だけ
}
// 以降の calc_mask は image_hsv を使い回す
```

### Rust 設計例: ColorCountScorer

```rust
// anaden-vision/src/engine.rs（設計案）

/// MAA Matcher.cpp:287-323 の F1 色数え上げに相当
pub struct ColorCountScorer {
    pub color_scales: Vec<ColorScale>, // HSV または RGB の色域
    pub pure_color: bool,
}

pub struct ColorScale {
    pub lower: [u8; 3],
    pub upper: [u8; 3],
}

impl ColorCountScorer {
    /// CCOEFF 結果に F1 を乗算
    pub fn apply(&self, shape_score: f64, image: &RgbImage, template: &RgbImage) -> f64 {
        if self.color_scales.is_empty() {
            return shape_score; // F1 無効
        }

        // 1. アクティブ画素を2値化
        let image_active = self.active_pixels(image);
        let templ_active = self.active_pixels(template);

        // 2. tp = 共起画素数（TM_CCORR 相当）
        let tp = count_cooccurrence(&image_active, &templ_active);

        // 3. tp_fn = テンプレートのアクティブ画素総数
        let tp_fn = templ_active.iter().filter(|&&v| v).count() as f64;

        // 4. sum_active = 積分図でウィンドウ和を一括算出
        let integral = integral_image(&image_active);
        let sum_active = window_sum(&integral, template.dimensions());

        // 5. F1 = 2*tp / (sum_active + tp_fn)
        let f1 = if sum_active + tp_fn > 0.0 {
            2.0 * tp / (sum_active + tp_fn)
        } else {
            0.0
        };

        // 6. pure_color なら shape を 1.0 で上書き
        let base = if self.pure_color { 1.0 } else { shape_score };

        // 7. 最終スコア = shape × F1
        base * f1
    }
}
```

---

## テンプレート別閾値とマルチテンプレート優先採用

MAA はテンプレートと閾値をベクタで複数保持し、最初に閾値を越えたものを採用します（`Matcher.cpp:36, 83-91`）。

```cpp
// src/MaaCore/Vision/Matcher.cpp:83-91（要約）
for (size_t i = 0; i < templs.size(); i++) {
    // ...マッチ実行...
    double max_val;
    cv::minMaxLoc(matched, nullptr, &max_val, nullptr, &max_loc);

    // テンプレート別閾値と比較
    if (max_val < templ_thres[i]) {
        continue;  // 下回れば次テンプレート
    }

    // 初めて閾値越えればその場で return
    m_result.rect = ...;
    return true;
}
```

### NaN 弾きの二重防御

```cpp
// src/MaaCore/Vision/Matcher.cpp:30-34（要約）
// inRange で NaN/範囲外を除外してから minMaxLoc
cv::Mat valid_mask;
cv::inRange(matched, 0.0, 1.0 + 1e-5, valid_mask);  // NaN を弾く
cv::Mat masked;
matched.copyTo(masked, valid_mask);
double max_val;
cv::minMaxLoc(masked, nullptr, &max_val, nullptr, &max_loc);
// max_loc に ROI オフセットを加算して Rect 作成
```

### Rust 設計例: マルチテンプレート打切

```rust
// anaden-vision/src/engine.rs（設計案）

/// MAA Matcher.cpp:36,83-91 のテンプレ別閾値 + 初ヒット打切
pub fn match_multi_templates<R: Recognizer>(
    recognizer: &R,
    ctx: &VisionContext,
    spec: &RecognizeSpec,
) -> Option<VisionHit> {
    for tmpl in &spec.templates {
        if let Some(hit) = recognizer.recognize(ctx, &spec_for(tmpl)) {
            if hit.score.exceeds_threshold(&tmpl.threshold) {
                return Some(hit); // 初ヒットで即 return
            }
            // 閾値未満は continue（次テンプレート）
        }
    }
    None
}

/// NaN 弾き + minMaxLoc 相当。MAA Matcher.cpp:31 の二重防御
fn best_loc(score_map: &[f32]) -> Option<(usize, usize, f32)> {
    score_map.iter().enumerate()
        .filter(|(_, &v)| v.is_finite() && (0.0..=1.0 + 1e-5).contains(&v))
        .max_by(|(_, a), (_, b)| {
            a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal)
        })
        .map(|(i, &v)| (i, i, v))
}
```

---

## TemplatePlan キャッシュと revision 同期

FFT/スパースの前処理は重いため、LRU + 64MB 上限 + revision でキャッシュします（`MaskedCcoeffMatcher.h:50`, `MaskedCcoeffMatcher.cpp:38-52`）。

```cpp
// src/MaaCore/Vision/MaskedCcoeffMatcher.cpp:89-171（要約）
// k_max_cache_bytes = 64MB
// m_lru_list (std::list) + m_template_plan_cache (unordered_map) で LRU 構成

TemplatePlan& get_or_build_template_plan(/* templ_name, revision, mask_ranges, mask_close */) {
    // キャッシュヒットで LRU 先頭に splice
    auto it = m_template_plan_cache.find(key);
    if (it != end) {
        m_lru_list.splice(begin, m_lru_list, it->second.lru_it);
        return it->second.plan;
    }
    // ビルド
    auto plan = build_plan(/* T_prime, M, sparse_entries */);
    auto bytes = calc_plan_bytes(plan);
    // サイズ上限超過時は LRU 末尾から淘汰
    while (m_total_bytes + bytes > k_max_cache_bytes && !m_lru_list.empty()) {
        evict_lru_tail();
    }
    // ...挿入...
}

// src/MaaCore/Vision/MaskedCcoeffMatcher.cpp:38-52
// TemplResource の revision が変わると全キャッシュをクリア
void sync_cache_revision(int64_t new_revision) {
    if (new_revision != m_cache_revision) {
        m_template_plan_cache.clear();
        m_lru_list.clear();
        m_cache_revision = new_revision;
    }
}
```

> **Gotcha**: `cv::Mat` はハッシュ不可能なため、`make_mat_cache_key`（`MaskedCcoeffMatcher.cpp:63-76`）は FNV-1a 行ハッシュでキャッシュキー化します。anaden ではリソース名でキーを作る設計が妥当です。

### Rust 設計例: TemplatePlanCache

```rust
// anaden-vision/src/engine.rs（設計案）
use lru::LruCache;
use std::num::NonZeroUsize;

pub struct TemplatePlanCache {
    cache: LruCache<String, TemplatePlan>,  // キー = リソース名 + revision
    revision: u64,
}

pub struct TemplatePlan {
    pub t_prime: [[f64; 3]; /* N */],  // 平均除去済みテンプレート
    pub m: Vec<u8>,                      // マスク
    pub sparse_entries: Vec<SparseEntry>,
    pub t_prime_dft: Option<Vec<f64>>,   // FFT 経路用スペクトル（キャッシュ）
    pub bytes: usize,
}

impl TemplatePlanCache {
    /// revision 変更時に全クリア（MAA sync_cache_revision 相当）
    pub fn check_revision(&mut self, new_revision: u64) {
        if new_revision != self.revision {
            self.cache.clear();
            self.revision = new_revision;
        }
    }

    pub fn get_or_build(&mut self, templ_name: &str) -> &TemplatePlan {
        self.cache
            .get_or_insert(templ_name.to_string(), || build_plan(templ_name))
    }
}
```

---

## anaden の SSE 方式との包括的対比

```mermaid
graph TB
    subgraph MAA
        MA1[CCOEFF_NORMED<br/>輝度不変]
        MA2[マスク 3経路<br/>FFT/スパース/OpenCV]
        MA3[色 F1 乗算]
        MA4[テンプレ別閾値]
        MA5[TemplatePlan LRU]
        MA1 --> MA6[高精度・高速]
        MA2 --> MA6
        MA3 --> MA6
    end
    subgraph anaden現状
        AN1[SSE Normalized<br/>輝度シフトに弱い]
        AN2[to_luma8<br/>色破棄]
        AN3[全面走査<br/>ROI なし]
        AN1 --> AN4[精度・速度ともに課題]
        AN2 --> AN4
        AN3 --> AN4
    end
```

| 観点 | MAA | anaden 現状 | 影響 |
|------|-----|-------------|------|
| アルゴリズム | CCOEFF_NORMED（平均除去） | SSE Normalized（絶対差） | 照明変動耐性 |
| 色情報 | RGB 3チャネル保持 | `to_luma8` で破棄 | 色での識別不可 |
| マスク | GrayRange/ColorRange 和集合 | なし | 背景ノイズに弱い |
| 高速経路 | FFT/スパース/OpenCV 切替 | なし | 大画面で遅い |
| ROI | 局所走査 | 全面走査（`scene_detector.rs:80`） | 線形遅延 |
| 色 F1 | HSV/RGB F1 乗算 | なし | 色相誤認 |
| キャッシュ | TemplatePlan LRU + revision | なし（`matcher.rs:67` で毎回前処理） | 重複計算 |

### 移植の優先順位

MAA ノウハウの `rust_mapping_hints` に基づく移植段階です。

```mermaid
graph LR
    A[段階1<br/>ROI + 解像度正規化] --> B[段階2<br/>CCOEFF_NORMED 化]
    B --> C[段階3<br/>宣言的パイプライン]
    C --> D[段階4<br/>マスク + 色 F1]
    D --> E[段階5<br/>前フレームキャッシュ]
    E --> F[段階6<br/>FFT/スパース経路]
```

1. **段階1**: 解像度正規化（720p）と ROI 導入。依存追加なしで最大効果。
2. **段階2**: CCOEFF_NORMED 化（opencv feature flag）。照明変動耐性を MAA 並みに。
3. **段階3**: 宣言的パイプライン（`task.toml`）。状態追加のノーコード化。
4. **段階4**: `MaskBuilder` と `ColorCountScorer`。マスクと色 F1 で精度の仕上げ。
5. **段階5**: 前フレームキャッシュと `TemplatePlanCache`。最適化。
6. **段階6**: FFT/スパース自前経路（realfft）。ボトルネック解消。

---

## まとめ: MAA のマッチング哲学

MAA のマッチング設計の核心は、以下の3層構造にあります。

1. **精度の層**: `TM_CCOEFF_NORMED` 固定で輝度・コントラスト不変性を確保。RGB 3チャネルで色情報を保持。
2. **色制約の層**: HSV/RGB の F1 スコアを乗算し、形状マッチに色相制約を加える。
3. **速度の層**: マスク密度と結果サイズに応じて FFT/スパース/OpenCV の3経路を切り替え、テンプレート前処理は LRU + revision でキャッシュ。

anaden は現状 SSE Normalized のみで、これら3層すべてが欠如しています。ただし `TemplateMatcher` のクリーンな API 設計、`MatchConfidence` の型安全閾値比較、`SceneDetector` の投票制誤検出抑制、`GameState` enum と `GameStateMachine` のループ検出、`Orchestrator` の Sense→Think→Act ループ構造は堅牢で、**認識アルゴリズム層だけ差し替えれば維持できる再利用可能な資産**です。

詳細は [[Design-Decisions]]（OpenCV ハイブリッド方針）と [[Architecture]]（VisionEngine trait 設計）を参照してください。
