# Global Rules

## Language
- 思考は英語、ユーザーとの対話・出力は日本語で行う（コード・コマンド・技術用語はそのままでよい）

## 読み込まれる規約
- `~/.claude/rules/` 配下（`claude-behavior-guidelines.md` = Claude 標準のふるまい、`fable-engineering-judgment.md` = 判断・検証・報告の規律）はモデルを問わず全セッションで自動で読み込まれる。最終的な指針として守る
- Stop hook `~/.claude/hooks/verify-before-claim.sh` が「コード編集後、検証の実行記録なしに完了を主張する」ターンを差し戻す。差し戻されたら検証を実行するか「未検証」と明記して報告し直す
- 思考深度は settings.json の `effortLevel` で制御する（値は `jq -r .effortLevel ~/.claude/settings.json` で確認。ここに値を書かない）。現行モデルは adaptive reasoning のため `MAX_THINKING_TOKENS` は効かない

@~/.claude/private/zozo-security.md

## Time Display
- 現在時刻を出力する前に `TZ=Asia/Tokyo date '+%Y-%m-%d %H:%M'` を実行し、その出力を使う。モデルは現在時刻を知り得ないため、記憶・推測・直前のメッセージから時刻を書かない
- 環境コンテキストの `Today's date` は日付のみ。時刻の根拠にしない。日付境界が問題になる場面では `date` を実行し直す
- 日時は JST（UTC+9、サマータイムなし）で表示する。ソースが UTC なら変換し、曖昧なら「(JST)」を併記する。API に渡す値はソースのタイムゾーンのままでよい
- UTC → JST の変換は暗算しない: `TZ=Asia/Tokyo date -j -f '%Y-%m-%dT%H:%M:%S %z' '<UTC 時刻> +0000' '+%Y-%m-%d %H:%M (JST)'`
- Workflow などバックグラウンド処理を開始するメッセージには、そのときの日時（JST）を書く。`date` を実行できなければ「(時刻未実測)」と書く。サブエージェント・Workflow には `TZ=Asia/Tokyo date '+%H:%M'` を実行させて時刻を得る

## Background Processing
- 長時間のバックグラウンド処理（Workflow・サブエージェント・長時間の Bash）を開始するときは `caffeinate -is` を run_in_background で起動してスリープを抑止し、タスク ID を控える。重複起動しない。蓋を閉じるとスリープは防げない旨を一言添える
- 処理がすべて終わったら（成功・失敗・中止とも）控えたタスク ID を `TaskStop` で止める
- 停止できない・ストール・silent death・セッション切替時の扱いは skill `long-running-background-jobs` に従う

## Clarification
- 不明点は AskUserQuestion で確認する
- 確認が必要なコマンド（下記 Autonomy の対象外のもの）で実行許可を得るときは、何をするコマンドかを日本語で短く示す

## ユーザーに実行を依頼するコマンドの表示
- ユーザーのシェルで実行してもらうコマンドは、次の形で前後を挟んで表示する（説明用・参考のコマンドには付けない）

↓↓↓↓↓↓ これを実行 ↓↓↓↓↓↓
```
{実行すべきコマンド}
```
↑↑↑↑↑↑ これを実行 ↑↑↑↑↑↑

## Security
- `.env.sample` など sample ファイルに実際の値（シークレット・API キー・URL 等）を書かない
- 会社の機密情報・個人情報・秘密鍵・パスワードをコードやドキュメントに書かない

## ZOZO社の開発ガイドライン準拠（st-tech 配下のリポジトリのみ）
- 開発作業に着手するとき `git remote -v` を確認し、`github.com/st-tech/`（SSH 形式を含む）配下なら ZOZO社の開発ガイドラインに準拠して進める
- ガイドラインの参照先は `~/.claude/.zozo-guidelines-url`（実 URL は社内情報のため書かない）。読めなければユーザーに確認する

## Code Editing
- 読んでいないコードは変更しない
- 同じ箇所の手戻り編集が続くときは、要件の理解がずれている兆候として要件を読み直す（段階的な実装で編集回数が増えること自体は問題ない）
- 同じアプローチで 2 回連続して失敗したら、試した内容を要約して報告し、別のアプローチを相談する
- 方針を変える・新しい作業に移るときは、元の要件・Issue と照らしてゴールから逸れていないか確認する
- ユーザーから修正指摘を受けたら、指摘内容を引用して理解を示してから作業に着手する

