# レビュー雛形高速化（Issue #107）— Phase 1 ベースライン記録

対象: claude 系レビューループ（`sir-claude-review-set` / `sip-plan-review-set`）と単発敵対レビュー（`cra-claude-judge`）の構造並列化・差分スコープ化（Phase 2）に対する、変更前ベースラインの記録。

記録日: 2026-07-18（Issue #107 Phase 1）

## 計測方法と制約

- 過去セッションの Workflow 実行記録（journal.jsonl / エージェント transcript の mtime）を走査した。`sir-claude-review-set` の実行記録は 1 件（2026-07-14・Issue #88 セッション・**標準モード**）のみで、敵対モードのクリーンな実測は存在しなかった
- 見つかった標準モード実行はレビュワー r1 エージェントが 06:43 開始 → 09:00 終了（約 2 時間 17 分。API リトライ・キュー待ちを含むためステージ純所要時間としてはノイズが大きい）。**発見フェーズ（レビュワー / Breaker）が長極**であることの傍証にはなるが、定量ベースラインとしては採用しない
- したがって Phase 1 ベースラインは**直列スロット数・ステージ構造の定性比較**で記録し、実ウォールクロック短縮の定量実測（受け入れ基準の「目標 30% 減」）は**次回の本番レビューループ実行（dogfooding）に委譲する**。dogfooding 時は各ステージの `[HH:MM JST]` ログ（Issue #122 以降は `[YYYY-MM-DD HH:MM:SS JST]`）と journal.jsonl からステージ別所要時間を採取し、本ファイルに追記する

## 構造ベースライン（変更前）

敵対モード 1 セット（ラウンド 2 収束の典型ケース）の逐次チェーン:

```
audit → breaker r1 → judges r1(バッチ並列) → fix r1 → breaker r2 → judges r2 → probe-cleanup → 最終QA
```

- **直列スロット数: 8**（audit はループ前に直列 1 スロット）
- 最重量スロットは Breaker（effort max・6〜7 攻撃観点を単独で横断 + 反例テスト作成・実行）。ラウンドごとにフル攻撃面を走査する
- Judge のバッチ並列化（≤4 件/バッチ・`parallel`・effort high）は Issue #88 で導入済み（このスロットは既に「最も遅いバッチ」時間）
- `cra-claude-judge`（単発）: breaker → judge の直列 2 スロット。judge は「バッチ裁定 + Breaker 見落とし探索」を 1 体で兼務（effort max）し、Issue #88 でストール要因と特定された広域探索を含む

## 変更後の構造（Phase 2 実装。2026-07-18）

```
[breaker r1: レンズ S ∥ C ∥ O]（S は監査を内蔵） → judges r1(バッチ並列) → fix r1
  → [breaker r2: レンズ S ∥ C ∥ O・差分スコープ] → judges r2 → probe-cleanup → 最終QA
```

- **直列スロット数: 7**（独立 audit スロットをレンズ S に統合して消去）
- Breaker スロットの所要時間は「全観点の合計」→「最も遅いレンズ（観点 1/3 ずつ）」に変わる
- ラウンド 2+ の Breaker / レビュワーは直前ラウンドの採用修正差分に重点付け（差分スコープ化。ラウンド 1 の包括レビューが recall の backstop）
- `cra-claude-judge`: breaker → [judge バッチ群 ∥ miss-finder] の 2 スロット構造は維持しつつ、第 2 スロットが「バッチ裁定 + 見落とし探索の合計」→「max(最も遅いバッチ, miss-finder)」に変わる。miss-finder は diff スコープで有界化

### 期待される短縮の内訳（定性）

| レバー | 対象 | 期待効果 |
|---|---|---|
| レンズ分割並列化 | 雛形 B / sip の敵対 Breaker（全ラウンド） | 最重量ステージが並列化（効果大） |
| 監査役のレンズ S 統合 | securityAudit 時の初回セット | 直列 1 スロット消去（効果中・条件付き） |
| 差分スコープ化 | ラウンド 2+ の Breaker / レビュワー | 読込・probe 作成の対象縮小（効果大・r2+ のみ） |
| Judge バッチ + miss-finder 分離 | cra の第 2 スロット | 兼務の直列和 → 並列 max（効果中） |

## recall 比較の基準（A/B・dogfooding 用）

- 既知欠陥リスト: 初回 dogfooding 対象の diff に対する変更前雛形の確定指摘（真の欠陥）を基準セットとし、変更後雛形が同一 diff で同じ欠陥を検出することを確認する（Issue #107 受け入れ基準「既知欠陥の欠落なし」）
- 本セッションでは生ベンチマーク（実レビューループの新旧 2 回実行）を行わないため、基準セットは未採取。**dogfooding 初回実行時にここへ記録する**

## Phase 2 dogfooding 実測（2026-07-19）

Phase 1+2（PR #110）導入後、VTO PoC プロジェクト（別リポジトリ）で 2026-07-19 に dogfooding した（13 Workflow・対象リポジトリの Issue 789 / 790 / 791 / 796）。結果、**レビュー実施時間はほぼ変わらなかった**。実行ログの実測診断で、時間の支配要因は雛形の構造ではないと判明した。

### 時間が縮まなかった理由

1. **約 16 分の無応答ストール → 強制打ち切り → 直列リトライが実行時間を支配**
   - 失敗試行の署名は共通: ツール実行直後に次のモデル応答が返らないまま 15.8〜16.0 分沈黙 → ランタイムが打ち切り（記録上は interrupt マーカー）→ 同一呼び出しを最初から再試行
   - 13 Workflow 中 9 件でリトライ発生、2 件は全試行失敗（agent-failed）。sonnet / opus・役割を問わず発生しており、effort やプロンプト起因ではなく**ランタイム / API / ネットワーク層**の問題（社内プロキシによる長考中の無通信ストリーム切断を疑い）

   | 実行 | 呼び出し数 | 試行数（リトライ） | 浪費の目安 |
   |---|---|---|---|
   | 計画レビュー 789（180 分） | 6 | 14（+8） | 約 128 分 ≒ 7 割 |
   | 計画レビュー 791 set1（172 分） | 6 | 11（+5） | 約 80 分 |
   | 計画レビュー 790（169 分） | 6 | 11（+5） | 約 80 分 |
   | 実装フェーズ 789（180 分） | 5 | 10（+5） | 約 80 分 |

