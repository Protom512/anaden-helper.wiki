# OpenCV統合判断（opencv crate vs 純Rust自前実装）

> **現況メモ (2026-11-14)**: 本ページの「現状 SSE のみ」は過去の記録です。純 Rust の `CcoeffVisionEngine` が実装済みで `SseVisionEngine` と並存しています (`crates/anaden-vision/src/ccoeff.rs:12`, `impl VisionEngine` :208, `engine.rs:14`)。`opencv` crate への依存・`vision-opencv` feature は現行 Cargo.toml に存在しません (grep 0 hit)。「主軸は opencv crate」は当初判断として過去形で読むこと。現行パイプラインは ROI を全面使用しています。

anaden-vision のテンプレートマッチを「imageproc の SSE Normalized のみ」から抜け出し、MAA と同等の **TM_CCOEFF_NORMED（輝度・コントラスト不変）** に移行するための採用判断をまとめたページです。結論は **ハイブリッド構成** です。

> このページでわかること
> - なぜ純Rust一本足 scanning をやめ、OpenCV バインディングを主軸にするのか
> - `opencv` crate と image/imageproc をどう使い分けるか
> - feature flag によるビルド戦略とフォールバックのしくみ
> - 想定されるリスクとその打ち手

関連ページ: [[Architecture]] / [[Design-Decisions]] / [[Template-Guide]] / [[Vision-Engine-Design]] / [[Future-Ideas]] / [[Device-Notes]] / [[Quick-Start]] / [[Home]]

---

## TL;DR（結論）

| 項目 | 判断 |
|------|------|
| **推奨構成** | **ハイブリッド** |
| **マッチ本体（CCOEFF_NORMED）** | `opencv` crate 本家バインディングを**主軸** |
| **共通CVプリミティブ** | image / imageproc（純Rust）を維持 |
| **フォールバック** | 同じ trait API で裏側に**自前 Rust CCOEFF** を置く |
| **配布（Windows 主要）** | OpenCV ネイティブ dll 同梱で最高精度 |
| **CI / クロスビルド** | default features（純Rust フォールバック）で回し、ネイティブ依存を隔離 |

> 一言で言えば:**「主戦力は opencv crate、保険は自前 CCOEFF、両者を trait で透過する」**。

---

## なぜ今の純Rust一本が致命的か

anaden-vision の最大の弱点は `matcher.rs:72` の **SumOfSquaredErrorsNormalized（SSE Normalized）のみ** という点です。

### MAA とのアルゴリズム差

MAA は全マッチを `cv::TM_CCOEFF_NORMED`（`Matcher.cpp:188`）に固定しています。両者の本質的な違い:

| アルゴリズム | 平均除去 | 輝度・コントラスト不変 | 照明変動への強さ |
|--------------|----------|------------------------|------------------|
| **SSE Normalized**（現状） | なし | 弱い | 輝度シフトで即不一致 |
| **TM_CCOEFF_NORMED**（MAA） | あり（テンプレート/画像双方の平均を引く） | 強い | 照明変動に強い |

SSE のまま `0.95` の厳しい閾値（`scene_detector.rs:35`）を合わせると、両極端（マッチ漏れか誤検知か）に陥りやすくなります。さらに現状は `to_luma8` で RGB を捨て（`matcher.rs:67-68`）、ROI 制限なしで毎回画面全体を走査し（`scene_detector.rs:80-92`）、しかも haystack のグレースケール化と `resize_exact` を**テンプレートごとに毎回**繰り返しています。

### 自前 CCOEFF は「書けるが落とし穴が大きい」

CCOEFF_NORMED を `imageproc` だけで実装しようとすると、以下を全部自前で書くことになります。

- テンプレート/画像双方の**平均除去**
- **分散正規化**（ゼロ割り対策込み）
- mask 付きの**積和演算**
- 結果から最大位置を取り出す **minMaxLoc 相当**

