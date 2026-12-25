# taskflow-implementation §7 の Review 起動例と、Reviewer への変更内容の渡し方を直す

## 目的

`skills/taskflow-implementation/SKILL.md` §7 の手順どおりに進めると、導入済みの pi-subagents で Review が成立しない2つの不具合を直す。

1. §7 の起動例のままでは `reviewer` を起動できない。
2. `reviewer` はコマンドを実行できないのに、§7 は Reviewer が差分やテストを自分で確認できる前提で書かれている。

## 不具合の再現と原因（確認済み）

確認した環境は pi-subagents 0.91.0（`~/.pi/agent/npm/node_modules/pi-subagents`）。

### 1. 起動例が拒否される

- 再現: `subagent({ agent: "reviewer", task: "...", options: { context: "fresh" }, async: false })` は、起動前の検証で `subagent: unknown options key 'context'. Valid options: acceptance, ..., skill, ...` と拒否された（この Planning で再現）。
- 原因: `src/extension/core-tools.js` の `LAUNCH_OPTION_KEYS` に `skill` はあるが `context` はない。`context` は `subagent` のトップレベルの field（`docs/tool-reference.md` の `subagent` の表）。
- 成立する形: `context: "fresh"` をトップレベル、`options: { skill: "ponytail-review" }` で `reviewer` を起動でき、Skill のパスも子に提示された（Probe で確認）。
- 経緯: CHANGELOG の 0.77.0 は、管理用 field を `options` にまとめたが「トップレベルでも引き続き動く」としている。0.91.0 の Breaking は、古い形の呼び出しを「変換せず拒否する」としている。0.90 以前での実行は確認していない。
- 0.91.0 で同梱 Skill と `guide` action は廃止された（同じ Breaking の項）。§7 の「公開 Skill / guide で確認する」は参照先がない。今の参照先は各 tool の説明と `docs/tool-reference.md`。
- §7 の「named `parallel.args.tasks[]`」「`workflow: true` と `options.script`」も 0.91.0 にない呼び出し方。今は `subagent` の `tasks: [{ agent, task, cwd?, model?, label? }]`（項目に `skill` / `context` は置けない）と、別 tool の `subagent_workflow`。
- 同じ文が `docs/pi-taskflow-implementation-spec.md` §24 と `docs/pi-taskflow-basic-design.md` §21 にある。
- §4 の worker の例（`context: "fresh"` がトップレベル）と §3 の scout の記述は正しい。変更しない。

### 2. Reviewer は差分もテストも自分で確認できない

- built-in `reviewer`（`agents/reviewer.md`）の `tools` は read, grep, find, ls, `watchdog_diff`, contact_supervisor。bash はない。定義にも「shell コマンドを使わない。supervisor が実行すべきテストコマンドを報告する」とある。
- `watchdog_diff` は `reviewer` 用の差分表示の道具（0.70.0 から `reviewer` に付いた）。Reviewer 起動時の HEAD に対する staged + unstaged の差分と、未追跡ファイルのパス一覧を返す（`src/watchdog/diff-tool.js`）。24,000 文字で打ち切られ、`path` で絞れる。コミット済みの範囲は出ず、起動後に HEAD が動くと「未対応」と返る。watchdog 機能の有効・無効とは関係しない。
- Probe（一時的な Git リポジトリ、未コミット変更1件と未追跡ファイル1件）:
  - `reviewer` の道具に `watchdog_diff` がある設定では、Reviewer に渡り、未コミットの差分と未追跡ファイルの一覧が返った。
  - `subagents.agentOverrides.reviewer.tools` が read, grep, find, ls の設定（依頼元のマシンの `~/.pi/agent/settings.json`）では、`watchdog_diff` は渡らなかった。上書き設定は道具の一覧を丸ごと置き換える。
  - `subagent_agents({ agent: "reviewer" })` の `Tools:` 行は、上の2つの設定でそれぞれ実際に渡った道具と一致した（contact_supervisor は実行時に足される）。
  - Reviewer は cwd の外の一時ファイル（`git diff` の出力）と、cwd 内の未追跡ファイルを read できた。
