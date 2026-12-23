# taskflow_ask を codemode のスクリプトから呼べないようにする

## 目的

`taskflow_ask` を codemode のスクリプトから呼ぶと、`content`（承認する本文、質問の前提）が表示されないまま質問のダイアログが出る。この経路を閉じ、本文なしの質問がユーザーに表示されないようにする。

先行する Plan: `docs/plans/taskflow-ask-visible-content.md`（`taskflow_ask` の導入。本文の表示を tool の構造で保証する方針）。この Plan はその方針の抜けを埋める。

## 不具合の再現と原因

- 発生: b2b-eeds-backend の再計画（2026-12-23）。Work Item の保存・公開の承認で、Root Agent が本文をファイルから読んで `content` に差し込むために、codemode のスクリプトから `taskflow_ask` を呼んだ。ユーザーには質問と選択肢だけが表示された。2回続けて起き、ユーザーは「本文が見えてない」と自由入力で答えた。直接呼び直すと本文が表示された。
- 期待: 質問のダイアログが出るときは、必ず `content` が画面に見えている。
- 原因（ソースで確認済み）:
  - `content` を画面に出すのは `taskflow_ask` の `renderCall` だけである（`extensions/taskflow.ts` → `src/ask.ts` の `askMarkdown`）。`pi-ask-user-question` へ送るのは `title` と `questions` だけである（`src/ask.ts` の `askUserQuestion`）。
  - codemode は、スクリプト内の tool 呼び出しを独立した tool 行として描画しない。Pi の `dist/extensions/codemode/renderer.js` の冒頭コメントに「Nested calls are not separate tool rows because they never reach the model as tool calls」とある。結果欄に tool 名と引数の先頭80字を1行出すだけで、呼ばれた tool の `renderCall` は使わない。
  - `taskflow_ask` の `exposure` は未指定（既定の `direct`）で、active な `direct` tool は `ctx.executeTool()` から呼べる（`dist/core/agent-session.js` の `_getCallableTools`）。Planning のセッションで、codemode の `ALL_TOOLS` に `taskflow_ask` が含まれることを確認した。
- 実 TUI での再現は Planning では行っていない。根拠は上のソースと、報告された2回の発生である。Implementation の直接確認で、修正後の動作を観測する。

## 要件・決定事項

ユーザー確認済みの決定:

- `taskflow_ask` を codemode のスクリプトから呼べないようにする（依頼の候補4）。tool の説明にも、codemode から呼ばないことを1文で書く（候補1）。
- 対象は `taskflow_ask` だけにする。
- Skill（taskflow-planning、taskflow-to-ticket）には、codemode についての注意を足さない（候補2は採らない）。
- 「本文が見えていないときは承認にしない」という規則は Skill に足さない。
- `content` を `pi-ask-user-question` のダイアログに渡す案（候補3）は採らない。

Root が決めた実装詳細:

- 拒否には Pi の標準機能 `exposure: "model-only"` を使う。Pi の `docs/extensions.md`「Tool Exposure」は `model-only` を「declared to the model while active, never callable. Use it for tools that orchestrate other tools or ask the user.」と定義している。`pi-skills` の `commit_workflow` が同じ指定を使っている。Planning のセッションで `commit_workflow` を codemode から呼ぶと、`tools.commit_workflow does not exist.` で reject された。
- tool の中で呼び出し元を調べて `unavailable` を返す方式は採らない。標準の指定で足り、`execute` に分岐を足す必要がない。
- 説明に足す1文は、`commit_workflow` の説明と同じ書き方にする（例: `Model-only: call it directly as a tool, never from codemode scripts (tools.taskflow_ask does not exist there).`）。最終的な文言は Implementation で決めてよい。

この変更で起きること:

- 直接呼んだ場合の表示・戻り値は変わらない。
- codemode から呼ぶと、質問は表示されず、スクリプトが `tools.taskflow_ask does not exist.` で失敗する。モデルは直接呼び直す。
- 本文をファイルから読んで `content` に差し込むことはできなくなる。モデルが本文の全文を `content` に書く。

## 制約・対象外

- 承認の条件は変えない。`status` が `answered` のときだけ回答として扱う規則、個別承認の種類・回数・順序は今のままにする。
- `taskflow_plan_review` と `taskflow_code_review` は変えない。どちらも `renderCall` を持たず、本文や diff を Plannotator / tuicr の専用画面に出すので、codemode 経由でも表示は同じである。
- `pi-ask-user-question` など、ほかのパッケージは変更しない。
- Skill の本文は変更しない。
- `exposure` のない古い Pi での動作は対象外とする（指定は無視され、今と同じ動作になる）。対応する Pi の版の下限は追加しない。
- codemode 以外の、まだ知られていない原因で本文が出ない場合への備えは対象外とする。

## 実装方針