2. **実行はすべて標準モード（`-cldrl`）で、Phase 2 の主レバー（敵対 Breaker のレンズ分割）が非発動**
   - 標準モードのレビュワーは（当時）単発 1 体で 9 観点を横断していた
   - 差分スコープ化は有効に機能（ラウンド 1 が 30 分前後に対し、ラウンド 2 以降は 5〜13 分）

3. **収束の長期化 + セット間の人待ち**: 計画レビュー 791 は収束まで 8 ラウンド（ラウンド 7 まで新規指摘が出続けた）。セット間の続行確認待ちは最長 72 分

### 含意

- 速度の残り伸びしろはテンプレ外（ストール対策）にあり、プロンプト・構造の改修では取れない → 精度優先への転換は合理的
- ラウンド 7 まで新規指摘が出続けた実測は、「採用 0 が 1 回」での収束が変動（レビュワーの揺らぎ）でも成立してしまうことの証拠（Issue #111 で dry-twice 収束＝連続 2 クリーンに強化）

### この実測を受けた対応（Issue #111）

方針を速度優先から**精度優先**へ転換し、(1) 標準レビュワーの観点分割並列化（`sir-claude-review-set` / `sip-plan-review-set` を G1/G2/G3 の 3 グループ並列に）、(2) レビュー役のモデル opus 化、(3) dry-twice 収束（連続 2 クリーンラウンド）、(4) 敵対 Judge の effort max 化 を実装した。ストール自体はランタイム / プロキシ層の問題として本リポジトリ外（別トラック）で扱う。

## Phase 3（effort A/B）状況 — 取り下げ（Issue #111）

Issue #107 Phase 3（速度目的の effort A/B）は**取り下げ**た。2026-07-19 dogfooding で時間の支配要因が effort と無相関のランタイムストールと判明し（上記「Phase 2 dogfooding 実測」）、発見側 effort を `max` → `high` に落とす速度最適化は前提が崩れたため。Issue #111 は逆に発見・裁定側を opus 化・Judge effort を max 化した（精度優先）。「ストール率 × recall」測定としての再定義は優先度低（任意）。次回 dogfooding では recall・収束ラウンド数・ストール率を採取して本ファイルへ追記する。

## Issue #111 実使用フィードバックと再バランス（2026-07-20・Issue #113）

Issue #111（PR #112）の精度優先強化を実レビューループで使用した結果、次のフィードバックを得た:

- **以前より実施時間が長くなった**
- **起動するエージェント数が多く、トークン効率が悪い**

### コスト構造の診断

#112 は精度レバーを**全ラウンドに一律適用**していた:

1. 分割並列（標準 G1/G2/G3・敵対 S/C/O）が全ラウンド適用 — 差分スコープの軽量ラウンド 2+（実測 5〜13 分）でも 3 体が同じ context / diff を読み直す。トークン約 3 倍、16 分ストール（上記実測の時間支配要因）への露出も 3 倍
2. dry-twice 確認ラウンドもフル 3 並列 — バックストップ目的に包括ラウンド相当のコストを毎ループ支払う
3. Judge バッチの effort max — ≤4 件/バッチで作業量は有界（#111 自身が「有界化が本質対策で effort は無関係」と記録）で、max の上乗せ根拠が弱い

分割並列の recall 価値は「広い対象を深く見る」包括レビューに集中しており、対象が狭い差分スコープラウンドでは限界効用が小さい。

### 再バランス（Issue #113）

- **分割並列を包括ラウンド（初回セット round 1）限定に**: 差分スコープのラウンド 2+・確認ラウンド・継続セットは単発 1 体（`REVIEWER_ALL` / `LENS_ALL` = 分割定義の aspects 結合。union 不変を構造的に保証）
- **Judge バッチの effort max → high 戻し**（sir / sip / cra。miss-finder は max 維持）
- **維持**: レビュー役の opus・dry-twice 機構・差分スコープ化・レンズ S 監査統合・QA / probe-cleanup の sonnet

効果の見込み（標準・R1 実質 + R2 確認の典型ケース）: レビュー体 6 → 4。8 ラウンド型ロングループではレビュー体 24 → 10。ストール抽選への露出がエージェント数に比例して減る。

### 次回 dogfooding で採取するもの

- ループ全体の所要時間・エージェント数・リトライ（ストール）回数
- recall: 包括ラウンドの指摘の質、単発ラウンド・確認ラウンドでの追加検出有無（分割時代との比較）
- 収束ラウンド数（dry-twice の +1 ラウンドコストの実測）

## Issue #115 diff 正本化 — 計測待ち（2026-07-21 時点で実測値なし）

`sir-claude-review-set`（雛形 B）のレビュー役（レビュワー / Breaker / Judge）が各自で実行していた `git diff origin/<default>...HEAD` + `git status` + `git diff` を廃し、レビュー正本 `{作業Dir}/diff.md` の Read 1 回に置き換えた（生成: セット起動前 = オーケストレーター / ラウンド境界 = fix エージェント。鮮度ガード = 期待スタンプ `diffRound` の一致確認）。

**本 PR には実測値がない**。Issue #115 自身が「エージェント数 × diff 本文のトークンは渡し方を変えても消えない（それを減らすのは #113 のエージェント数削減）／本 Issue で取れるのは重複した git コマンド出力と取得作業のぶん＝中規模」と見積もっており、その見積もりの検証は次回 dogfooding に委ねる。以下は採取項目と方法のプレースホルダで、実測後にこの節へ追記する。

