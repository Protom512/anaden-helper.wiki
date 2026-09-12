# Future Ideas

## 1. Tiny Vision LLM による画面認識

テンプレートマッチングの代わりに、超小型 CNN（~40万パラメータ）でゲーム画面を分類。

**メリット:**
- 輝度変化・アニメーション中の画面に強い
- 推論速度 2〜5ms（テンプレートマッチングより速い）
- 新規画面の対応コストが低い

**推奨アーキテクチャ:**
```
第1層: CNN → トップレベル分類（Title/Home/Battle/Menu/Dialog/Loading）
第2層: テンプレートマッチング → 詳細分類（BattlePhase, MenuTab 等）
```

**学習データ:** 1クラス 300枚 × 15クラス ≈ 4,500枚

**Rust 推論:** PyTorch → ONNX エクスポート → `ort` crate

## 2. YouTube プレイ動画からの学習データ

**手順:**
1. `yt-dlp` で 720p プレイ動画を 10〜15時間分ダウンロード
2. ハイブリッド抽出（シーン変化検出 + 5秒間隔）で約 5,000〜10,000枚取得
3. 既存 `SceneDetector` で 70〜95% を自動ラベリング
4. 残り約 500〜1,000枚を手動ラベリング

**法的配慮:** 画面のみ抽出、音声不使用、学習データは非公開。自分のプレイキャプチャを優先。

## 3. 統合ロードマップ

| Phase | 内容 | 期間 |
|-------|------|------|
| Phase 1 | テンプレート追加でカバレッジ向上 | 今すぐ |
| Phase 2 | カスタム CNN 導入（ONNX + ort） | 1〜2週間 |
| Phase 3 | YouTube データで希少ケース補完 | 必要に応じて |
| Phase 4 | ハイブリッド推論に移行 | Phase 2 完了後 |

影響範囲は `anaden-vision` 内部のみ。上位層の変更は不要。

## 4. その他

- **マルチデバイス対応**: 解像度非依存のテンプレートスケーリング
- **録画・リプレイ機能**: 操作シーケンスの記録と再実行
- **リモート操作 UI**: Web フロントエンドからの操作制御

## maa-framework-rs 部分採用候補 (評価日: 2026-08-21)

[MaaXYZ/maa-framework-rs](https://github.com/MaaXYZ/maa-framework-rs) (MaaFramework 公式 Rust binding) を評価。

- **Android**: **Issue #188 (2026-09-10) でサポート自体を削除**（実機検証の結果、アンチチートが `adb input tap` を無視し scrcpy-control/minitouch 注入が必須で実用に耐えず）。以下の Android 系構想は実現しない
- **PC**: win32 controller = PrintWindow + SendInput 系 → anaden-device が既に自前実装・実証済み、新規価値なし
- **Vision**: MAA matching は当 Wiki で解剖済み、anaden-vision に意図的に再実装済み (Lanczos3・ROI体系・contract tests)。全採換は rewrite
- **唯一の価値**: **OCR backend** (custom recognizer 経由で部分採用可) — OCR 必要が生じた際の候補。LGPL-3.0 + C++ SDK DLL 配布要件に注意
