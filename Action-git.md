# Actions: git/*

Composite actions for git and GitHub operations (branch, tag, commit, PR, release), under
`Kings-Platform/KingsActions/actions/git/<name>@v2`.

#### Index

- [actions-cache-clear](#actions-cache-clear)
- [actions-notice](#actions-notice)
- [badge-update](#badge-update)
- [bot-token](#bot-token)
- [branch-check](#branch-check)
- [branch-release](#branch-release)
- [commit-bot](#commit-bot)
- [major-tag-move](#major-tag-move)
- [pr-ensure](#pr-ensure)
- [release-publish](#release-publish)
- [tag-create](#tag-create)
- [tag-delete](#tag-delete)

## actions-cache-clear

Deletes an Actions cache entry by key; silent when it does not exist.

| Input | Required | Default | Description |
|---|---|---|---|
| `key` | Yes | | Key of the cache entry to delete |

Needs `actions: write` and `GH_TOKEN` in the step's environment.

```yaml
- uses: Kings-Platform/KingsActions/actions/git/actions-cache-clear@v2
  with:
    key: nuitka-${{ runner.os }}-${{ hashFiles('**/pyproject.toml') }}
  env:
    GH_TOKEN: ${{ github.token }}
```

## actions-notice

Emits a notice annotation, only when the message is set.

| Input | Required | Default | Description |
|---|---|---|---|
| `title` | No | `'notice'` | Annotation title |
| `message` | No | `''` | Annotation message (empty = emits nothing) |

```yaml
- uses: Kings-Platform/KingsActions/actions/git/actions-notice@v2
  with:
    title: Summary
    message: "isort: ${{ steps.isort.outputs.count }} file(s)"
```

## badge-update

Updates the version badge (shields.io) and the `releases/tag` link in the repo's `README.md`.
Silent when the expected pattern is not found. Writes the file only; commit it with
[commit-bot](#commit-bot).

| Input | Required | Default | Description |
|---|---|---|---|
| `version` | Yes | | New version to reflect (e.g. `5.2.1`) |
| `color` | No | `'orange'` | Badge color written after the version, whatever color the README has now |
| `tag-prefix` | No | `''` | Prefix of the release tag in the `releases/tag` link (e.g. `v`) |

```yaml
- uses: Kings-Platform/KingsActions/actions/git/badge-update@v2
  with:
    version: 5.2.1
    tag-prefix: v
```

## bot-token

Mints an installation token for the Kings Actions Bot GitHub App and returns it as `token`. Pass it as
the `token` of the checkout that pushes, or as `GH_TOKEN` for `gh` and the release actions. When no
private key or client id is given it returns `fallback-token` (the default token), so callers that
have not set the bot up keep working. The token is revoked when the job ends. Why and how:
[Kings Actions Bot](Kings-Actions-Bot).

| Input | Required | Default | Description |
|---|---|---|---|
| `client-id` | No | `''` | Client ID of the App (organization variable `KINGS_ACTIONS_BOT_CLIENT_ID`) |
| `private-key` | No | `''` | Private key of the App; empty = fallback token |
| `fallback-token` | No | `${{ github.token }}` | Returned when the App is not configured |
| `contents` | No | `write` | `read` or `write`, narrower than the App's grant |
| `pull-requests` | No | `''` | `read` or `write`; empty = none |

```yaml
- id: bot
  uses: Kings-Platform/KingsActions/actions/git/bot-token@v2
  with:
    client-id: ${{ vars.KINGS_ACTIONS_BOT_CLIENT_ID }}
    private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
- uses: actions/checkout@v7  # zizmor: ignore[artipacked]
  with:
    token: ${{ steps.bot.outputs.token }}
```

## branch-check

Fails the run when `GITHUB_REF_NAME` is not the expected branch.

| Input | Required | Default | Description |
|---|---|---|---|
| `branch` | No | `'main'` | Expected branch |

```yaml
- uses: Kings-Platform/KingsActions/actions/git/branch-check@v2
```

## branch-release

Computes the new version (bump), creates the `release/<version>` branch and bumps
`pyproject.toml`. Neither commits nor publishes: it only prepares the local checkout, which must
already be on the reference branch. Idempotent: when the branch already exists on the remote it is
reused without bumping again.

| Input | Required | Default | Description |
|---|---|---|---|
| `bump` | Yes | | `major`, `minor` or `patch` |

| Output | Description |
|---|---|
| `version` | New computed version |
| `branch` | Release branch name |
| `created` | `'true'` when the branch was just created; `'false'` when an existing one was reused |

```yaml
- uses: actions/checkout@v7
  with:
    ref: develop
- id: branch
  uses: Kings-Platform/KingsActions/actions/git/branch-release@v2
  with:
    bump: minor
```

Used by [pr-release](Workflow-pr-release).

## commit-bot

Sets the commit author (the Kings Actions Bot by default), commits everything that changed
(`git add -A`, if anything) and pushes the current branch (`git push -u origin HEAD`). Does nothing
when there is nothing to commit.

| Input | Required | Default | Description |
|---|---|---|---|
| `message` | No | `'chore: automated changes [skip ci]'` | Commit message |
| `name` | No | `kings-actions-bot[bot]` | Commit author name |
| `email` | No | `368077650+kings-actions-bot[bot]@users.noreply.github.com` | Commit author email |

Needs `contents: write` and a checkout on a branch (not a detached merge ref) with persisted
credentials.

```yaml
- uses: actions/checkout@v7  # zizmor: ignore[artipacked]
- uses: Kings-Platform/KingsActions/actions/git/commit-bot@v2
  with:
    message: "chore: isort + graphify"
```

> [!NOTE]
> The **author** is the Kings Actions Bot whatever the token, so history reads the same everywhere.
> The **push** uses the checkout's credentials: with a [bot-token](#bot-token) checkout it passes the
> rulesets the bot may bypass and starts the required checks; with the default token it does neither.

## major-tag-move

Moves the major tag (version `2.2.0` → `v2`) to the current commit with a single forced push
(`git tag -fa v2` + `git push -f origin v2`), so the tag never stops existing on the remote. On a
new major the tag is created and the previous one stays on its last release. The major tag is
always `vN`, whatever prefix the exact tag has. The tagger is the Kings Actions Bot by default.

| Input | Required | Default | Description |
|---|---|---|---|
| `version` | Yes | | Version just published, without prefix (e.g. `2.2.0`) |
| `name` | No | `kings-actions-bot[bot]` | Tagger name |
| `email` | No | `368077650+kings-actions-bot[bot]@users.noreply.github.com` | Tagger email |

Needs `contents: write` and a checkout that keeps the credentials.

```yaml
- uses: Kings-Platform/KingsActions/actions/git/major-tag-move@v2
  with:
    version: ${{ steps.version.outputs.version }}
```

## pr-ensure

Creates the PR from a branch into a target branch, or reuses/reopens an existing one. Idempotent.

| Input | Required | Default | Description |
|---|---|---|---|
| `branch` | Yes | | Source branch (the PR head) |
| `target` | No | `'main'` | Target branch (the PR base) |
| `title` | Yes | | PR title (used only on creation) |

Needs `pull-requests: write` and `GH_TOKEN` in the step's environment. With the bot token the PR's checks run; with `GITHUB_TOKEN` they do not, and the repo
setting **Allow GitHub Actions to create and approve pull requests** must be on.

```yaml
- uses: Kings-Platform/KingsActions/actions/git/pr-ensure@v2
  with:
    branch: release/1.4.0
    title: Release v1.4.0
  env:
    GH_TOKEN: ${{ github.token }}
```

## release-publish

Creates (or reuses) the release `<tag-prefix><version><tag-suffix>`, fills its notes and uploads optional
assets.

| Input | Required | Default | Description |
|---|---|---|---|
| `version` | Yes | | Release version, without prefix (`x.y.z`) |
| `tag-prefix` | No | `''` | Prefix of the tag and release name (`v` gives `v1.2.0`) |
| `tag-suffix` | No | `''` | Suffix of the tag and release name (`-ab` gives `1.2.0-ab`) |
| `asset-path` | No | `''` | File to upload as a release asset. Several files: one path per line (one upload, `--clobber`) |
| `draft` | No | `'false'` | `'true'` creates the release as a draft |
| `prerelease` | No | `'false'` | `'true'` marks it as a pre-release |
| `target` | No | `''` | Commit or branch the tag is created on when it does not exist yet (empty = default branch) |
| `notes` | No | `''` | Release notes (empty = body of the merged PR of the commit, if any) |
| `footer` | No | `''` | Markdown added after the notes this run writes, a link to the documentation for instance. A release that already has notes is not changed |

| Output | Description |
|---|---|
| `created` | `'true'` when this run created the release, `'false'` when it already existed and was reused |

Needs `contents: write` (and `pull-requests: read` for the PR body) and `GH_TOKEN` in the step's
environment.

```yaml
- uses: Kings-Platform/KingsActions/actions/git/release-publish@v2
  with:
    version: 1.4.0
    tag-prefix: v
    target: ${{ github.sha }}
  env:
    GH_TOKEN: ${{ github.token }}
```

> [!TIP]
> Pass `target: ${{ github.sha }}` whenever the release does not come from the default branch tip;
> every workflow of this repo does.

## tag-create

Creates an annotated tag on the current commit. When it already exists it is moved with a single
forced push, so the tag never stops existing. The tagger is the Kings Actions Bot by default.

| Input | Required | Default | Description |
|---|---|---|---|
| `tag` | Yes | | Name of the tag to create or move |
| `message` | No | `''` | Annotated tag message (empty = `Tag <name>`) |
| `name` | No | `kings-actions-bot[bot]` | Tagger name |
| `email` | No | `368077650+kings-actions-bot[bot]@users.noreply.github.com` | Tagger email |

Needs `contents: write` and a checkout that keeps the credentials.

```yaml
- uses: actions/checkout@v7  # zizmor: ignore[artipacked]
- uses: Kings-Platform/KingsActions/actions/git/tag-create@v2
  with:
    tag: 1.4-Test
```

## tag-delete

Deletes the test tag that matches a published version (version `1.1.0` deletes `1.1-Test`). Silent
when the tag does not exist.

| Input | Required | Default | Description |
|---|---|---|---|
| `version` | Yes | | Version just published (e.g. `1.1.0`) |
| `test-tag-pattern` | No | `'{major}.{minor}-Test'` | Test tag name with `{major}`, `{minor}`, `{patch}` from the version. Empty = deletes nothing |

Needs `contents: write` and `GH_TOKEN` in the step's environment.

```yaml
- uses: Kings-Platform/KingsActions/actions/git/tag-delete@v2
  with:
    version: 1.1.0
  env:
    GH_TOKEN: ${{ github.token }}
```