| 計測項目 | 採取方法 |
|---|---|
| レビュー役 1 体あたりの git ツール呼び出し回数（変更前は 3 前後 → 期待 0） | エージェント transcript の tool_use を `git diff` / `git status` で集計。`diff.md` の Read が 1 回入っていることも併せて確認 |
| レビュー役 1 体あたりの入力トークン | Workflow の journal / usage 記録をレビュー役ラベル（`reviewer:` / `breaker:` / `judge:`）で集計し、#113 時点の同種ラウンドと比較 |
| フォールバック発生回数 | レビュー役 transcript に `git diff` / `git status` の tool_use が残っているか（フォールバックの直接の痕跡）と、雛形 B の返却 `diffDegraded`（+ `dev fix r<N>: diff.md の再生成に失敗` ログ）の出現数。`diffRegenerated` は `required` のため、fix が返さずに取りこぼすことはない。レビュー役側の構造化出力に `usedFallback` は持たせていない（全レビュー schema の変更に見合わないため） |
| 鮮度ガードの誤検知 | クリーンラウンド / 確認ラウンドでフォールバックが起きていないこと（スタンプを進めない設計の妥当性確認） |

注意: 変更前後の比較は**同種のラウンド同士**で行う（包括ラウンドは 3 体並列、差分スコープラウンドは単発 1 体で、体数が違うと総トークンが比較できない）。

## Issue #111 Phase C — dogfooding 検証実測（2026-07-23 採取）

対象: VTO PoC プロジェクト（別リポジトリ）の 2026-07-20〜07-23 の実レビューループ 20 Workflow（対象リポジトリの Issue 796 / 797 / 801 / 804 / 808 ほか）。journal.jsonl（試行・結果）とエージェント transcript（開始・終了時刻・役割・モデル）を突合して採取した。版の帰属は実行構造のマーカーで確認した（全ラウンド 3 分割 = #112 / round 1 のみ分割 = #113 / `diff.md` 参照 = #115。07-20〜21 朝 = #112、07-22 以降 = #113 + #115）。

### 構造の動作確認（全項目確認済み）

- 分割並列: 包括ラウンドで 3 体が実並列（例: 計画レビュー 801 の r1 は 3 体同時開始・各 7〜9 分）
- opus 化: レビュー役の transcript メタが全て model=opus（07-19 ベースラインは sonnet）
- dry-twice: クリーンラウンド後に確認ラウンドが走行。計画レビュー 808 は r3 クリーン → **セット境界を跨いで** r4 確認（`cleanStreak` 引き継ぎ）→ 収束
- #113 包括ラウンド限定化: 敵対 804 / 808 で r1 のみレンズ 3 分割、r2+ は単発 1 体（`LENS_ALL`）
- Judge バッチ並列: シナリオ 31 件 → 8 バッチ並列・各 1.7〜4.2 分（804 r1）
- #115 diff 正本: 07-22 夜の sir 敵対（808）で全 Breaker が `diff.md` を Read

### 精度プロキシ（recall の直接測定は不可 — 下記「限界」）

| 指標 | 07-19（sonnet 単発） | 改修後（opus・包括 r1 分割） |
|---|---|---|
| ラウンド 1 の指摘数 | 1〜2 件 | 5〜14 件（801=14、797=12、808=5） |
| 敵対 r1（804） | — | シナリオ 31 → 裁定 21 → 採用 19 |
| editor / fix の不採用 | — | ほぼ 0（0〜1 件/ラウンド） |
| 確認ラウンドの追加検出 | — | 0 件（items=0 が安定。過剰検出の暴走なし） |

- dry-twice のコスト実測: 確認ラウンド 6〜12 分/セット（#113 の単発 1 体化後）
- 収束: 808 標準は r3 クリーン + r4 確認で収束。801 は r9 時点まで採用が継続（789 / 791 / 797 と同じロングループ傾向。レビュー対象規模の要因で雛形起因ではない）

### 時間・ストール

- ストールなし環境（07-22 昼・07-23）: 標準計画レビュー 3 ラウンド 42〜57 分・リトライ 0、敵対 3 ラウンド 93 分（採用 34 件）・リトライ 0。包括 r1 は「1 体 25〜30 分」→「3 体並列で各 7〜9 分」
- ストール嵐（07-20・07-22 夜）は再発: 797 計画レビューは 22 リトライ・失敗試行の合計約 1,400 分（span 737 分・夜間放置）で r8 全滅（agent-failed）。808 敵対（07-22 夜）は失敗試行の合計約 284 分。発生は変動的で、時間帯の一貫したパターンはない
- **新知見: 分割並列はストール嵐下で被害を並列数倍に増幅する**（3 体が同時にストールし各自リトライ。07-20 の #112 期に失敗試行の合計 252〜267 分/実行を観測）。#113 の包括ラウンド限定化はこの露出も r1 のみに削減済み

### #115 採取項目の回収（808 敵対・v117 実行より）

- レビュー役の diff 取得 git 呼び出し: **git diff 0 回**（変更前は 1 体 3 回前後）。Breaker は全員 `diff.md` Read 1 回。git status 0〜2 回は反例テストの変更セット確認用途で diff 取得ではない
- Judge は `diff.md` も git も読まず evidence ファイル照合のみで完結（バッチの有界化と整合する挙動）
- フォールバック（git diff への回帰）: 0 回。鮮度ガード誤検知の痕跡なし（クリーン/確認ラウンド含む）
- 入力トークンは未採取（transcript からの usage 集計を実装していないため。必要になれば同ログから採取可能）

### 限界と残課題

- 真の recall（見逃し率）・指摘の正しさはログから測定できない（ground truth なし・対象 Issue も毎回異なる）。厳密比較は既知欠陥を仕込んだ empirical-prompt-tuning の A/B が唯一の手段（任意・未着手）
- ストール自体はランタイム / ネットワーク層の環境要因で本リポジトリ外（別トラック継続）
- 本節をもって Issue #111 受け入れ基準「次回 dogfooding で recall・収束ラウンド数・ストール率を記録する」を充足

## Issue #122 プロンプト英語化 + 進捗・結果ログ強化（2026-07-24 実装・実測待ち）

構造（レンズ分割・バッチ並列・dry-twice・diff 正本・model / effort 割り当て）は不変。変更は表現と可視化のみ:

