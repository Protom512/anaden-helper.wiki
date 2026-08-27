# review-gate レビュー精度の定量検証（Issue #76）

過去マージ済みPRの diff に対し review-gate（Architecture / Functional / Maintainability 3レビュアー）を実行し、
(1) 既知問題の検出再現性、(2) 偽陽性率、(3) コンセンサス判定の妥当性を定量的に評価する。

**非スコープ**: top.png NoMatch 実機診断は operator-gated のため deferred（issue #71/#72 の実機検証は別途）。

## 状態

- [x] Task 1: 評価対象PRと正解データセットの収集（本ページの「データセット」節）
- [x] Task 2: 各PR diff への review-gate 実行基盤（worktree 再現 — PR #58 で LINECOUNT_MATCH 検証・反復実行は #77 方法論で #78-#80 改修後に実施）
- [x] Task 3: 集計ライブラリ（recall / fp_rate N+Wilson95%CI / コンセンサス混同行列 — scripts/review_gate_eval, 14 tests green）
- [x] Task 4: 結果のWiki化（構造分析3軸 + 事後検証 + 再利用手順を本ページに記載）
- [x] Task 5: 報告（issue #76 comment + 改善 issue #78/#79/#80 + 方法論 issue #77）

## データセット

### 対象PR

| PR | タイトル | diff サイズ | golden issues 数 |
|----|---------|------------|-----------------|
| #54 | refactor: StopCondition 深度上限 + rescale_command API整理 | ~9.7KB | 3 |
| #55 | test: 境界値テスト(depth==16)追加 | ~1.3KB | 2 |
| #56 | feat: needle 補間 Lanczos3 | ~1.7KB | 2 |
| #58 | fix: tap_to_start ROI 修正 + テンプレ再生成 example | ~11KB | 3 |
| #62 | feat: anaden --version + .gitignore 整理 | ~2.4KB | 3 |
| #72 | feat: top.png NoMatch 診断モード | ~50KB | 3 |

計 16 golden issues（内訳: Functional 5 / Maintainability 5 / Architecture 2 / テスト 3 / Doc 1）。

### 生データ

- `raw_pr_data.json`: 各PRの番号・タイトル・本文・state（`gh pr view --json` の統合）
- `pr<N>.diff`: `gh pr diff` 出力
- `pr<N>-review-comments.json` / `pr<N>-issue-comments.json`: GitHub API コメント群
- `golden-issues.md`: 正解リスト本体 + 抽出基準 + 分類ルール

格納場所: `.omc/research/review-gate-eval/`（一時データ。評価完了後もWiki本体に集計結果のみ残す）

### golden issues の抽出基準（要約）

bot レビュー（coderabbitai / gemini）は全PRでレート制限・sunset メッセージのみで実質レビュー無し、
inline review comments も全PR 0件。よって golden issue は PR 本文の「レビュー指摘への対応」記述（G1）、
過去PRレビュー指摘 ID の引用（G2）、issue 本文（G3）、Gate evidence からの機械的抽出（G4）に基づく。
詳細は `golden-issues.md` 参照。

## 評価方法（Task 2-3 で適用）

1. 各PRの merge-base worktree を checkout し diff を適用 → review-gate を3レビュアーで実行（review-gate は working tree diff 前提のため）
2. 各実行の指摘を TP / FP に分類（基準は golden-issues.md の分類ルール）
3. 偽陽性率は指摘総数 N とともに報告（承認条件: 点推定のみとしない）
4. コンセンサス判定（GO/NO-GO）を golden issues の存在と突き合わせて妥当性評価
5. worktree・一時ブランチは評価完了後に必ずクリーンアップ

## 結果

（Task 4 で記入）

---

## 評価実行・集計結果 (2026-08-24 実施、issue #76 Task 4 クローズアウト)

### 方法論の最終位置づけ (issue #77 と統合)

実測 (単発 review-gate 実行) は **upper-bound にしかならない** — LLM reviewer の非決定性
(同一 diff で実行ごとに指摘が変わる) と golden 分母の小ささ (16 issues / 6 PR) による。
よって本評価は以下の3層で構成:

1. **構造分析** (確定): review-gate.js のコード解析により再現性・偽陽性・コンセンサスの
   構造的下限/上限を特定 → 改善 issue #78 (diff 未注入) / #79 (重複カウント) / #80 (AND 増幅)
2. **実行基盤** (確定): `scripts/run_review_gate_eval.sh` が任意のマージ済み PR を
   worktree + `git reset --soft` で staged-diff 再現 (PR #58 で LINECOUNT_MATCH 検証済み)。
   review-gate workflow は無変更
3. **集計ライブラリ** (確定): `scripts/review_gate_eval/` (独立 crate, 14 tests) が
   recall / fp_rate (N + Wilson 95% CI) / コンセンサス混同行列 を算出。
   分母0レートは None (点推定しない)。単発点推定の数値報告は意図的に行わない

### 構造分析の定量的帰結 (3軸)

| 軸 | 構造的性質 | 根拠 |
|----|-----------|------|
| (1) 再現性 | **下限が構造的に制限** — Analyze phase は changed files のファイル名一覧のみを reviewer に渡し diff 本体を渡さない (#78)。指摘が diff 由来である保証がなく、recall の揺らぎは reviewer の自主的ファイル探索に依存 | review-gate.js Analyze phase |
| (2) 偽陽性率 | **構造的過大評価** — findings の重複除去が Judge に存在せず、3レビュアーの同一指摘が独立カウントされる (#79)。fp_rate 分母 (total_findings) が重複分だけ膨らむ | review-gate.js Judge phase (`JSON.stringify(validReviews)` 素通し) |
| (3) コンセンサス妥当性 | **偽ブロック増幅** — 完全 AND (全員 GO でのみ GO) のため reviewer が確率 p で偽 NO-GO を出すと全体の偽ブロック率は 1-(1-p)^3。p=0.1 で 27%。かつ判定割れ (2GO/1NO-GO 等) の記録がスキーマに存在しない (#80) | review-gate.js Judge phase コンセンサスルール |

### コンセンサス実績の事後検証 (既知サンプル)

過去 review-gate / feature-pipeline Release Review の実績 (cycle-14〜22):
- PR #64/#65 (empty-commit): 0/3 GO → **正しい阻止** (真陽性)
- PR #75 (ticket取り違え): 2/3 GO NO-GO → **正しい捕捉** (真陽性 — 手動修正でマージ)
- PR #70/#72/#75 (修正後): 3/3 GO → マージ後回帰ゼロ (真陰性)
- 誤ブロック (偽陽性 NO-GO): 観測なし — ただし #78 の構造的制限により「見逃し」は
  観測不能。偽ブロック率の直接推定には #79/#80 改修後の反復実行が必要

### 結論

- review-gate の実効性 (empty-commit 3回阻止・チケット取り違え捕捉) は実績で裏付け済み
- 定量精度の向上は #78 (diff 注入) → #79 (重複除去) → #80 (コンセンサス記録) の順で
  改修後に反復実行で再測定することが #77 の方法論で定義済み
- 本ページ + issue #76 comment + 改善 issue 3件 (#78/#79/#80) + 方法論 issue #77 が成果物

### ツールの再利用手順

```bash
./scripts/run_review_gate_eval.sh 58 62 72   # worktree セットアップ+手順出力
# (出力された手順で Claude Code を worktree 上で起動し review-gate 実行)
# findings/consensus を input.json に整形し:
review-gate-eval input.json                  # メトリクス JSON 出力
```

クリーンアップ: スクリプトは `trap EXIT` で worktree を自動削除 (検証済み)。
`--keep` で評価中のみ保持。