これらはバグと精度の落とし穴が大きく、MAA が何年もかけて磨き上げた `Matcher.cpp` の等価性を素人が一発で再現するのは困難です。

---

## ハイブリッド構成の全体像

```mermaid
flowchart TD
    A[Recognizer trait] --> B{feature vision-opencv?}
    B -- 有効 --> C[CcoeffRecognizer/OpenCV]
    B -- 無効/ロード失敗 --> D[CcoeffRecognizer/PureRust]
    C --> E[opencv::imgproc::TM_CCOEFF_NORMED]
    D --> F[自前 CCOEFF_NORMED<br/>RGB 3ch 平均除去+分散正規化]
    E --> G[VisionHit]
    F --> G
    H[image / imageproc<br/>ROI crop, inRange, 積分図] --> A
```

### 各 crate の役割

| crate | 役割 | 主軸/補助 |
|-------|------|-----------|
| **opencv** | CCOEFF_NORMED マッチ本体。`match_template_with_mask` で MAA と等価。将来 `find_homography`/`perspective_transform`（FeatureMatcher 層）にも活用 | **主軸**（optional feature） |
| **image** | キャプチャのロード/デコード、RGBA→RGB 変換、ROI crop、ダウンサンプリング（`FilterType::Lanczos3` を INTER_AREA 近似として使用） | 補助（既存） |
| **imageproc** | 積分図 `integral_image` で色 F1 の `sum_active`、輝度 inRange 相当の二値化。CCOEFF を opencv に任せれば残務は軽い | 補助（既存） |
| **realfft** | 自前 FFT マスク付き CCOEFF 経路を**後段階で**導入する場合のみ。MAA の `I_sq_sum` チャネル和線形性最適化（`MaskedCcoeffMatcher.cpp:357-361`）を移植。`rustfft` より省メモリ | 将来 |
| **rustfft** | realfft の依存。直接は使わない想定 | 将来（間接） |
| **ndarray** | FFT 経路と ONNX 拡張時のテンソル表現。第1段では不要 | 将来 |

---

## opencv crate を主軸にする根拠

### 1. CCOEFF_NORMED の等価性が「1行」で手に入る

opencv crate では MAA と同じ `TM_CCOEFF_NORMED` を直接呼べます。

```rust
use opencv::core::{Mat, CV_32F};
use opencv::imgproc::{match_template_with_mask, TM_CCOEFF_NORMED};

/// ROI 済みの小領域を opencv に渡す。Mat と DynamicImage の往復は ROI サイズ分で済む。
fn ccoeff_normed(
    haystack: &Mat,
    template: &Mat,
    mask: &Mat,
) -> opencv::Result<Mat> {
    let mut result = Mat::default();
    // MAA Matcher.cpp:188 と同じアルゴリズム固定。
    match_template_with_mask(
        haystack, template, &mut result, TM_CCOEFF_NORMED, mask,
        &Mat::default(), // maskOutRange は既定
        true,            // use_mask
    )?;
    Ok(result)
}
```

これを `imageproc` で書き直すコスト（平均除去・分散正規化・mask 付き積和・minMaxLoc）に比べて圧倒的に小さく、かつ**バグが混入しにくい**点が決定的です。

### 2. MAA の真の差別化（FFT/スパース）は後回しでよい

MAA が本当に差別化しているのは OpenCV の遅さを回避する **FFT/スパース自前経路**（`MaskedCcoeffMatcher.cpp`）です。しかし anaden は今なお **ROI すらなく画面全体を走査する段階**です。

したがって現実的な順序は:

1. **まず ROI 絞り + OpenCV CCOEFF_NORMED** で 1〜2 桁の改善を確実に取る
2. ROI 導入後に残ったボトルネック次第で、FFT/スパースを段階的に自前実装に切り替える

> FFT/スパース最適化は「必要になってから作る」。早すぎる最適化を避ける判断です。

### 3. feature flag で堅牢さと最高精度を両立

opencv crate を主軸に据えつつ純Rust フォールバックを持てば、配布先で両立できます。