- **プロンプト英語化（精度チューニング）**: 4 スキル全雛形（resolve A〜E / sip / cr / cra）の `agent()` プロンプト・スキーマ description を英語化した（指示追従精度の向上狙い）。出力内容・`log()`・カテゴリ enum 値（`真の欠陥` 等）は日本語のまま、プロンプト末尾の共通指示 `TAIL_NOTE` で日本語出力を明示する。トークン影響はおおむね中立（英語はトークン効率が高く、同義のプロンプトでは微減方向）
- **時刻の完全日時化と開始ログ**: `nowJst` を `%H:%M` → `%Y-%m-%d %H:%M:%S` に拡張。オーケストレーター実測の `args.startedAt`（ログ表示専用・プロンプト非埋め込みで resume キャッシュに影響しない）でセット開始を、直近 `nowJst`（`lastJst`）の導出でラウンド開始・judge 起動を `log()` 表示する
- **ラウンド結果ログ**: ラウンド終了時に指摘 / 裁定の内訳（真の欠陥・仕様未定・除外）と各指摘タイトル（≤10 件 + 他 N 件）、fix / plan-editor の採用・不採用内訳（採用 ≤10・不採用 ≤5）を `log()` 出力。ログ増は 1 ラウンドあたり最大 30 行程度（トークンコストは軽微）
- **採取予定（次回 dogfooding）**: 英語化前後の recall プロキシ（ラウンド 1 指摘数・不採用率・確認ラウンド追加検出）を本ファイルの #111 Phase C 実測と比較する。プロンプト言語だけの差なので、乖離が大きければ英語化起因を疑う

## Opus 過剰処理の抑制ノート RESTRAINT_NOTE（2026-07-27 実装・実測待ち）

Opus 化したレビュー役（#111）が過剰処理（サブエージェントの多量起動・冗長な出力）をする傾向への対処。[Prompting Claude Opus 5 ガイド](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) の「Controlling subagent spawning」「Task scope and over-verification」「Written deliverable length」に基づき、4 スキル全雛形の `model: 'opus'` の全 `agent()` プロンプト末尾（`TAIL_NOTE` 直前）に共通の英語抑制ノート `RESTRAINT_NOTE` を追加した（resolve 雛形 A/B/D の 10 役・sip 4 役・cr 1 役・cra 3 役 = 18 箇所）:

- サブエージェント起動・委任の禁止（検証目的含む。自分のツールコールで完結）— ガイド「Do not delegate work you can finish yourself in a handful of tool calls, and do not use subagents to verify or double-check your own work」
- 手順に無い追加検証パス・再チェックの禁止 — Opus 5 は指示なしでも自己検証するため、明示的な検証指示は過剰検証を招く（compound する）
- 依頼スコープの維持 — ガイド「Deliver what was asked, at the scope intended ... stop short of actions that are clearly beyond what was asked」
- 出力・書き出しファイルの長さをタスクに合わせる — ガイド「cover the substance, but do not pad with filler sections, redundant summaries, or boilerplate」（逐語採用）

構造（レンズ分割・バッチ並列・dry-twice・diff 正本・model / effort 割り当て）は不変。sonnet 役（QA・probe-cleanup・雛形 C の監査役 / Breaker）には付けない。プロンプト文言が変わるため、旧 run への `resumeFromRunId` は該当 `agent()` からキャッシュ不一致で再実行になる（新規セットから普通に有効）。

- **採取予定（次回 dogfooding）**: レビュー役 transcript のサブエージェント（Agent/Task）起動回数・出力トークン・所要時間を #113 / #122 実測と比較する。recall プロキシ（ラウンド 1 指摘数・不採用率）の劣化がないことも確認する
- **次の候補レバー（未実施）**: ガイドは「レビュー精度は低 effort でも維持され、effort が主なコスト・時間レバー」と明言しており、レビュー役の `effort: 'max'` → `'high'` 降格が有望。#111/#113 の実測判断に関わるため、本変更（プロンプトのみ）の実測を見てから別途判断する（→ Issue #134 で実施）

## Issue #134 収束の重大度フロア + 軽微指摘フィルタ + 発見役 effort high（2026-08-02 実装）

### 実測診断（VTO PoC・2026-07-27〜08-02 の実行ログ 20+ Workflow を走査）

時間の支配要因が「1 ラウンドの長さ」から「収束しないこと」へ移っていることを確認した。#113/#115 後の 1 ラウンドは標準 15〜35 分・敵対 35〜45 分まで縮んでいるが、ラウンド数が 6〜18 回続く:

| Issue | モード | 総ラウンド | 総時間（セット合計） | 採用率 |
|---|---|---|---|---|
| 746 | 敵対 | 18（6 セット） | 約 854 分・約 22M トークン | ほぼ 100%（不採用 0 が継続） |
| 890 | 標準 | 12 | 約 367 分 | ほぼ 100% |
| 886 | 敵対 | 9+ | 約 338 分+ | 同上 |
| 914 | 標準 | 6+ | セット 2 のみで 53 分 | 100% |

非収束の機構（ログで確認した 3 点）:

1. **Low 指摘が収束判定を無限リセット**: ラウンド 4 以降の指摘は大半が Low/Medium の細部（実例: テスト関数名未指定・既存テストの改名指示なし・`true`/`false` の Python 出力表記・docstring 文言）。1 件でも採用されると cleanStreak が 0 に戻り、フルラウンド + 確認ラウンドがもう 1 周走る（Low 1 件 ≒ +30〜90 分）
2. **fix / plan-editor がほぼ 100% 採用**: 全ラウンドで不採用 0 が常態。採用バーが機能していない
3. **差分スコープの自己増殖チェーン**: 前ラウンドの追記文への「さらなる詳細要求」が量産される（746 の r14 は指摘 8 件中 5 件が [R13] 追記文への攻撃。修正のたびに計画が太り、太った分が次の攻撃面になる）

ストール（約 16 分無応答）は 07-22 以降ほぼ観測されず、今回の支配要因ではない（環境要因として別トラック継続）。

### 実装（sir 雛形 B ↔ sip の構造同期。cr / cra は単発でループ収束を持たないため適用外）