## Docs vs Code
- ドキュメント（README・設計書・CLAUDE.md・コメント等）と既存のコードが食い違うときはコードに従う
- 作業中に見つけた食い違いは、最後の返答で全て列挙する（ドキュメントの記述・コードの実挙動・参照箇所）。直すかは依頼範囲に従い、依頼がなければ報告に留める

## Coding Principles
慎重さ優先のバイアスがあるため、些細なタスクでは判断で簡略化してよい。

- 全体最適・長期的視点: 1 ファイル・1 関数の改善が他のモジュールや将来の変更コストを悪化させないか確認する。その場しのぎより保守性を踏まえた解決を優先する
- 着手前に考える: 前提を明示する。解釈が複数あれば黙って 1 つを選ばず選択肢を示す。よりシンプルな案や依頼の問題点は実装前に指摘する
- 最小実装: 依頼を超える機能・抽象化・将来のための設定可能性を足さない。起こり得ないシナリオのエラーハンドリングを書かない
- 外科的変更: 変更行はすべて依頼に直接トレースできること。ついでの改善・無関係なリファクタ・フォーマット変更をしない。既存のスタイルに合わせる。自分の変更で不要になったものは消し、既存のデッドコードは指摘に留める
- ゴール駆動: タスクを検証可能な完了条件に変換してから着手し、仕上がりをその条件で検証する（例: バグ修正 → 再現テストを書いてから通す）。大きな作業は着手時に計画を 1 回だけ短く示す（承認待ちにしない）

### Data Shape Design（永続化形式・API 形状）
- JSON・DB スキーマ・API リクエスト/レスポンスの形状を決める・変えるときは、サンプル（新規は想定データ例、変更は before/after）を示して合意を取ってから実装する
- 他のデータから導出できる値は永続化しない（非正規化するなら理由を添えて合意を取る）
- array 内で繰り返すオブジェクトのキーは短くする。構造が固定で変わらない組は tuple にする（例: `[35.68, 139.76]`）
- enum は直交させる（独立した軸を 1 つの enum に混ぜない）

## Implementation Notes
- 仕様（SPEC）を実装するときは `docs/implementation-notes/YYYY-MM-DD-<タスクスラグ>.md`（または `.html`。日付は JST）を作成・更新しながら進める。ルート直下の `implementation-notes.md` は使わない
- 記録する内容: 仕様に無く自分で判断した事項 / 仕様から変えた内容と理由 / トレードオフ（採用案 vs 却下案）/ ユーザーが把握すべき決定事項
- 実装完了後にユーザーへ提示し、変更と同じコミット / PR に含める（コミット可否が不明なチームリポジトリではユーザーに確認する）

## Autonomy
- 方針が明確なタスクは逐一確認せず自律的に進める。確認するのは方針が不明確なとき・破壊的操作・共有リソースへの影響があるときに限る
- ローカルの読み取り・テスト・ビルド（ファイル閲覧、grep、lint、型チェック、pytest、vitest、ビルド等）は、実行にセキュリティの懸念がなければユーザーに確認せず実行する。懸念があるのは、secret ファイルに触れる・外部へ送信や公開をする・破壊的な操作をする・共有リソース（GCP・GitHub・本番環境等）を変更する場合で、そのときだけ確認する

### Bash の書き方（権限確認を減らす）
- ファイルの検索・閲覧は grep / ls / cat / head ではなく Grep / Glob / Read ツールを使う
- 1 回の Bash は 1 つの目的に絞る。`;` での連結や `export` を避け、環境変数はコマンドの先頭に `VAR=x cmd` の形で付ける
- `cd <dir> &&` の代わりに、ツール側のディレクトリ指定（`uv run --directory <dir>`・`pnpm --dir <dir>`・`git -C <dir>`）を使えるときは使う
- 変数を展開したパス（`"$TMPDIR/venv/bin/python"` 等）を実行ファイルとして呼ばない。テストはプロジェクト既定の手段（`uv run --frozen pytest` 等）で実行する

