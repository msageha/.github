# .github

[![CI](https://github.com/msageha/.github/actions/workflows/ci.yaml/badge.svg?event=pull_request)](https://github.com/msageha/.github/actions/workflows/ci.yaml)

msageha のリポジトリが共通で使う設定です。各リポジトリは、ここの Renovate preset と reusable workflow を版を固定して参照し、Renovate の更新 PR で新しい版を取り込みます。issue・PR の雛形と `SECURITY.md` は、アカウントの既定として自動で適用されます。中身は、個人アカウントのリポジトリで使わないもの (Flutter・iOS 向けの workflow 等) を除いて [dope-corp/.github](https://github.com/dope-corp/.github) と揃えます。個人アカウントでは organization の issue types を使えないので、issue form には `type:` の代わりに、リポジトリの既定のラベル (`bug`・`enhancement`) を付けています。

| ファイル                                                                               | 内容                                                                                                |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `renovate-preset.json`                                                                 | Renovate の共通設定                                                                                 |
| `.github/workflows/reusable-gitleaks.yaml`                                             | 履歴全体の secret スキャン                                                                          |
| `.github/workflows/reusable-pr-title.yaml`                                             | PR タイトル (と squash merge の commit title) を commitlint で検査する                              |
| `.github/workflows/reusable-claude.yaml`                                               | issue・コメント・レビューの `@claude` に Claude Code が応答する                                     |
| `.github/workflows/reusable-claude-sweep.yaml`                                         | 前回成功した run 以降の差分を Claude Code がレビューし、指摘を `claude-sweep` label の issue にする |
| `.github/workflows/reusable-actions-lint.yaml`                                         | workflow を zizmor と arbitre で online の検査込みで検査する                                        |
| `.github/ISSUE_TEMPLATE/` / `.github/PULL_REQUEST_TEMPLATE.md` / `.github/SECURITY.md` | 自前のファイルを持たないリポジトリ (private を含む) に適用されるアカウントの既定                    |

新しいリポジトリは [dope-corp/template](https://github.com/dope-corp/template) と同じ構成で作り、dope-corp/.github の代わりに、下の「使い方」に従ってここを参照します。GitHub の設定は「[リポジトリの設定](#リポジトリの設定)」に従います。

## 使い方

### Renovate preset

`.github/renovate.json` (ルートの `renovate.json` でもよい) で preset を tag で固定して参照し、リポジトリ固有の設定だけを足します。Renovate が tag の更新 PR を作ります。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>msageha/.github:renovate-preset#v1.0.1"],
  "packageRules": []
}
```

preset は、自動で merge する更新を公開から 7 日たった版に限ります (このリポジトリの preset と reusable workflow の更新を除く)。脆弱性の alert による更新は Renovate の 7 日の猶予の対象外で、自動では merge しません (npm 側の猶予で止まるときの扱いは「公開から 7 日未満の脆弱性の修正」)。lock file を作り直す `lockFileMaintenance` は、Renovate が上がる版の公開日を検査できないので、preset では有効にしません。使うのは、パッケージマネージャ自身が 7 日の猶予を強制できるときだけです。npm CLI だけを使うリポジトリ (`package-lock.json` だけがあり、pnpm・Yarn の lock file が無い) なら、npm manager だけで、`minimumReleaseAgePackageManagerSync` (Renovate では experimental) と一緒に有効にします。Renovate は lock file を作り直す npm に猶予を守らせ、守らせられるときだけ待たずに PR を作ります。lock file と同じディレクトリの `.npmrc` に `min-release-age` が無ければ、Renovate が `--before` で 7 日前の日時を渡します。`min-release-age` があれば npm がその値を守るので、Renovate は `--before` を渡さず、値が 7 以上で、`constraints` で npm が 11.10 (`min-release-age` を読む最初の版) 以上に限られるときだけ PR を作ります。満たさなければ PR を作らず、更新を保留します。手元の npm 11.10 以上の `npm install` にも猶予をかけるには、下の例のように `.npmrc` に `min-release-age=7` を書き (`min-release-age-exclude` は書かない。書いた package は猶予なしで lock file に入る)、Renovate のために `constraints` も指定します。

```json
{
  "constraints": { "npm": ">=11.10.0" },
  "npm": {
    "lockFileMaintenance": { "enabled": true },
    "minimumReleaseAgePackageManagerSync": true
  },
  "packageRules": [
    {
      "matchManagers": ["npm"],
      "matchUpdateTypes": ["lockFileMaintenance"],
      "automerge": true,
      "automergeType": "pr"
    }
  ]
}
```

更新の PR を作るのは日曜 9 時から月曜 9 時 (JST) までの 24 時間で (脆弱性の alert による PR は時間帯を待たない)、1 時間あたりの PR の数は制限しません。GitHub App の Renovate は、Renovate の PR が 1 つも merge されていないリポジトリを 1 日 1 回しか動かさない ([Mend の job scheduling](https://docs.renovatebot.com/mend-hosted/job-scheduling/)) ので、24 時間より短い時間帯ではその 1 回が当たらず、その週の PR が作られないことがあり、PR が merge されないまま次の週も同じことが起きます。merge 済みのリポジトリでも、この時間帯に 1〜2 回しか動かない週があり、数を制限すると、その週の PR の一部 (最後に回る lock file maintenance 等) が作られません。

preset は、利用側の `mise.toml` にある `op` (1Password CLI) も更新します。mise manager が版を取る先には公開日が無いので、1Password の公式のリリース履歴ページから公開日付きで取り、7 日の猶予をかけます。`[plugins]` で commit に固定した plugin は更新しません。plugin のコードは PR の CI (`mise lock` 等) でも実行され、PR を作る前に人が差分を確かめる手段が無いためです。上げるときは、差分を読んでから固定先の commit を手で書き換えます。

Dependency Dashboard の issue は作りません。更新の状況・検出した依存・job のログは [Mend の管理画面](https://developer.mend.io/github/msageha) で見て、その場での再実行もそこから行います。

### 公開から 7 日未満の脆弱性の修正

Renovate の `minimumReleaseAge` を外しても、npm 自身の猶予 (`.npmrc` の `min-release-age`) は外れず、公開から 7 日未満の修正版では lock file を作れないので、Renovate は 7 日たつまで修正の PR を作りません。待てないときは、Dependabot alert で対象の package・影響を受ける版・最初の修正版を確かめ、修正版の package だけを猶予から外して lock file を作り直し、PR にして人が merge します。flag はその実行にだけ効き、`.npmrc` には書きません (書くと以後の更新にも猶予がかからない)。

`--package-lock-only` と `--ignore-scripts` を付けるのは、lock file を確かめ終えるまで依存とプロジェクトの script を動かさないためです。`--min-release-age-exclude` は npm 11.17 以上で使えます。

```sh
# 修正版が今の範囲 (package.json・親の依存・overrides) に収まる
npm update <package> --package-lock-only --ignore-scripts --min-release-age-exclude=<package>
# 直接の依存で、package.json の範囲を修正版へ上げる (範囲の書き方は今のものに揃え、版を固定している依存には --save-exact を付ける)
npm install '<package>@<範囲>' --package-lock-only --ignore-scripts --min-release-age-exclude=<package>
# 間接的な依存で、package.json の overrides に修正版以上の範囲を書いた
npm install --package-lock-only --ignore-scripts --min-release-age-exclude=<package>
```

`--min-release-age-exclude` が外すのは指定した package だけで、その依存には猶予が残ります。修正版の依存が 7 日未満の版しか許さないと、解決に失敗するか、optional な依存 (OS ごとのバイナリ等) ならエラーにならずに lock file から抜けます。要る依存は flag を重ねて外します (glob も使える)。`--min-release-age=0` は全 package の猶予を外すので使いません。作った lock file は、`npm ls --package-lock-only --all <package>` で全ての経路が影響を受ける版の外にあることと、外した package の依存が抜けていないことを確かめます。

### reusable workflow

呼び出し側の workflow には trigger・`concurrency` (`reusable-claude.yaml` では本体が持つ)・job の `permissions` を書き、本体を commit SHA で固定して呼びます。版はコメントで併記し、以後は Renovate が更新します。版の tag が指す commit SHA は `gh api repos/msageha/.github/commits/<tag> --jq .sha` で得られます。

```yaml
# .github/workflows/gitleaks.yaml
name: gitleaks
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions: {}
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  gitleaks:
    name: gitleaks
    permissions:
      contents: read
    uses: msageha/.github/.github/workflows/reusable-gitleaks.yaml@<commit SHA> # v1.0.1
    with:
      # renovate: depName=jdx/mise
      mise-version: 2026.11.8
```

| workflow                     | 呼び出し側の trigger                                                                                     | 呼び出し側の job の `permissions`                                                              | 呼び出し側の `mise.toml` の `[tools]` に固定するもの |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `reusable-gitleaks.yaml`     | `pull_request` (必要なら `schedule`)                                                                     | `contents: read`                                                                               | `gitleaks`                                           |
| `reusable-pr-title.yaml`     | `pull_request` の `types: [opened, edited, synchronize, reopened, closed]`。job は `closed` で skip する | `contents: read`                                                                               | `prek`                                               |
| `reusable-claude.yaml`       | `issue_comment`・`pull_request_review_comment`・`issues`・`pull_request_review`                          | `contents: write`・`pull-requests: write`・`issues: write`・`id-token: write`・`actions: read` | なし                                                 |
| `reusable-claude-sweep.yaml` | `schedule` と `workflow_dispatch`                                                                        | `contents: read`・`actions: read`・`issues: write`                                             | `gh`                                                 |
| `reusable-actions-lint.yaml` | `pull_request`                                                                                           | `contents: read`                                                                               | `zizmor`・`arbitre`・`shellcheck`                    |

本体は呼び出し側の `mise.toml` と `mise.lock` でツールを入れるので、上の列のツールを `[tools]` に固定して `mise.lock` に含めます (dope-corp/template から作ったリポジトリでは固定済み)。

共通の入力です (`reusable-claude.yaml` には入力がありません)。

| 入力           | 内容                                                                                                                                                                                                                                                |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `runs-on`      | job の `runs-on` に渡す値の JSON。既定は `"ubuntu-latest"`。OS の版を固定するときは `'"ubuntu-26.04"'` のように指定する                                                                                                                             |
| `mise-version` | mise 本体の版。空なら、runner に残った版か、公開から 7 日たった最新版を使うので、実行の時期や runner で版が変わる。揃えるときは、上の例のように直前の行に `# renovate: depName=jdx/mise` を書いて指定する。preset が公開から 7 日たった版へ更新する |

job は GitHub-hosted runner で動かします。個人アカウントの self-hosted runner は 1 つのリポジトリにしか登録できず、[github-self-hosted-runner](https://github.com/msageha/github-self-hosted-runner) の runner も organization 専用で、ここのリポジトリでは使えないためです。

check の名前は `<呼び出し側の job の name> / <本体の job の name>` (例: `gitleaks / gitleaks`) になるので、ruleset の required checks にはこの名前で書きます。`.github/arbitre.yaml` では、`forbidden-uses` の `allow` に `msageha/.github/.github/workflows/reusable-*` を足し (リポジトリ名だけでは通らない)、`required-checks` にも ruleset と同じ名前で書きます。arbitre は別リポジトリの reusable workflow の中を読めず、これらの check に「報告されるか判定できない」という info (`unreachable-required-check`) を出して失敗するので (arbitre 3.1.0 で確認)、その info だけを `paths` で外します。

```yaml
paths:
  .github/arbitre.yaml:
    ignore:
      - 'calls the reusable workflow "[^"]+" of another repository$'
```

`reusable-gitleaks.yaml` は、共通の入力のほかに `timeout-minutes` (job の timeout の分数、既定 10) を受け取ります。履歴が大きく、空の runner で全履歴の clone に時間がかかるリポジトリで延ばします。

`reusable-actions-lint.yaml` は、prek の hook が commit を GitHub API に依存させないよう offline で行う検査を、online の検査 (impostor commit・既知の脆弱な action・参照先の action の照会) を含めて行います。job は `zizmor` と `arbitre` で、設定は呼び出し側の `.github/zizmor.yml` と `.github/arbitre.yaml` を使います。ruleset の required checks にするリポジトリでは、`pull_request` を `paths` で絞りません。`paths` に当たらない PR では check が報告されず、merge できなくなるためです。

`reusable-pr-title.yaml` は、呼び出し側の `.pre-commit-config.yaml` にある commitlint の `commit-msg` hook (`id: commitlint`) が入れた commitlint で、`.config/commitlint.config.mjs` の規則を使って、PR タイトルと、squash merge で付く ` (#<番号>)` を足したタイトルを検査します。hook の `entry`・`args` は使いません。hook は dope-corp/template と同じく `language: node` で commitlint を入れる形にし、`mise.toml` で prek 0.5.1 以上 (`prek exec` と、hook の `env` を依存の install にも渡す挙動を使うため) を固定します。hook には、npm 11.10 以上を同梱する Node.js の版を `language_version` に `# renovate: depName=node` を付けて固定し、`env` で `npm_config_min_release_age: "7"` と `npm_config_ignore_scripts: "true"` を渡します。`language_version` が無いと、commitlint が引く依存を runner にある Node.js の npm が解決し、その npm が 11.10 未満なら 7 日の猶予がかかりません。`npm_config_ignore_scripts` は、commitlint の依存の install script が手元と runner で動かないようにします (commitlint とその依存は install script を要さない)。手元の commit と違い、`Merge branch ...`・`Revert ...` 等も commitlint の既定の除外 (`defaultIgnores`) を外して検査します。除外は workflow が外すので、呼び出し側の設定に `defaultIgnores` を書く必要はありません。

呼び出し側の `concurrency` は次のようにします。cancel された check run は同じ commit に残り、Renovate はそれを未完了とみなして自動 merge しません。そのため、同じ commit のまま起きる `edited` (タイトル・本文・base branch の編集) と、同じ commit のまま reopen されうる merge しない `closed` は、run ごとの group にして、ほかの run を cancel しないようにします。merge の `closed` は、merge の後も runner を待ち続ける run (`edited` の run を除く) を cancel するためだけに受け、job は skip します。

```yaml
concurrency:
  group: ${{ github.workflow }}-caller-${{ (github.event.action == 'edited' || (github.event.action == 'closed' && !github.event.pull_request.merged)) && github.run_id || github.event.pull_request.number }}
  cancel-in-progress: ${{ github.event.action == 'synchronize' || (github.event.action == 'closed' && github.event.pull_request.merged) }}
jobs:
  pr-title:
    name: pr-title
    if: ${{ github.event.action != 'closed' }}
```

`reusable-claude.yaml` は、リポジトリの owner か organization の member が `@claude` と書いたときだけ Claude を動かします。fork の PR では動きません (`claude-code-action` の既定)。ほかの人が書いた本文やコメントも Claude が読み、その中の指示に従うおそれがあるので、内容を確かめてから呼びます。呼び出し側のリポジトリには、[Claude GitHub App](https://github.com/apps/claude) を入れ (Claude は App の token で commit とコメントをする)、`claude setup-token` で発行した token を secret `CLAUDE_CODE_OAUTH_TOKEN` に登録します。同じ issue・PR への依頼は、本体が 1 つずつ順に動かします。待てる依頼は 1 つで、さらに依頼すると待っていた方が取り消されます。呼び出し側は次のようにします。

```yaml
# .github/workflows/claude.yaml
name: Claude Code
# 直列化は本体の job の concurrency が担う
# arbitre ignore=concurrency-limits
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened]
  pull_request_review:
    types: [submitted]
permissions: {}
jobs:
  claude:
    name: claude
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    uses: msageha/.github/.github/workflows/reusable-claude.yaml@<commit SHA> # v1.1.0
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

`reusable-claude-sweep.yaml` は、`secrets` で `CLAUDE_CODE_OAUTH_TOKEN` を受け取ります。レビューの起点は呼び出し側の workflow の前回成功した run なので、ほかの job を持たない専用の workflow から呼びます。default branch 以外の手動実行ではレビューしません。Claude (model は Opus) に事前に許可するコマンドは、差分と既存の issue を読むものだけです。Claude は指摘を JSON で返し、issue は Claude を動かさない後続の job が起票します。Claude の job の `GITHUB_TOKEN` は issue を読めるだけで、書けません。public リポジトリでは、Claude が悪用できる脆弱性と判定した指摘を、非公開での確認が要ることだけを書いた issue に workflow が置き換えます。変更されたファイルのうち、レビューの結果 (対象から除いた lock file・生成物・バイナリはその理由) を Claude が返さなかったものがあれば、その一覧を issue にします (次回の対象には入りません)。gh は runner のものではなく、呼び出し側の `mise.toml` で固定した版を使います。

### リポジトリの設定

merge 方式と、public リポジトリの ruleset・secret scanning は、[dope-corp/template の README](https://github.com/dope-corp/template#github-リポジトリ設定) のコマンドの `REPO` を `msageha/<repo>` に替えて設定します (private では、dope-corp と同じく ruleset と secret scanning を使えません)。ruleset の `bypass_actors` は次の値に替え、リポジトリの管理者が PR の merge に限って条件を bypass できるようにします。

```json
"bypass_actors": [{ "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "pull_request" }]
```

dope-corp では organization で設定済みの次の項目も、個人アカウントではリポジトリごとに設定します。

| 設定              | 内容                                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Actions の許可    | GitHub 公式・verified creator と、下のコマンドに並べたものだけを許可し、外部の action の SHA pin を必須にする。ここの reusable workflow も並べる |
| Actions の token  | `GITHUB_TOKEN` の既定を read にし、PR の作成・承認を禁止する                                                                                     |
| Dependabot alerts | 有効にする。Renovate の脆弱性の更新は、この alert から作られる                                                                                   |
| GitHub App        | [Renovate](https://github.com/apps/renovate) と [Claude](https://github.com/apps/claude) を入れる                                                |
| secret            | `claude setup-token` で発行した token を `CLAUDE_CODE_OAUTH_TOKEN` に登録する (public でも private でも)                                         |

```sh
REPO="msageha/<repo>"

gh api -X PUT "repos/$REPO/actions/permissions" --input - <<'JSON'
{"enabled": true, "allowed_actions": "selected", "sha_pinning_required": true}
JSON

gh api -X PUT "repos/$REPO/actions/permissions/selected-actions" --input - <<'JSON'
{
  "github_owned_allowed": true,
  "verified_allowed": true,
  "patterns_allowed": [
    "jdx/mise-action@*",
    "anthropics/claude-code-action@*",
    "msageha/.github/.github/workflows/reusable-*@*"
  ]
}
JSON

gh api -X PUT "repos/$REPO/actions/permissions/workflow" --input - <<'JSON'
{"default_workflow_permissions": "read", "can_approve_pull_request_reviews": false}
JSON

gh api -X PUT "repos/$REPO/vulnerability-alerts"

gh secret set CLAUDE_CODE_OAUTH_TOKEN --repo "$REPO"
```

## 変更を公開する

`renovate-preset.json` か `.github/workflows/reusable-*.yaml` を変えた PR を main に merge したら、手元で次を実行して、次の版の tag と GitHub Release を作ります。tag を作るまで、変更は各リポジトリに届きません。

```sh
mise run release
```

タスクは、手元の clone ではなく msageha/.github の main と公開済みの tag から次の版を計算し、前の版からの commit を表示して確認を求めます。確認を待つ間に main や最新の版が変わっていたら、何も作らずに止まります。tag だけがあって GitHub Release が無い版 (前回の Release の作成の失敗) があれば、tag を確かめて Release を作るコマンドを表示して止まります。shallow clone では使えません。版は、前の tag 以降に上の 2 種類のファイルを変えた commit の件名と本文 (squash merge なので PR タイトル) のうち、一番大きい変更で決まります。上の 2 種類のファイルが変わっていなければ tag を作りません。

| commit の件名・本文                                 | 版    |
| --------------------------------------------------- | ----- |
| `<type>!: ...` か、本文に `BREAKING CHANGE:` がある | major |
| `feat: ...`                                         | minor |
| それ以外 (`fix: ...` 等)                            | patch |

入力・secret の削除や改名、必須化のように呼び出し側の変更が要るものは、PR タイトルに `!` を付けて major にします。そのため、このリポジトリは squash merge の commit title を PR タイトルにする設定 (`squash_merge_commit_title: PR_TITLE`) にし、merge の画面で件名を書き換えません。issue・PR の雛形と `SECURITY.md` は版を持たず、main の内容がそのまま各リポジトリに効きます。

tag を CI で作らないのは、`GITHUB_TOKEN` が `workflows` 権限を持てず、workflow ファイルを変えた commit への tag の作成を拒否されることがあるためです。手元の `gh` の認証も、`workflows` 権限が無いとして拒否されたときは `workflow` scope (fine-grained PAT では Workflows の権限) を足します。

各リポジトリでは Renovate が新しい版への更新 PR を作り、minor / patch は CI が通れば自動で merge します (このリポジトリの更新は公開から 7 日待たない)。pin・digest の更新は公開日時で猶予を判定できないので、minor / patch とは別の PR (`non-major-review`) にまとめ、人手で merge します。

このリポジトリの workflow は本体を `$/` で呼ぶので、PR の CI が変更後の本体で動きます。

## このリポジトリの開発

ツール・git hook・CI の構成は dope-corp/template を元にしています。セットアップと検査は [dope-corp/template の README](https://github.com/dope-corp/template#readme) を、作成後にテンプレートへ入った変更の取り込みは同じ README の「[template との同期](https://github.com/dope-corp/template#template-との同期)」を参照してください。

## ライセンス

Copyright (C) 2026 Mizuki Sango (msageha)

[AGPL-3.0-only](LICENSE) で公開しています。配布するときは、著作権表示を残し、受け取る人にソースコードを同じライセンスで提供する必要があります。改変版をネットワーク越しに使わせるときも、使う人にソースコードを同じように提供する必要があります。

## タスク

`mise run <task>` で実行します。一覧は `mise.toml` の `[tasks]` から hook が生成します。

<!-- dprint-ignore-start -->
<!-- mise-tasks -->
## `docs`

- **Usage:** `docs`

README.md のタスク一覧を mise.toml から生成し直す

## `pre-commit`

- **Usage:** `pre-commit`

全ファイルに pre-commit の hook を実行する (CI の prek job と同じ検査)

## `release`

- **Usage:** `release`

preset と reusable workflow の変更を merge した後に、main に次の版の tag と GitHub Release を作る
<!-- /mise-tasks -->
<!-- dprint-ignore-end -->