- `extensions/taskflow.ts`: `taskflow_ask` の定義に `exposure: "model-only"` を足し、`description` に上記の1文を足す。`execute`、`renderCall`、`renderResult`、`src/ask.ts` は変えない。
- 文書の更新（既存の記述位置に足す。新しい文書は作らない）:
  - `docs/pi-taskflow-implementation-spec.md` §3.5: `taskflow_ask` は `model-only` で、codemode のスクリプトからは呼べないことと、その理由（codemode は呼ばれた tool の行を描画しないので、本文が表示されない）を書く。
  - `docs/testing/to-ticket.md` の失敗時の表: 「`taskflow_ask` を codemode のスクリプトから呼ぶ」の行を足し、期待する観測（質問のダイアログが出ない、スクリプトが失敗する、承認にならない）を書く。
  - `docs/pi-taskflow-basic-design.md` は、tool の公開範囲を書いていないので変えない。README は存在しないので作らない。

## 完了条件

- 登録された `taskflow_ask` の `exposure` が `model-only` である。
- `taskflow_ask` の説明に、codemode のスクリプトから呼ばないことが書かれている。
- 実 TUI で、codemode のスクリプトから `taskflow_ask` を呼ぶと、質問のダイアログが出ずにスクリプトが失敗する。
- 実 TUI で、`taskflow_ask` を直接呼ぶと、今までどおり本文が表示された状態で質問のダイアログが出て、回答が返る。
- `taskflow_plan_review` と `taskflow_code_review` の定義に変更がない。
- 設計文書とテスト手順が、新しい動作と矛盾しない。
- `pnpm check`（typecheck、lint、format:check、test）が成功する。

## 動作確認方法

- 保証対象: `taskflow_ask` が `model-only` で登録されること、codemode から呼べないこと、直接呼び出しの表示と回答が変わらないこと。
- 対象外: モデルが最初から直接呼ぶこと（説明の1文の効果はモデル依存）、モデルが `content` に全文を入れること、古い Pi、`pi-ask-user-question` 内部の動作。
- 自動テスト:
  - `test/ask.test.ts` に、登録された `taskflow_ask` の `exposure` が `model-only` であることを確かめる assertion を1つ足す（既存の `registerAsk` を使う）。修正前に失敗し、修正後に成功する。
  - **TDD は採用しない。** 変更は定義の1項目で、失敗を確認できる軽い test path はあるが、test-first で設計が変わる余地がない。上の assertion を修正と一緒に足す。
  - codemode からの呼び出しの拒否そのものは Pi の機能なので、自動テストにしない。実 codemode を動かす harness、fake の `executeTool` は追加しない。
  - 既存のテスト（`test/ask.test.ts`、`test/plannotator.test.ts` の登録一覧）が通ることを確認する。
- 直接確認（実 TUI）:
  - `docs/testing/to-ticket.md` の起動方法（隔離した一時ディレクトリ、`pi --no-extensions ... -e "$TASKFLOW_REPO" -e "$ASK_USER_QUESTION_REPO"`）を再利用する。codemode が有効な構成で起動する（起動方法で codemode が無効になる場合は、有効にする最小の指定を Implementation で確認する）。
  - 確認1: モデルに「codemode のスクリプトから `tools.taskflow_ask` を呼ぶ」よう依頼する。期待: 質問のダイアログが出ない。codemode の結果に `tools.taskflow_ask does not exist.` に相当するエラーが出る。
  - 確認2: 同じセッションで、モデルに `taskflow_ask` を直接呼ぶよう依頼する。期待: 呼び出し行に本文が Markdown で表示され、その状態で質問のダイアログが出て、回答すると `answered` が返る。
  - 確認3: codemode の `ALL_TOOLS` に `taskflow_ask` が含まれず、`taskflow_plan_review` と `taskflow_code_review` は含まれることを、スクリプトで確認する。
- 検証資産: 既存の検証 Skill（`skills/taskflow-verification`）は Code Review 専用で、この確認には使えない。手順は上記と `docs/testing/to-ticket.md` で足りる見込みのため、現時点で `create-verification-skill` による Create の予定はない。ただし禁止ではない。手段が足りなければ、Implementation Root が承認済みの保証対象・期待結果を変えない範囲で、最小の Create / 関連更新（小さな helper の保存を含む）を判断してよい。追加 install や利用者・共有環境の変更が必要な場合は、無断で行わず確認する。許可された範囲で成り立たなければ、理由と再開条件を示して BLOCKED とする。未成立の手順を成功として扱わない。
- 分担: Worker が実行と証拠の取得・cleanup（所有した session と一時ディレクトリだけを削除する）を担当する。Root が正式なチェックと完了条件の受入れを担当する。証拠は既存規約どおり `.pi/verification-evidence/<run>/` に最小限残す。
- 正式なチェック: `pnpm check`。