- **Windows 配布（主要ターゲット）**: OpenCV ネイティブ dll 同梱で**最高精度**
- **CI / クロスビルド**: ネイティブ依存を避け、自前経路で動く**堅牢さ**

---

## ビルド戦略と feature flag

### Cargo.toml 設計方針

```toml
# anaden-vision/Cargo.toml
[dependencies]
image = { workspace = true }
imageproc = { workspace = true }

[dependencies.opencv]
version = "0.93"
optional = true
default-features = false
features = ["imgproc"]   # CCOEFF_NORMED の本体

[features]
default = []                  # 純Rust のみ。opencv なしでビルドが通る
vision-opencv = ["dep:opencv"] # 本命経路を有効化
```

### 配布ビルドと CI ビルドの分離

| 用途 | features | OpenCV dll | 目的 |
|------|----------|-----------|------|
| **リリース配布（Windows）** | `vision-opencv` オン | `target/release` に同梱 | 最高精度 |
| **CI / クロスコンパイル検証** | `default`（純Rust） | 不要 | ネイティブ依存の脆さを隔離 |

### OpenCV ランタイム dll の同梱（Windows）

Windows では vcpkg または OpenCV 公式 prebuilt の `opencv_world*.dll` を `target/release` へコピーして配布します。これでエンドユーザー環境への OpenCV 個別インストール要求を無くします。

### VisionEngine trait で透過切替

呼び出し側は trait 経由で透過し、裏実装を `#[cfg(feature)]` で2系統用意します（詳細は [[Vision-Engine-Design]] の `Recognizer` trait を参照）。

```rust
pub trait Recognizer {
    fn recognize(&self, ctx: &VisionContext, spec: &RecognizeSpec)
        -> Option<VisionHit>;
    fn recognize_all(&self, ctx: &VisionContext, spec: &RecognizeSpec)
        -> Vec<VisionHit>;
}

#[cfg(feature = "vision-opencv")]
mod opencv_path;   // opencv::TM_CCOEFF_NORMED 経路

mod pure_rust_path; // 自前 CCOEFF_NORMED 経路（常にビルド）
```

---

## フォールバック設計

### 自動降格のトリガー

以下のいずれかで純Rust の自前 CCOEFF に降格します。

- opencv feature が**無効**なとき
- 実行時に OpenCV ロード失敗 / 未インストールを検出したとき

### 自前実装の要件

フォールバック用の自前実装は「**グレースケール化せず RGB 3チャネルで平均を引き分散で正規化する CCOEFF_NORMED**」を書きます（imageproc の SSE ではない）。最低限 MAA の精度優位性（**輝度シフト耐性**）だけは確保します。

```rust
/// 純Rust フォールバックの CCOEFF_NORMED（概念）。
/// RGB 3チャネルで平均を引き、分散で正規化する = 輝度・コントラスト不変。
fn ccoeff_normed_pure(
    haystack_rgb: &image::RgbImage,
    template_rgb: &image::RgbImage,
) -> Vec<f32> {
    // 1. テンプレート/画像双方の平均を引く（平均除去 = 輝度不変）
    // 2. 分散で正規化（コントラスト不変、ゼロ割り回避）
    // 3. 積和を取り正規化係数で割る
    // ※ SSE(scene_detector 現状)とは根本的に異なるアルゴリズム
    todo!("平均除去 + 分散正規化 + 積和")
}
```

### mask 付き/FFT 経路の扱い

純Rust フォールバックでは mask 付き/FFT 経路を**「mask = 全面有効 = マスク無し」**として振る舞わせます。**未実装を表明して止まるのではなく**、精度は落ちても動作は継続する設計です。

| 経路 | opencv 有効時 | フォールバック時 |
|------|---------------|------------------|
| NoMask | OpenCV CCOEFF_NORMED | 自前 CCOEFF_NORMED |
| OpenCv（密 mask） | `match_template_with_mask` | 全面有効 mask として NoMask 扱い |
| Sparse / FFT（将来） | 自前（後段階） | 全面有効 mask として NoMask 扱い |