- 原因: §7 は「実際の差分（参照できるファイルと確認方法を含む）」を渡すとだけ書き、Reviewer がコマンドを実行できないこと、差分を見る道具が渡らない環境があることに触れていない。「必要な追加実行は妨げない」は Reviewer が実行できる前提になっている。
- 影響: Reviewer は現在のファイルしか読めず、「既存テストの期待値が書き換えられていないこと」「変更が対象ファイルだけであること」を確かめられない。
- reviewer 以外: scout / oracle / worker は bash を持つ。researcher は bash がないが、Taskflow の Skill にコマンド実行を前提にした記述はない。同じ見落としはなかった。

## 要件・決定事項

ユーザー確認済みの決定:

- 起動例は今の形（`context` はトップレベル、`skill` は `options`）だけにする。版ごとの書き分けは残さない。
- 変更内容の渡し方は次のとおりにする。
  - Root は Reviewer の起動前に、Reviewer に渡る道具を確認する。
  - `watchdog_diff` が渡る場合は、Reviewer にそれで差分を確認させる。一時ファイルは作らない。
  - 渡らない場合だけ、Root が差分をリポジトリ外の一時ファイルに書き、そのパスを両 Reviewer に渡す。Review の結果を取得したら Root が消す。
- この一時ファイルは Review の使い捨ての入力で、§6 の「Taskflow 独自の途中結果保存基盤は作らない」には当たらない。
- §7 の起動例の下の1文（古い呼び出し方の名前）、spec §24、basic-design §21 の同じ誤りも一緒に直す。

Root が決めた詳細:

- 道具の確認は、導入済み pi-subagents の公開 tool で行う（0.91.0 では `subagent_agents({ agent: "reviewer" })` の `Tools:` 行。対象 cwd のプロジェクト設定が効くので、対象 cwd で確認する）。確認できない場合は、渡らない場合と同じく一時ファイルで渡す。
- 一時ファイルの中身は、追跡済みファイルの未コミット差分（`git diff HEAD`。staged を含む）。未追跡の新規ファイルはパスを列挙して Reviewer に read させる。`watchdog_diff` が返す内容と同じ範囲にする。
- Review 対象にコミット済みの変更が含まれる場合は、`watchdog_diff` が渡っていても、その範囲の差分を一時ファイルで渡す（`watchdog_diff` はコミット済みの範囲を出さないため）。
- Reviewer はコマンドを実行できない。追加の実行（テストなど）が必要と判断したら、実行を求めず、必要なコマンドと理由を Root に返させる。実行するかは Root が判断する。
- 再 Review（§8）で差分が変わった場合は、同じ方法で渡し直す。古い一時ファイルを使い回さない。

## 制約・対象外

- pi-subagents 側（`reviewer` の定義、道具の構成）は変更しない。
- 依頼元のマシンの `~/.pi/agent/settings.json` の `reviewer` の上書き設定は変更しない。
- 専用の wrapper、Agent 定義、workflow ファイル、差分取得用の script / helper は追加しない。
- §7 以外の手順は見直さない。§4 の worker の例、§6、§8 の本文は変更しない。
- `docs/testing/` の過去の実行記録と `docs/designs/`、`docs/plans/` の既存文書は変更しない。
- 「並行起動」「別々の fresh」「Ponytail 側だけの Skill 指定」「両方の結果を取得してから進む」などの §7 の既存の契約は変えない。

## 実装方針

文書だけを変更する。コードは変更しない。以下の文案は趣旨を保てば表現を調整してよい。

### `skills/taskflow-implementation/SKILL.md` §7