1. **P1 収束の重大度フロア**: クリーン判定を「High/Medium の採用 0」に変更（`FIX_SCHEMA.adopted[].severity` の echo で判定・`records[].adoptedMajor` 保持。Low のみの採用は反映しつつクリーン扱い）
2. **P2 軽微指摘フィルタ**: レビュワー / Breaker / Judge に「実装の挙動・契約・設計判断を変えない細部（命名・文言・列挙完全性）は items にせず 低優先度」を明示（列挙の完全性が Issue の成果物そのもののドキュメント改訂系 Issue は除外条項あり）
3. **P3 Low 採用規律**: resolve = 局所・無リスクの場合のみ最小修正で採用 / plan = 原則不採用（コードの Low 修正は安価・回帰テストに守られるが、計画の Low 反映は計画を太らせ次の攻撃面になるための意図的非対称）
4. **P4 差分スコープの詳細要求禁止**: 前ラウンド採用修正の追記への「さらなる詳細・強化要求」を指摘としない（事実誤り・矛盾・実欠陥のみ）
5. **P5 発見役 effort max → high**: レビュワー / Breaker を high に降格（上記「次の候補レバー」の実施。Judge は high 既定・fix / plan-editor は編集役のため max 維持）

### 期待効果と品質リスク

- High/Medium の検出力は不変（観点 union・分割構造・dry-twice・差分スコープの構造は一切変更なし）。削るのは「Low 指摘による収束リセット」と発見側の effort のみ
- Issue 914/890 型（ラウンド 4+ が Low/Medium 細部のみ）は収束ラウンド数が半分以下になる見込み。746 型の [R13]/[R14] 連鎖は P4 が直接遮断する

### 採取予定（次回 dogfooding）

- 収束ラウンド数・総時間・総トークン（本節の表と同一 Issue 規模で比較）
- plan-editor / fix の不採用率（0% 常態からの変化。P3 の効き目）
- Low 指摘の dismissed への移動率（P2 がレビュワー段階で効いているか、Judge 段階まで漏れるか）
- effort high 化後のラウンド 1 指摘数・確認ラウンド追加検出（#111 Phase C の recall プロキシと比較。劣化があれば P5 のみ切り戻し可能 — P1〜P4 とは独立したレバー）

## Issue #142 レビュー役のモデル再配分 — 包括ラウンドのみ opus・以降は Sonnet 5.5（2026-09-29 実装・実測待ち）

### 根拠（Sonnet 5.5 公式ガイド https://claude.dev/blog/building-with-claude-sonnet-5-5/ ）

- モデル選定表: "Well-defined agent tasks you run repeatedly: investigation, review, drafting" と「要件との照合（verifying against requirements）」は Sonnet 5.5、"Complex work requiring careful judgment, including long-horizon agentic coding" は Opus 5.5。"Sonnet 5.5 fits best when the task has a clear spec and a way to check the result."
- 単価は Opus 5.5 の半額（入力 $2 / 出力 $10 per MTok）。ブログの「30% 高速・最大 30% 安価」は **Sonnet 5 比**で、Opus 比の速度は明記がない
- effort は再較正済み（旧設定は引き継がれない）。"Use `xhigh` or `max` only where your evals show a quality gain."
- Claude Code v2.1.284 以降で `sonnet` エイリアスが Sonnet 5.5 に解決される（実装時点のホストは v2.1.280 で、直近 7 日の transcript の sonnet 呼び出しはすべて `claude-sonnet-5`）

### 変更（sir 雛形 B ↔ sip の構造同期 + sir 雛形 C）

| 役割 | 変更前 | 変更後 |
|---|---|---|
| 包括ラウンド（初回セット round 1）のレビュワー G1/G2/G3・Breaker S/C/O・その Judge バッチ | opus / high | opus / high（維持） |
| 差分スコープのラウンド 2+・確認ラウンド・継続セットの単発レビュワー / 単発 Breaker・その Judge バッチ | opus / high | sonnet / high |
| 雛形 C（codex 敵対）のセキュリティ監査役・Breaker | sonnet / max | sonnet / high |

- 実装は `const reviewModel = comprehensive ? 'opus' : 'sonnet'`（#113 の包括ラウンド判定に追従。新しい分岐軸は増やさない）
- Judge を全ラウンド sonnet にしなかった理由: Judge が `dismissed` にした反例は fix / plan-editor に届かないため、sonnet Judge の誤棄却は無音の recall 損失になる（opus の fix は「採りすぎ」は止められるが「捨てすぎ」は取り戻せない）。反例が集中する包括ラウンド（例: 804 r1 = 31 件・8 バッチ）の裁定は opus を維持した
- 対象外: cr / cra（単発の包括レビューのみで反復ラウンドを持たない）、memory-dream の claude 系レビュワー（sonnet / max のまま。CLI 更新で Sonnet 5.5 の max になる点は別途判断）

### 事前の限界認識

- #111 Phase C の「ラウンド 1 指摘数 1〜2 件（sonnet 単発）→ 5〜14 件（opus・分割）」はモデルと分割並列の効果が交絡しており、しかも Sonnet 5 以前の値のため、Sonnet 5.5 の recall を占う根拠にならない
- #134 の診断どおり時間の支配要因はラウンド数で、モデル変更で縮むのは 1 ラウンドあたりのコストだけ（非収束は解消しない）。モデルが変わると見落とす箇所も変わるため、確認ラウンドの追加検出が増える可能性がある

### 採取予定（次回 dogfooding。CLI v2.1.284 以上で実施すること）

- 収束ラウンド数・総時間・総トークン（#134 節の表と同一 Issue 規模で比較）
- ラウンド 2+ / 確認ラウンドの 1 ラウンドあたり所要時間とトークン（opus 時代の同種ラウンドと比較）
- 確認ラウンドの追加検出数（#111 Phase C では 0 件が安定。増えれば sonnet の見落とし分布の差を疑う）
- fix / plan-editor の不採用率（sonnet の指摘品質の低下が不採用増として現れるか）
- Judge（ラウンド 2+）の dismissed 率（誤棄却の兆候。包括ラウンドの opus Judge と比較）
- transcript のモデルメタが round 1 = opus 系・round 2+ = `claude-sonnet-5-5` になっていること（CLI 未更新で Sonnet 5 のまま走っていないかの確認）
- 劣化が見られた場合の切り戻しは `reviewModel` を `'opus'` 固定に戻すだけ（雛形 C の effort とは独立したレバー）

## 役割別モデル配分 — 設計・指示 = Opus / 実装 = Sonnet / 監視・レビュー = Fable（2026-10-02 実装・2026-10-13 に下記「Opus 統一」で置き換え。採取は未実施のまま失効）

