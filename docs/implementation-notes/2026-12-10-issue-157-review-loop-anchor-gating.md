# 実装ノート: Issue #157 レビューループの延長採用を根拠の種類で限定（段階 2）

## 変更ファイル

- `skills/smart-issue-resolve/references/agent-orchestration.md`（雛形 B と周辺の説明・同期ノート・完了報告の節だけ。雛形 A / C / D / E のブロックは変更なし）
- `skills/smart-issue-plan/references/agent-orchestration.md`（`sip-plan-review-set`）
- `skills/smart-issue-resolve/SKILL.md` / `README.md`、`skills/smart-issue-plan/SKILL.md` / `README.md`
- `CLAUDE.md`（同期マスターと台帳の経緯）、`docs/empirical-tuning/review-loop-speedup.md`（段階 2 の節）

## 自分で判断した事項

- 設計の「未確定事項」はすべて既定どおりにした。
  - レビュー済み表記: claude 系を「最終ラウンド延長採用 0 件」に置き換え、resolve はシナリオがあるとき `, シナリオ n/m 合格` を付ける。両 SKILL.md の表記一覧の直前に「延長採用」の定義を 1 行置いた。codex 系と打ち切り時の表記は変えていない
  - records の追加フィールド名は `adoptedBlocking`・`adoptedByAnchor`・`scenarioUnmatched`
  - sip で受け入れ基準を指す `scenarioId` は `AC3` の書式（情報のみで照合しない）
  - 打ち切り時の n/m は付けない（打ち切り時の最終 QA は雛形 E で変更禁止のため）
- `anchor` は `FINDINGS_SCHEMA.items[]` と `FIX_SCHEMA.adopted[]` の required にした。欠けると延長採用の判定が黙って none 扱いになるため、スキーマで強制した。
- `exec` と `scenario` の両方に当てはまるときは `exec` を付ける指示にした（`args.scenarioIds` との照合に依存しない方を優先）。
- レビュー役のプロンプトには、anchor がループの延長に効くことを書いていない（付け方が誘導されるのを避ける）。
- 標準モードのレビュワーの再現実行は、番号付きの `## Reproduction (optional step)` にした（`RESTRAINT_NOTE` の「手順外の検証禁止」と衝突しないため）。実行前後に作業ツリー指紋（`git status --porcelain --untracked-files=all`・`git diff HEAD | git hash-object --stdin`・`git ls-files -o --exclude-standard | git hash-object --stdin-paths` の 3 要素）を取り、どれかが変わったら `exec` を付けない。自分では削除・復元しない。
- 実行ログの採用行は、実効 anchor（照合後）を表示する（`- 採用: [Medium・none] ...`）。指摘一覧は raw の anchor を表示する。両者を並べると `scenarioUnmatched` の発生が読み取れる。
- クリーン経路（指摘 0 / 真の欠陥 0）の record にも `tallyAdopted([])` を展開した（`records[]` の形を全ラウンドで揃えるため）。
- セット開始ログに `シナリオ ID N件` を足した（オーケストレーターが `scenarioIds` を渡し忘れたときに気付けるように）。
- README は独立した項目を足さず、既存の claude 系の項目へ追記した（段落が重複するのを避けるため）。

## トレードオフ

- 採用: 判定と集計を `args` だけに依存する純関数にした。却下: ループ内にインライン展開する案。理由は、使い捨てのハーネスから直接 assert できるため。
- 採用: sip は ID の機械的照合をしない代わりに、plan-editor が成り立たない `scenario` を `none` に下げる。却下: sip でも ID 一覧を渡す案。理由は、Issue が plan-editor の判断に任せる範囲と明記しているため。

## 検証

- 構文チェック（CLAUDE.md の手順）: resolve 5 ブロック・sip 1 ブロックすべて OK
- 判定ロジック（使い捨ての node ハーネス。リポジトリには残していない）:
  - 純関数: resolve（High none / Medium exec / Medium scenario ID 一致・前後空白つき・不一致・ID なし / Medium none・anchor なし / Low exec・scenario）、`scenarioIds` が `[]`・未指定、sip（scenario は ID 不問で有効・exec は none 扱い）
  - 通し実行（`agent` / `parallel` / `log` をスタブ）: 標準で Medium none → クリーン（「旧規則なら非クリーン」ログ）→ r2 で収束 / Medium exec → 非クリーン / Medium scenario は `['S1','S2']` で非クリーン・`[]` でクリーン（`scenarioUnmatched` 1）/ Low → クリーン / High → 非クリーン / 敵対で Breaker の `verified: fail` と evidence が Judge のプロンプトに、Judge の `anchor: exec` が fix のプロンプトに届く / `scenarioTally` が 2/3、FinalQA が無いと null、total 0 ではログに出ない / sip の同等ケース
- 不変の確認: resolve の雛形 A / C / D / E のブロックが origin/main とバイト一致、両ファイルで `LENSES`・`REVIEWER_GROUPS`・Judge の `## Adjudication task`〜`## Scoped verification`・「4 点」基準の行が一致、`skills/code-reviewer` / `skills/code-reviewer-adversarial` / 両 `assets/` に差分なし、js ブロックに `Date.now` / `Math.random` / 引数なし `new Date()` なし、`RESTRAINT_NOTE` → `TAIL_NOTE` の並びの出現数が origin/main と同数（resolve 15・sip 4）
- SKILL.md の行数: resolve 408・plan 358（500 以下）

## ユーザーが把握すべきこと

- Judge と開発者が実際に `exec` / `scenarioId` を運ぶか（受け入れ基準 3 の終端）は、プロンプトへの追従に依存する。スクリプト側の経路（スキーマ・判定・集計）はスタブで確認したが、実際のモデルの挙動は未実測。次の dogfooding で `adoptedByAnchor` と `scenarioUnmatched` を見る。
- レビュワーの読み取り再現実行は、gitignore されたキャッシュへの書き込みと外部副作用を検出できない（作業ツリー指紋に出ない。未追跡ファイルの内容・未追跡ディレクトリ内の新規ファイルは指紋に含めた）。書き込みを伴うフラグ・ツールの禁止が主な防御で、削除されない成果物は収束後のコミット前の `git status` 確認で拾う。
- 実行中の run を移行時に `resumeFromRunId` で再開すると、プロンプトが変わった `agent()` はキャッシュ不一致で再実行される。