1. 「両 Reviewer に必要な範囲で … 渡す。」の段落の後に、次の趣旨の段落を足す。
   - built-in `reviewer` は bash を持たず、`git diff` もテストも実行できない。
   - Root は起動前に、導入済み `pi-subagents` の公開 tool（`subagent_agents` など）で、対象 cwd の `reviewer` に渡る道具を確認する。
   - `watchdog_diff` が渡る場合は、Reviewer にそれで未コミットの差分と未追跡ファイルを確認させる。大きい差分は `path` で絞らせる。
   - 渡らない、または確認できない場合は、Root が `git diff HEAD` の結果をリポジトリ外の一時ファイルに書いてパスを両 Reviewer に渡し、未追跡の新規ファイルはパスを列挙して read させる。コミット済みの変更が対象に含まれる場合も、その範囲の差分を同じ方法で渡す。
   - 一時ファイルは Review の入力で、両方の結果を取得したら Root が削除する。section 6 の途中結果保存基盤には当たらない。
   - 追加のコマンド実行が必要と Reviewer が判断したら、実行を求めず、必要なコマンドと理由を Root に返させる。
2. 起動例の前置きを次の趣旨に直す。「独立した2回の非同期 `subagent` 呼び出しを基本とし、具体的な引数配置は導入済み `pi-subagents` の `subagent` tool の説明と `docs/tool-reference.md` で確認する。上記の入力と各責務を `task` に含め、次の2呼び出しを一方の結果を待たずに行う。」
3. 起動例を次の形にする。`task` の説明文は今のままにする。

   ```js
   subagent({
     agent: "reviewer",
     context: "fresh",
     task: "...",
     async: true
   })
   subagent({
     agent: "reviewer",
     context: "fresh",
     task: "...",
     options: { skill: "ponytail-review" },
     async: true
   })
   ```

4. 起動例の下の1文を次の趣旨に直す。「`tasks[]` の項目には `skill` / `context` を置けないため、この2つの Review には使わない。`subagent_workflow` を使う場合も公開 API に従う。専用 wrapper・Agent 定義・workflow ファイルは追加しない。」
5. 「独立レビュー自体は … 必要な追加実行は妨げない。」を次の趣旨に直す。「独立レビュー自体は無条件の全 suite 再実行を意味しない。各 Reviewer は確認した差分・結果・不足とリスクから必要な追加検証を判断して Root に返し、Root が必要な追加実行を行う。」

### `docs/pi-taskflow-implementation-spec.md` §24、`docs/pi-taskflow-basic-design.md` §21

- 「導入済み `pi-subagents` の公開 Skill / guide に従って … `options` 内に配置する導入版ではその形式を使う（具体例は Implementation Skill §7）。named `parallel.args.tasks[]` に … 併用しない。」を、Skill §7 の 2 と 4 に合わせて直す（`context` はトップレベル、`skill` は `options`。参照先は tool の説明と `docs/tool-reference.md`。具体例は Implementation Skill §7）。
- Reviewer への入力の記述（spec §24.3 の「対象 cwd、実際の差分とその確認方法」、basic-design §21 の「実際の差分と確認方法」）の近くに、次を1〜2文で足す。「built-in `reviewer` はコマンドを実行できない。差分は `watchdog_diff` で確認させ、渡らない場合は Root がリポジトリ外の使い捨ての一時ファイルで渡す。追加の実行が必要なら Root に返させ、Root が行う（手順は Implementation Skill §7）。」

### 文書の分担

この repository には README がない。今回の内容は Agent が従う手順（Skill）と、その元になる設計・仕様の文書に置く。新しい文書は作らない。

## 完了条件

- §7 の2つの起動例が、書かれた引数配置のまま pi-subagents 0.91.0 で起動でき、2つ目では `ponytail-review` が子に提示される。
- `skills/` と、`docs/pi-taskflow-implementation-spec.md`、`docs/pi-taskflow-basic-design.md` に、`options` の中に `context` を置く記述、`公開 Skill / guide`、`parallel.args.tasks[]`、`workflow: true`、`options.script` が残っていない。
- §7 に、Reviewer がコマンドを実行できないこと、道具の確認、`watchdog_diff` が渡る場合と渡らない場合の渡し方、一時ファイルの削除と §6 との関係、追加実行を Root に返すことが書かれている。
- spec §24 と basic-design §21 が §7 と食い違っていない。
- 対象外のファイルと §7 の既存の契約が変わっていない。
- `pnpm check` が成功する。

