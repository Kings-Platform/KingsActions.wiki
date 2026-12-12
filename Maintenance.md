# Maintenance

How a change of this repo becomes a release. Everything here is automated by the repo's own CI (decision rules: [Versioning](Versioning)):
[`main.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/main.yml),
[`pr-title-check.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/pr-title-check.yml)
and [`validate.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/validate.yml).
These three are not for consumers.

#### Index

- [The flow](#the-flow)
- [PR title](#pr-title)
- [Release after merge](#release-after-merge)
- [Tags](#tags)
- [CI gates](#ci-gates)
- [Approvals](#approvals)

## The flow

Trunk-based: a short branch off `main`, a PR to `main`, a **squash merge**. Releases are decided by
the PR title and happen after the merge, with tags only: nothing is committed to the repo.

| Step | What happens |
|---|---|
| PR | `pr-title-check` fails a PR with neither a valid type in the title nor the `no-version` label; `validate` runs lint, tests and the audit |
| Merge | Squash merge: the commit subject is the PR title (`… (#13)`) |
| Release | `main.yml` reads the type from the commit subject. `major`/`minor`/`patch` → new `vX.Y.Z` release and the major tag moves. `none` or the `no-version` label → nothing is published, no deploy. A merge from a PR with no type and no label **fails the release job** (see below) |

## PR title

```text
[KTK-142][PATCH] Fix the tag lookup
[KTK-143][MINOR] Add the pr-title check
[NONE] Reword the README
```

`[CARD-1]` is optional (pattern `[A-Z][A-Z0-9]*-\d+`); the type is `MAJOR`, `MINOR`, `PATCH` or
`NONE`, case-insensitive, followed by whitespace and the title. A PR without a type still passes
with the label `no-version`; when both are present the title wins. The check runs on `opened`,
`edited`, `synchronize`, `reopened`, `labeled` and `unlabeled`, so fixing the title or adding the
label re-runs it. Details: [pr-title-check](Action-pr-title-check).

> [!IMPORTANT]
> Only a squash merge works: a merge commit's subject (`Merge pull request …`) has no type, so
> nothing is released. The repo's squash commit title setting is **Pull request title**, so the
> subject always equals the PR title, even for a single-commit PR.

## Release after merge

`main.yml` runs on every push to `main` and follows the [Delivery graph](Delivery-graph):
`ci` → `release` → `deploy`. The workflow-level concurrency group `release`
(`cancel-in-progress: false`, `queue: max`) means two merges in a row wait in order and never compute
the next version from the same latest release. actionlint 1.7.12 rejects `queue`, so
`.github/actionlint.yaml` ignores that message. The workflow starts with `permissions: {}`.

| Job | Permissions | Steps |
|---|---|---|
| `ci` | `contents: read` | [`validate.yml`](#ci-gates) on the pushed commit; `release` has `needs: ci` |
| `release` | `contents: write`, `pull-requests: read` | First step: [`pr-title-check`](Action-pr-title-check) on `github.event.head_commit.message` with `sha` and `required: 'false'`. The rest only runs for `major`, `minor` or `patch`: mint the [bot token](Kings-Actions-Bot) → [`version-bump`](Action-version-bump) (`tag-prefix: v`, `sha`) → [`release-publish`](Action-git#release-publish) (`target: github.sha`). Outputs `released` and `version` |
| `deploy` | `contents: write` | `needs: release`, only when `released == 'true'`; environment `release` with the release page as url. Bot token, checkout, [`major-tag-move`](Action-git#major-tag-move) |

With `none` or the `no-version` label, `release` ends green at its first step with
`released: 'false'` and `deploy` is skipped.

**A merge without a type fails the release.** If the commit came from a PR whose squash subject has
no type and which has no `no-version` label, the first step fails and names the PR: nothing would be
released and nobody would notice. Fix it by adding the label to the PR and re-running the job, or by
merging a follow-up PR with a type; editing the PR title after the merge changes nothing, because
the merged subject is what counts. A direct push (no PR) only warns. Details:
[Versioning](Versioning#a-merge-without-a-type-fails).

- **Tags are the only version source.** `pyproject.toml` has no version; the next version is the
  latest published release (drafts and pre-releases excluded) plus the type. No release yet = base
  `0.0.0`. See [Versioning](Versioning).
- **Re-runs are safe.** When the merged commit already carries a version tag, `version-bump`
  returns that version (`reused: 'true'`) instead of computing a new one, and `release-publish`
  reuses an existing release.
- **New major.** `major-tag-move` creates `vN+1`; the previous major tag stays on its last release.
  The same PR must change every internal `Kings-Platform/KingsActions/...@vN` reference to the new
  major: a unit test (`tests/test_internal_refs.py`) fails while they disagree.
- Release notes default to the body of the merged PR.
- `main.yml` mints the bot token with `actions/create-github-app-token` (pinned by SHA) instead of
  `git/bot-token`: the repo's own actions only exist after the checkout.
- The tag, the release and the major tag are pushed as the **Kings Actions Bot** (the repo's own
  `KINGS_ACTIONS_BOT_PRIVATE_KEY` secret and `KINGS_ACTIONS_BOT_CLIENT_ID` variable).

## Tags

Every version has two tags, like `actions/checkout`:

| Tag | Example | Behavior |
|---|---|---|
| Exact | `v2.1.0` | Never moves |
| Major | `v2` | Moves to every compatible release |

The major tag is moved with one `git tag -fa vN` plus `git push -f origin vN`, never delete and
recreate: that would open a window where consumers pinned to `@vN` break.

Two tag rulesets protect them (no bypass actors):

| Ruleset | Pattern | Blocks |
|---|---|---|
| `freeze-exact-version-tags` | `refs/tags/v*.*.*` | Deletion, update, non-fast-forward: an exact tag can be neither deleted nor moved |
| `no-delete-major-tags` | `refs/tags/v*` | Deletion only: the release workflow can still move the major tag |

## CI gates

| Workflow | Trigger | Jobs |
|---|---|---|
| `validate.yml` | `pull_request`, and called by `main.yml` as its `ci` job | `actionlint` (the [actionlint](Action-actionlint) action, installer pinned by commit SHA), `python` (`compileall` over `actions/` and `python -m unittest discover -s tests`), `zizmor` (the [zizmor](Action-zizmor) action at `min-severity: low`) |
| `pr-title-check.yml` | `pull_request` to `main` | `pr-title` ([pr-title-check](Action-pr-title-check) with the PR number, so the `no-version` label counts) |

Run them locally:

```bash
python -m unittest discover -s tests
zizmor --offline --config actions/zizmor/zizmor.yml --min-severity low .
```

The unit tests are standard library only; CI installs PyYAML just for the `action.yml` parse test.

## Approvals

PRs typed `MINOR`, `PATCH` or `NONE` can be merged by the maintainers without extra review. A
`MAJOR` PR needs the owner's approval: it breaks every consumer that moves to the new major.

> [!NOTE]
> This is a maintainer rule, not a GitHub setting: `main` has no branch protection.