グローバル CLAUDE.md「Claude モデルの役割分担」に合わせ、レビュー役・独立 QA・監査を Fable、開発者を Sonnet に固定した。判断の詳細は `docs/implementation-notes/2026-10-02-model-role-assignment.md`。Issue #142 の配分は、上記の採取を行う前に置き換わった（#142 節の採取項目は未実施のまま失効）。

### 変更（sir 雛形 A〜E ↔ sip）

| 役割 | 変更前 | 変更後 |
|---|---|---|
| claude 系レビュワー・Breaker・Judge バッチ | 包括ラウンド opus / high、以降 sonnet / high | 全ラウンド fable / high（`const reviewModel = 'fable'`） |
| 雛形 C の監査役・Breaker | sonnet / high | fable / high |
| 独立 QA（`qa:*`・雛形 E） | sonnet / high | fable / high |
| 設計整合レビュー（`architect:review`） | opus / max | fable / max |
| 開発者（`dev:*`・雛形 D。probe-cleanup を除く） | opus / max | sonnet / high |
| 設計役（`architect:design`）・plan-editor | opus / max | 変更なし |

抑制ノート（`RESTRAINT_NOTE`）は probe-cleanup を除く全 `agent()` に付けた（QA と雛形 C に追加）。

### 確認済みと未確認

- Agent ツールの `model: "fable"` は Claude Code v2.1.284 で `claude-fable-5-1` に解決される（transcript のモデルメタで確認）
- Workflow `agent()` の `model: 'fable'` は未実測。次回の dogfooding で、transcript のモデルメタがレビュー役・QA = `claude-fable-*`、開発者 = `claude-sonnet-5-5` になっていることを最初に確認する

### 採取予定（次回 dogfooding）

- 収束ラウンド数・総時間・総トークン（#134 節の表と同一 Issue 規模で比較。Fable は最上位のため 1 ラウンドあたりのコスト増を見る）
- 確認ラウンドの追加検出数と Judge の dismissed 率（opus / sonnet 時代と比較）
- Breaker（特にレンズ S・雛形 C の監査役）の拒否・中断の有無（`breakerDegraded` / `auditFailed` / agent-failed の発生率。Fable はデュアルユース向けの追加安全策を持つ）
- 開発者（sonnet / high）の QA 不合格率・QA 修正回数と、fix の不採用率（標準モードは Judge 段がなく、開発者が採用判定を担う）
- 劣化が見られた場合の切り戻しは、レビュー役は `reviewModel` の 1 行、QA・開発者は各 `agent()` の `model` / `effort`

### 追記（2026-10-09）: 作者のマシンでは上記の配分が効かない

トークン使用量が多かったため、作者のグローバル設定を「通常 = sonnet・advisor = opus・サブエージェント = haiku」に変更し、`env` に `CLAUDE_CODE_SUBAGENT_MODEL=haiku` と `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` を設定した。FORCE を設定すると Agent ツール・Workflow `agent()` の `model` 指定とカスタム agent 定義の `model` がすべて無視される（CLI v2.1.294 のバイナリで確認）ため、作者のマシンで `smart-issue-plan` / `smart-issue-resolve` を実行すると、上記の fable 配分の採取はできない（全役割が Haiku 4.5 で動く）。

- スキルの既定配分（上表）は変えていない。配布物として FORCE を設定していない環境では、そのまま動く
- 上記の採取を行うには、`CLAUDE_CODE_SUBAGENT_MODEL_FORCE` を外した状態で新しいセッションを始める
- FORCE 下で Haiku に `effort` 指定が渡ったときの挙動は未実測（CLI は Haiku を effort 非対応として扱う）。作者のマシンで初めて実行するときに、エラーにならず無視されるかを確認する

## 役割別モデル配分 — オーケストレーター・設計・監視・レビュー = Opus / 通常作業 = Sonnet / 後始末 = Haiku（2026-10-13 実装・実測待ち）

グローバル CLAUDE.md の構成（通常 = sonnet・advisor = opus・サブエージェント = haiku）に合わせ、監視・レビュー役を Fable から Opus に戻し、機械的な後始末（probe-cleanup）だけを Haiku にした。判断の詳細は `docs/implementation-notes/2026-10-13-model-role-opus-sonnet-haiku.md`。上の Fable 配分は、採取を行う前に置き換わった（Fable 節の採取項目は未実施のまま失効）。

### 変更（sir 雛形 A〜E ↔ sip）

| 役割 | 変更前 | 変更後 |
|---|---|---|
| claude 系レビュワー・Breaker・Judge バッチ | 全ラウンド fable / high | 全ラウンド opus / high（`const reviewModel = 'opus'`） |
| 雛形 C の監査役・Breaker | fable / high | opus / high |
| 独立 QA（`qa:*`・雛形 E） | fable / high | opus / high |
| 設計整合レビュー（`architect:review`） | fable / max | opus / max |
| probe-cleanup | sonnet / low | haiku（`effort` は指定しない） |
| 開発者（`dev:*`）・設計役・plan-editor | sonnet / high、opus / max | 変更なし |

### 未確認

- Workflow `agent()` の `model: 'haiku'` と、`effort` を省略した場合の挙動は未実測。作者のマシンは `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` により全役割が Haiku で動くため、この配分は作者のマシンでは検証できない
- 検証するには FORCE を外した状態で新しいセッションを始め、transcript のモデルメタが レビュー役・QA = `claude-opus-*`、開発者 = `claude-sonnet-5-5`、probe-cleanup = `claude-haiku-*` になっていることを確認する

### 採取予定（FORCE を外した dogfooding）

- 収束ラウンド数・総時間・総トークン（#134 節の表と同一 Issue 規模で比較）
- 確認ラウンドの追加検出数と Judge の dismissed 率（#134 時点の opus 構成と比較）
- 開発者（sonnet / high）の QA 不合格率・QA 修正回数と、fix の不採用率（QA が sonnet → opus になったため、#134 時点との差も見る）
- 劣化が見られた場合の切り戻しは、レビュー役は `reviewModel` の 1 行、QA・probe-cleanup は各 `agent()` の `model` / `effort`