## 動作確認方法

### 保証対象と対象外

- 保証対象: 起動例が実際に起動できること。§7 に書いた2つの渡し方で、Reviewer が変更前後の差を実際に確認できること。3つの文書に古い記述が残らないこと。
- 対象外: pi-subagents 0.90 以前での動作。Taskflow の Implementation 全体を通した実行（§7 以外は変えないため）。

### 自動テスト

- 追加しない。変更は文書の文言で、既存の `test/implementation-skill.test.ts` は Skill の読み込みと参照の解決を確認するものである。文言を文字列で照合するテストは、起動できることを保証しないため追加しない。
- TDD: 採用しない（失敗を確認できる軽い local test path がない。再現と回帰確認は下の直接確認で行う）。
- 正式チェック: `pnpm check`（typecheck、lint、format:check、test）が成功すること。

### 直接確認（Root が行う）

1. 古い記述の検索。`rg -n 'options: *\{ *context|公開 Skill / guide|parallel\.args\.tasks|workflow: true|options\.script' skills docs/pi-taskflow-implementation-spec.md docs/pi-taskflow-basic-design.md` が何も返さない。
2. 起動例の確認。リポジトリ外に一時的な Git リポジトリを作り（追跡済みファイル1つを commit し、その後に内容を変更し、未追跡ファイルを1つ足す）、それを `cwd` にして、修正後の §7 の2つの起動例の引数配置のまま `reviewer` を起動する。`task` は「道具の一覧と、提示された Skill のパスを報告するだけ」の短い依頼にする。
   - 期待結果: 2つとも拒否されずに起動し、fresh で完了する。2つ目だけ `ponytail-review` の SKILL.md のパスが提示される。
3. `watchdog_diff` が渡る場合の確認。2 の一時リポジトリの `.pi/settings.json` に `{"subagents":{"agentOverrides":{"reviewer":{"tools":["read","grep","find","ls","watchdog_diff"]}}}}` を置き、`subagent_agents({ agent: "reviewer", cwd: <一時リポジトリ> })` の `Tools:` 行に `watchdog_diff` があることを確認してから `reviewer` を起動し、`watchdog_diff` を呼ばせる。
   - 期待結果: 変更した追跡済みファイルの差分と、未追跡ファイルのパスが返る。
4. `watchdog_diff` が渡らない場合の確認。道具が read, grep, find, ls の設定（3 の設定から `watchdog_diff` を除く）で、§7 の手順どおり `git diff HEAD` をリポジトリ外の一時ファイルに書き、そのパスと未追跡ファイルのパスを渡して `reviewer` を起動する。
   - 期待結果: `Tools:` 行に `watchdog_diff` がない。Reviewer が一時ファイルの差分と未追跡ファイルの内容を報告する。
5. 3つの文書の差分を読み、対象外の箇所と §7 の既存の契約が変わっていないことを確認する。

確認できなかった項目は、成功扱いにせず、試した方法と結果を報告する。

### 検証資産

- 再利用する既存の検証 Skill はない。同梱の `taskflow-verification` は Code Review の TUI を確認するもので、今回の対象ではない。`docs/testing/implementation-feature.md` と `implementation-specialized.md` は過去の実行記録で、今回の確認結果の代わりにしない。
- 上の 2〜4 は一時リポジトリと公開 tool だけで行える。Create の予定はない。Implementation Root が現在の手段を確認し、上の保証対象・対象外・期待結果を保ったまま、手段の具体化や最小の補完が必要と判断した場合は、追加の承認なしに行ってよい。追加 install、利用者の設定（`~/.pi/agent/settings.json` など）や共有環境の変更は行わない。許可範囲で成立しない場合は、理由と再開条件を示して `BLOCKED` とする。
- cleanup: 一時リポジトリと一時ファイルは、作成した Root が確認後に削除する。子の実行記録は pi-subagents の通常の保存に任せる。
- 分担: Worker は文書を変更し、1 の検索と `pnpm check` を実行して報告する。2〜5 と最終の `pnpm check` は Root が行う。