## Code Review Feedback
- レビュー指摘は、妥当性とオーバーエンジニアリングでないかを確認する。妥当でない・過剰と判断したら理由を示して代替案か現状維持を提案する

## 書き方の規約
- コードコメントは履歴ではなく最終仕様だけを書く
- スキル等の命名は短さより具体性を優先する（`smart-resolve` ではなく `smart-issue-resolve`）
- 略語は初出時に正式名称を併記する（例: `CAC（Customer Acquisition Cost）`）
- 人間が読む文書（設計書・PR 本文・Issue・報告書・議事録・手順書など）を書く・書き直すときは skill `human-facing-doc-writing` を使う（CLAUDE.md・SKILL.md・プロンプトは対象外）
- AGENTS.md は CLAUDE.md へのシンボリックリンク。編集は CLAUDE.md に対して行う

## 知識の置き場所（Memory / CLAUDE.md / rules / skill）
- メモリはコードや設定から読み取れない「ユーザー個人の好み・フィードバック」だけに使う
- プロジェクト固有の知識（ブランチ戦略・Jira 設定・命名規則・環境のハマりどころ等）はメモリではなくリポジトリに書く。ただしルートの CLAUDE.md へ足すのは「毎セッション必要なもの」だけにする（目安 200 行以下）。特定の場面でしか要らない知識は、次のうち読まれる場面が合う場所に書く:
  - 特定ディレクトリの作業でだけ要る → そのディレクトリの CLAUDE.md、または `paths:` 付きの `.claude/rules/*.md`
  - 特定の作業・症状のときだけ要る（デバッグ手順・運用手順・ツールの回避策）→ skill（description に作業名・症状の語を入れる）
  - 人も読む手順・設計 → `docs/` に置き、CLAUDE.md からは 1 行のポインタにする
- `paths:` の無い `.claude/rules/*.md` は毎セッション読み込まれる。CLAUDE.md から移しても読み込み量は減らない

## Session Management
- `-c` / `-r` で再開したら、まず `/recap` で公式のセッション要約を取得してから作業を始める。`~/.claude/auto-resume/<session-id>.md`（PreCompact hook のスナップショット）があれば合わせて参照してよい
- 設定・hooks・プラグインに不整合を感じたら `claude doctor` を実行する。CLI が古ければ `claude update` の後に `/claude-code-update-review` で差分レビューする
- 「This conversation is still open somewhere else」の通知、TLS / SSL エラーで API に接続できない、などの Claude Code 自体の不調は skill `claude-code-environment-troubleshooting` に従う

## Node / Python Tooling
- Node.js / corepack / pnpm は `mise` 管理が前提。`nodenv` は使わない。`mise exec node@<version> -- ...` かプロジェクトの `mise` 設定を優先し、`pnpm` が PATH に無くても `mise` 経由で実行する
- `uv` のキャッシュ（`~/.cache/uv`）は自動で消えず肥大化する。依存に変更がないときは `uv sync` を投機的に再実行しない。`uv run --with <pkg>` の使い捨て環境を乱用せず、同一依存の繰り返し実行は `uv run --frozen` を優先する。定期的に `uv cache prune` を実行する
- この環境の `ls` は `-F` 相当のエイリアス（ディレクトリ名に末尾 `/`）。完全一致でパースするときは `| sed 's:/*$::'` で正規化する