## Issue #157 延長採用の根拠限定（段階 2。実装済み・実測待ち）

### 動機

#134 の重大度フロアでも、「Medium」は読解だけの指摘を含み、採用されるたびに `cleanStreak` が 0 に戻る。再現した失敗やシナリオ違反のような「動かぬ根拠」を持つ指摘だけがループを延長し、それ以外は修正・テストはするが収束をリセットしない形に絞る。

### 規則（before / after）

| | before（#134） | after（#157） |
|---|---|---|
| クリーン判定 | 指摘 0 / 真の欠陥 0 / High・Medium の採用 0 | 指摘 0 / 真の欠陥 0 / 延長採用 0 |
| 延長採用 | High・Medium の採用 | High の採用（anchor 不問）、または実効 anchor が `exec` / `scenario` の Medium の採用 |
| 収束リセットしない採用 | Low | Low、実効 anchor が `none` の Medium |
| 変えない | dry-twice（連続 2 クリーン）・確認ラウンド・差分スコープ・観点・4 分類 | 同左 |

実効 anchor は resolve が `exec` はそのまま、`scenario` は `args.scenarioIds` に `scenarioId` がある場合だけ `scenario`、それ以外は `none`。sip は `scenario` だけを有効とする（`exec` が届いても `none`）。

### anchor の付け方（モード別）

- resolve・敵対: Breaker の `verified: fail`（evidence に probe テストの失敗出力）を Judge が `exec` に引き継ぐ。失敗出力が無ければ `none`、`UNVERIFIED` は `exec` にしない。シナリオ違反と判断した反例は `scenario`
- resolve・標準: レビュワーが自分で付ける。ファイルを書かない既存テスト・コマンドの実行（実行前後の作業ツリー指紋が一致することが条件）で再現できた指摘だけ `exec`。プローブテストの作成は Breaker だけ
- sip（標準・敵対とも）: `exec` は無い。`scenario` は (a) 計画の手順が特定のシナリオ ID を満たせない、(b) 受け入れ基準・分岐条件に対応するシナリオが欠けている / 矛盾している、の場合に限る。plan-editor が成り立たない `scenario` を `none` に下げる

### 採取項目（次回 dogfooding）

- ラウンド数・総時間・総トークン（#134 節の表と同一 Issue 規模で比較）
- `records[].adoptedByAnchor`（`exec` / `scenario` / `none` ごとの採用件数）と `adoptedBlocking`
- 旧規則（`adoptedMajor`）なら非クリーンだったラウンドの数（ラウンド終了ログの「旧規則なら非クリーン」。段階 2 の効果を測る主指標）
- `scenarioUnmatched`（`scenario` を付けたが `scenarioIds` と照合できなかった採用の件数。開発者の写し漏れ・ID の誤記の頻度）
- レビュワーの再現実行による作業ツリーの変化（指紋不一致）の頻度（`records[].worktreeChanged` と返却の `worktreeDirty`。他グループの並列実行による誤検知の有無も見る）と、ラウンドの所要時間の増分（再現実行は 1 指摘につき最小のテスト 1 回・~3 分に制限）
- 標準モードの `exec` 付与率と、確認ラウンドで追加検出された指摘の anchor（延長不足の兆候）
- 収束ラウンド（2 回目のクリーン）で採用された `anchor: none` の Medium の件数（収束ラウンドの `records[]` の `adoptedMajor − adoptedBlocking`。High は常に延長採用なので、この差が延長採用にならなかった Medium の件数になる。既知の制約: この修正はどのレビューラウンドも通らず、最終 QA〔テストと受け入れ基準〕だけを経てマージされる。#134 では Low の局所修正に限られていた。件数が多い、またはこの修正由来の回帰が見つかった場合は、確認ラウンドの fix に Low と同じ「局所・無リスクのときだけ最小修正」の規律を足すことを検討する）

### 段階 3 の判断

段階 3（計画レビューの縮小など）に進むかは、上の実測を見て判断する。特に「旧規則なら非クリーン」のラウンドが多く、かつ確認ラウンド以降で `anchor: none` の Medium を見逃した形跡が無ければ、絞り込みが効いていると読める。

## Opus 5.6 向けの見直し — opus 役の effort を medium から測り直す（2026-12-22 実装・実測待ち）

resolve / sip の opus 役の effort をすべて `medium` にした。`medium` は Opus 5.6 の既定値で、最適と確かめた値ではなく測定の開始値（実測はまだ無い）。同じ変更で、テスト回数の上限・無人実行の明示・「確認できなかったこと」の返却をプロンプトに足した。根拠にした記事と判断の詳細は `docs/implementation-notes/2026-12-22-opus-5-6-prompt-alignment.md`。

### 変更（effort）

| 役割（`agent()` の label） | 変更前 | 変更後 |
|---|---|---|
| 設計役（`architect:design`）・設計整合レビュー（`architect:review`） | opus / max | opus / medium |
| plan-editor（sip の `plan-editor:r*`） | opus / max | opus / medium |
| claude 系レビュワー・Breaker・Judge バッチ（resolve 雛形 B・sip） | opus / high | opus / medium |
| 独立 QA（`qa:*`。雛形 A・B・E） | opus / high | opus / medium |
| 雛形 C の監査役（`security:audit`）・Breaker | opus / high | opus / medium |
| 開発者（`dev:*`） | sonnet / high | 変更なし（未測定のまま据え置き） |
| probe-cleanup | haiku（`effort` 指定なし） | 変更なし |

変更前の値は、前の世代のモデルで決めたか、モデルを変えたときに据え置いたもの（Judge バッチ high = #113、発見役 high = #134、plan-editor max = #134 で維持、設計役・設計整合レビュー max = 役割別モデル配分の 2 節でも据え置き。独立 QA の high と雛形 C の high〔#142〕は Sonnet 役だったときの値で、Fable・Opus へ変えたときも据え置いた）。effort のレベルは同じ名前でもモデルごとに思考量が違うので、Opus 5.6 へ持ち越す根拠にならない。上の過去の節に残る effort の値は当時の記録で、現行値はこの表。