---

## リスクと打ち手

### リスク1: OpenCV ネイティブ依存のビルド環境

`opencv` crate は OpenCV 4.x のネイティブ依存があり、Windows ビルド環境のセットアップ（vcpkg / CMake / PATH）が**初期障壁**になります。配布バイナリへの dll 同梱でサイズ増も発生します。MAA ノウハウでも `__ANDROID__` ifdef で閾値を変えるほど OpenCV の SIMD 性能が**プラットフォーム依存**（`MaskedCcoeffMatcher.cpp:175`）です。

> **打ち手**: 配布は dll 同梱でユーザー負担ゼロに。CI は純Rust で回し開発体験を確保。

### リスク2: match_template_with_mask が遅い

opencv crate の `match_template_with_mask` は MAA が明確に「遅い、特に Android」と評している経路です。これを主軸にしつつ **ROI 絞りで相殺しないと**、高解像度画面で逆に遅くなります。

> **打ち手**: ROI は **必須セット** で導入する。ROI を先に入れる（解像度正規化 + ROI が段階1）のはこのためです（移行パスの段階1〜2を参照）。

### リスク3: 薄い mask の輪郭マッチが遅い期間がある

FFT/スパース自前経路は最初は作らないため、薄い mask の輪郭マッチ（基建系）で MAA 並みの速度が出ない期間があります。ただし **anaden の対象画面で輪郭 mask が必須かは未確定**です。

> **打ち手**: まずは「色 F1 + ROI」で要件を満たせるか検証が先。mask が不要ならこのリスクは顕在化しない。

### リスク4: Mat と DynamicImage の往復変換コスト

opencv の `Mat` と image の `DynamicImage` では画像表現が異なり、変換コストがかかります。

> **打ち手**: **ROI crop 済みの小領域**を opencv に渡す設計にすれば、変換は ROI サイズ分で済む。全画面変換は避ける。

### リスク5: MSRV 整合性

edition 2024 + 最新 image/imageproc に対する `opencv` crate の MSRV 整合性。

> **打ち手**: 導入時に opencv crate が要求する Rust 版を確認する。`cargo update -p opencv --dry-run` 等で事前検証。

---

## 移行の優先順位（抜粋）

opencv 導入は独立した一手ではなく、解像度正規化・ROI・宣言的パイプラインと**セット**で進めます。詳細は [[Design-Decisions]] の移行パスを参照。

1. **段階1**: 解像度正規化（720p）と ROI 導入（依存追加なし、精度と速度の両方に効く）
2. **段階2**: CCOEFF_NORMED 化（**opencv feature flag** を追加、SSE を廃止）
3. **段階3**: 宣言的パイプライン（task.toml）で状態追加のノーコード化
4. **段階4**: マスクと色 F1（精度の仕上げ、`Matcher.cpp:190-219` `287-323` を忠実移植）
5. **段階5**: 前フレームキャッシュと TemplatePlanCache（最適化）
6. **段階6（将来）**: FFT/スパース高速マスク経路と ONNX 層

各段階で `cargo nextest run` で既存テストが壊れないことを確認しながら、**認識アルゴリズム層だけ差し替え**、GameState / GameStateMachine / Orchestrator は維持します。

---

## まとめ

- **純Rust一本をやめ、opencv crate を主軸にする**: CCOEFF_NORMED の等価性が低リスクで手に入るため
- **自前 CCOEFF は裏側に残す**: feature flag で透過切替、ネイティブ依存を隔離
- **ROI は必須セット**: `match_template_with_mask` の遅さを相殺するため
- **FFT/スパースは後回し**: 早すぎる最適化を避け、ボトルネック顕在化後に段階導入

この構成で、MAA の最大の強みである「輝度・コントラスト不変の高精度マッチ」を低リスクで取り込みつつ、純Rust の配布容易性と CI 堅牢さを手放さない設計になります。