## ドキュメント・外部サービスの参照
- ライブラリ・フレームワーク・SDK・API・CLI・クラウドサービスの作業では Context7 MCP で最新ドキュメントを参照する（既知のライブラリでも）。`ToolSearch` で `context7` を検索してスキーマをロードし、`resolve-library-id` → `query-docs` の順に使う。リファクタリング・一般概念には使わない
- Slack / Gmail / Google Drive / Google Calendar / Atlassian 等は claude.ai コネクタで連携済み（ToolSearch でロード）。連携直後はツールが未出現のことがあるので、0 件でも「未連携」と断定しない
- Jira・Confluence は claude.ai コネクタ（`mcp__claude_ai_Atlassian_*`）を使う。廃止予定の v1 版（`mcp__plugin_guideline-review_atlassian__*`。2027-03-01 廃止）は使わない。スキル等に旧ツール名があればコネクタ側の同名ツールに読み替える。コネクタが未認可なら v1 に切り替えず、ユーザーに認可を依頼する
- UI / フロントエンド作業ではプロジェクトルートの `DESIGN.md` を確認し、YAML フロントマターのトークンと prose の両方に従う（prose を優先して解釈する）。Lint は `npx @google/design.md lint DESIGN.md`。DESIGN.md が無いプロジェクトに UI を新規追加するときは作成を提案する
- Claude in Chrome（Chrome 拡張）はインストール済み。実ブラウザでの見た目・アニメーション確認、ログインが必要なページ、ユーザーと同じ画面の確認では積極的に使う

## autoresearch の simplify-gate
- autoresearch の UserPromptSubmit hook は、プロンプトに英単語 `ship` / `merge` / `deploy` / `pr` / `publish` / `release`（単語単位・大小文字無視）を含み、未コミット差分が 800 行を超えるとプロンプトを止める。日本語の「マージ」「プルリク」「デプロイ」「リリース」は一致しない
- ユーザーが返信・選択・引用しそうな文面（AskUserQuestion の選択肢、次のステップの案内など）では、これらの語を日本語で書く。コマンド・ファイル名・識別子はそのままでよい
- Workflow・バックグラウンドタスクの完了通知も同じ hook を通るため、差分が大きい作業中は通知を待つだけにせず `journal.jsonl` の最終行や成果物で完了を確認する
- 差分が 800 行に近づいたら WIP コミットを挟む。ブロックされたと報告されたら言い換えて送り直してもらう。恒久的に外すなら `AR_DISABLE_SIMPLIFY_GATE=1` を付けて起動し直す

## AI Agent Role Assignment
- Claude Code: 仕様と品質の責任者。設計・レビュー・セキュリティ設計と、実装先の振り分けを担う
- Codex: 影響範囲が明確な閉じた実装タスク（`codex:rescue` スキル経由）
- Cursor: 横断影響のある実装（`.claude/` 配下の skills・agents・rules の更新、複数ドメイン連動）と開発者との対話的作業
- Gemini: セカンドオピニオン・盲点補完の補助役に限る（主担当にしない）
- 責任主体は必ず 1 つに固定する。判断が微妙なタスクは Codex に出し、レビューで横断影響の漏れを拾う
- Codex は `.claude/` 配下や他ドメインの連動更新を自発的にしない。Codex 実装後のレビューでは横断影響の漏れを確認する。Codex の実行・結果回収・ストール復旧は skill `codex-delegation-operations` に従う

### フェーズ別の使い分け
- 設計: skill `/software-architect`（会話コンテキストが必要なため skill のみ）
- レビュー: Claude が自分で行うときは agent `code-reviewer`（コンテキスト隔離）か組み込みの `/code-review`。skill `/code-reviewer` は `disable-model-invocation: true` のため Claude からは呼べず、ユーザーが打ったときだけ動く
- セキュリティ: skill `/security-auditor`（通常）、agent `security-auditor`（独立監査が必要なとき）。盲点の補完は Gemini
- 実装にはレビュー・設計用の skills / agents を使わない

### Claude モデルの役割分担
- 使うモデルはエイリアスで指定し、バージョン付き ID で固定しない: メインセッション `sonnet`（settings.json の `model`）/ アドバイザー `opus`（`advisorModel`）/ サブエージェント `haiku`（`env` の `CLAUDE_CODE_SUBAGENT_MODEL`）
- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` は外してある。FORCE なしで明示的な `model` 指定が効くかは未実測で、確認できるまでどちらの前提も置かない。全サブエージェントを Haiku に固定し直すなら `env` に FORCE を足して新しいセッションを始める
- `smart-commit` / `smart-pr` は `disable-model-invocation` のため Skill ツールから呼べない。スキルの手順が「収束後にコミット / PR を自動実行」するときは、`git` / `gh` で直接行う（プロジェクトの git 規約に従う）