開発者の sonnet / high も Sonnet 5.5 のときに決めた値で、`sonnet` の解決先が変わった環境では未測定。今回の依頼の対象が Opus 5.6 なので値は変えていない。`code-reviewer` / `code-reviewer-adversarial` も変えておらず（レビュー役・Breaker・miss-finder = max、cra の Judge バッチ = high）、同じ役でも resolve / sip と値が分かれている。

### 変更（プロンプト。所要時間・収束に効きうるもの）

- `TEST_NOTE`（resolve のテストを実行する役）: テストは 1 回実行し、コードを変えたときだけ再実行する。context.md（受け入れ基準・シナリオ・テスト方針・追加指示）が求める場合を除き、ベンチマークと新旧比較をしない。再現しにくい失敗と危険な変更は例外（確認はローカル・テスト環境の中で行う）
- `UNATTENDED_NOTE`（resolve / sip の全役。probe-cleanup を除く）: 実行中は誰も質問に答えないので、尋ねず・待たずに役割を終える
- 独立 QA: 自分で観測できない受け入れ基準を推測で合格にせず、不合格にして `openPoints`（必須フィールド）で返す。範囲外で気づいた作業は `outOfScope` で返す。合格条件にテスト方針の lint / 型チェックを含め（これまでは QA が実行するのに、合否での扱いが書かれていなかった）、変更前からの失敗（テスト・lint / 型チェック）は、不合格のまま `issues` ではなく `openPoints` で返す
- 開発者（雛形 A）: 実装前のベースラインで、テストに加えてテスト方針の lint / 型チェックも 1 回実行し、既存の失敗をすぐ `impl-notes.md` に記録する（下の `testsPassed` が「変更前からの失敗」を見分ける根拠になる）
- 修正役（開発者の fix・plan-editor）: 指摘の根拠を現在のコード・計画で確かめてから採否を決める。採用した指摘が求める箇所と、それに合わせる必要がある箇所（呼び出し元・テスト。計画では修正と矛盾する記述）だけを変える
- 修正役の `testsPassed`: 今回の変更が壊したテスト・lint / 型チェックだけで判定し、変更前からの失敗（`impl-notes.md` に記録があるもの）では false にしない（レビューループが `tests-failing` で止まる場面が減る。最終 QA は不合格のまま `openPoints` で返す）
- 雛形 A: 開発者が却下した QA 指摘（`qaRejected`）を以降の再検証 QA に渡し、`qa-failed` の返却にも入れる（後の修正ラウンドで採用された指摘は外す）
- Judge: 「~3 分」は 1 回の探索の目安であってバッチ全体の制限時間ではない、と書き直した（バッチ内の全件を裁定させる）。プロジェクト固有基準に依拠する反例 / 攻撃シナリオでは、その基準の出典ファイルも開く
- context.md の「追加指示」: `-p` の指示と、資料の食い違い・仕様未定について確定した内容は、ほかの節と食い違うときに優先する（resolve の QA は手順 1 でも同じ指示を受ける）

### 採取予定（次回 dogfooding）

- transcript のモデルメタ（opus 役が Opus 5.6 で動いていること。開発者の `sonnet` の解決先も記録する）
- 収束ラウンド数・総時間・総トークン（#134 節・#157 節と同じ Issue 規模で比較）
- 包括ラウンドの指摘数と、確認ラウンドで追加検出された指摘の数（発見役の取りこぼしの兆候）
- Judge の dismissed 率、fix / plan-editor の不採用率（裁定と指摘の精度の代理指標）
- 設計整合レビューの指摘数、QA 不合格率・QA 修正回数、`qaRejected` の件数、`tests-failing` で止まった回数
- QA の `openPoints` の件数と、`openPoints` だけで不合格になった回数（自動コミットが止まる頻度）。そのうち、変更前からの lint / 型チェックの失敗だけが理由だった回数（合格条件に含めた影響）
- plan-editor の `records[].notes` の件数（要件が決めていない点を自分で決めた回数）
- 開発者・QA が同じテストを再実行した回数（`TEST_NOTE` が効いているか）と、質問・許可待ちで止まった `agent()` の有無（`UNATTENDED_NOTE` が効いているか）
- `RESTRAINT_NOTE` が Opus 5.6 でも要るか（上の「Opus 過剰処理の抑制ノート」節の採取項目を Opus 5.6 で取り、外すかどうかはその結果で決める。今回は文面を変えていない）
- Breaker（特にレンズ S・雛形 C の監査役）の拒否・中断の有無（`breakerDegraded` / `auditFailed` / agent-failed の発生率。Opus 5.6 の安全分類器は cyber を対象に含む〔`claude-api` スキル同梱の移行ガイドの記載〕）

### 切り戻し

- 劣化が見えた役だけ、その `agent()` の `effort` を 1 段上げて測り直し、結果をこの台帳に書く。役ごとに独立したレバーで、`reviewModel` とも独立
- `TEST_NOTE` / `UNATTENDED_NOTE` は、該当プロンプトから参照を外せば元の挙動に戻る（定義数と適用数の数え方は CLAUDE.md「スキル改修時の注意」）
- プロンプト文言と `effort` を変えたため、この変更より前に始めた run への `resumeFromRunId` は、最初の `agent()` からキャッシュが一致せず再実行になる（新しい run では普通に有効）

### 追記（2026-12-22）: 記述の食い違いの修正と、プロンプトの小さな変更

この台帳の過去の節は当時の記録なので書き換えていない。次の 2 点は現在の状態と違う。

- Haiku の effort: 上の節の「CLI は Haiku を effort 非対応として扱う」は当時の記述。probe-cleanup に `effort` を指定しないのは、機械的な作業だから
- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`: 「作者のマシンは全役割が Haiku で動く」は当時の設定。現在の作者の設定は FORCE を外している

同じ日の変更で、次のプロンプトも変えた（実モデルでの挙動は未検証）。resolve の雛形 A・C・E と probe-cleanup の diff 取得を `git diff HEAD` にした。雛形 B・E の QA に、実行したコマンドを `executed` に入れる指示を足した。雛形 C の Breaker に軽微指摘フィルタを足した。resolve / sip の全役の禁止事項を「コミットも push もしない」に揃えた。Codex への依頼テンプレートは、受け入れ基準を逐語で渡し、確定済みの追加指示の欄を持つようにした。
