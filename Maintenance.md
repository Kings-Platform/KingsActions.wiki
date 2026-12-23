# Maintenance

How a change of this repo becomes a release. Everything here is automated by the repo's own CI (decision rules: [Versioning](Versioning)):
[`main.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/main.yml),
[`pr.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/pr.yml),
[`pipeline.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/pipeline.yml) and
[`title-recheck.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/title-recheck.yml).
These are not for consumers.

#### Index

- [The flow](#the-flow)
- [PR title](#pr-title)
- [Release after merge](#release-after-merge)
- [Tags](#tags)
- [CI gates](#ci-gates)
- [Security checks](#security-checks)
- [Testing locally](#testing-locally)
- [Approvals](#approvals)

## The flow

Trunk-based: a short branch off `main`, a PR to `main`, a **squash merge**. Releases are decided by
the PR title and happen after the merge, with tags only: nothing is committed to the repo.

| Step | What happens |
|---|---|
| PR | `pipeline.yml` runs once the PR is ready for review. The `PR title` step of `Verify` fails a PR with neither a valid type in the title nor the `no-version` label; the other steps and `Tests` are in [CI gates](#ci-gates) |
| Merge | Squash merge: the commit subject is the PR title (`… (#13)`) |
| Release | `main.yml` reads the type from the commit subject. `major`/`minor`/`patch` → new `vX.Y.Z` release and the major tag moves (or is created, on a new major). `none` or the `no-version` label → nothing is published, no deploy. A merge from a PR with no type and no label **fails the release job** (see below) |

## PR title

```text
[KTK-142][PATCH] Fix the tag lookup
[KTK-143][MINOR] Add the pr-title check
[NONE] Reword the README
```

`[CARD-1]` is optional (pattern `[A-Z][A-Z0-9]*-\d+`); the type is `MAJOR`, `MINOR`, `PATCH` or
`NONE`, case-insensitive, followed by whitespace and the title. A PR without a type still passes
with the label `no-version`; when both are present the title wins. A title edit that changes the verdict
re-runs `Verify` through `title-recheck.yml`; after adding the label, re-run the `Verify` job by hand. Details: [pr-title-check](Action-pr-title-check).

> [!IMPORTANT]
> Only a squash merge works: a merge commit's subject (`Merge pull request …`) has no type, so
> nothing is released. The repo's squash commit title setting is **Pull request title**, so the
> subject always equals the PR title, even for a single-commit PR.

## Release after merge

`main.yml` runs on every push to `main` and follows the [Delivery graph](Delivery-graph):
`ci` → `release` → `deploy / tag` → `deploy / site`. The workflow-level concurrency group `release`
(`cancel-in-progress: false`, `queue: max`) means two merges in a row wait in order and never compute
the next version from the same latest release. actionlint 1.7.12 rejects `queue`, so
`.github/actionlint.yaml` ignores that message. The workflow starts with `permissions: {}`.

| Job | Permissions | Steps |
|---|---|---|
| `ci` | `contents: read`, `pull-requests: read` | [`pipeline.yml`](#ci-gates) on the pushed commit (the steps that need a PR are skipped); `release` has `needs: ci` |
| `release` | `contents: write`, `pull-requests: read` | First step: [`pr-title-check`](Action-pr-title-check) on `github.event.head_commit.message` with `sha` and `required: 'false'`. The rest only runs for `major`, `minor` or `patch`: mint the [bot token](Kings-Actions-Bot) → [`version-bump`](Action-version-bump) (`tag-prefix: v`, `sha`) → [`release-publish`](Action-git#release-publish) (`target: github.sha`). Outputs `released` and `version` |
| `deploy / tag` | `contents: write` | `needs: release`, only when `released == 'true'`; environment `release` with the release page as url. Bot token, checkout, [`major-tag-move`](Action-git#major-tag-move) |
| `deploy / site` | `contents: read`, `pull-requests: read`, `pages: write`, `id-token: write` | After `deploy / tag`, so the snippets point at a major tag that already holds the release. [`site-publish`](Action-site-publish) builds the [catalog](https://kings-platform.github.io/KingsActions/) from the release tag with [Actions Atlas](https://github.com/Kings-Products/actions-atlas), at a pinned version, and deploys it to GitHub Pages |

With `none` or the `no-version` label, `release` ends green at its first step with
`released: 'false'` and both `deploy` jobs are skipped.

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

Every PR that is ready for review runs one workflow, `pr.yml`, which calls the graph in `pipeline.yml`.
Nothing runs on a draft, so the check stays absent until the PR is marked ready. `main.yml` calls the
same graph as its `ci` job.

```text
Verify  ->  Tests  ->  Result
```

| Job | What it does |
|---|---|
| `Verify` | `PR title` ([pr-title-check](Action-pr-title-check), live title), `Workflow lint` ([actionlint](Action-actionlint)), `Workflow audit` ([zizmor](Action-zizmor) at `min-severity: low`), `Secret scan` ([gitleaks](Action-gitleaks)), `Dependency review` ([rules](Dependency-review)). The title, the secret scan and the dependency review run on PRs only |
| `Tests` | `compileall` over `actions/` and `python -m unittest discover -s tests` |
| `Result` | [jobs-result](Action-jobs-result) over the two. **`pipeline / Result` is the one check to require** |

| Beside the pipeline | What it does |
|---|---|
| `actions-flow-diff`, a job of `pr.yml` | Comments the drawing of the workflows the PR changes ([actions-flow-diff](Workflow-actions-flow-diff)). Never required |
| `title-recheck.yml` | Re-runs `Verify` when a title edit changes the verdict ([pr-title-recheck](Action-pr-title-recheck)) |
| `wiki-sync-caller.yml` | Publishes the wiki branch of the merged PR ([wiki-sync](Workflow-wiki-sync)) |

The unit tests are standard library only; CI installs PyYAML just for the tests that parse YAML.

## Security checks

- **zizmor.** The default policy is
  [`actions/zizmor/zizmor.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/actions/zizmor/zizmor.yml), explained in
  [Pinning policy](Standards#pinning-policy). A finding that cannot be fixed gets an inline
  `# zizmor: ignore[<rule>]` with the reason in the line above.
- **CodeQL** runs through GitHub's default setup, with no workflow file. What it leaves out is in
  [`.github/codeql-config.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/.github/codeql-config.yml): GitHub reads it
  because the repository's custom property `github-codeql-config-file` has the value
  `./.github/codeql-config.yml`.
- **gitleaks** scans a PR commit by commit: a secret removed later in the same PR was already public, so
  it still fails. What to do with a real or a fake one: [gitleaks](Action-gitleaks#notes).

## Testing locally

```bash
# unit tests (standard library, plus PyYAML)
python -m unittest discover -s tests

# workflow audit
zizmor --offline --config actions/zizmor/zizmor.yml --min-severity low .

# secrets in the commits of your branch
gitleaks git --redact --log-opts="--text --remerge-diff origin/main..HEAD" .
```

Workflows and actions can also be tested with [`act`](https://github.com/nektos/act), which runs the jobs
in a Docker container simulating the runner:

```bash
act -l              # list the jobs
act -j <job>        # run one job
```

Flows that create real artifacts (releases, tags, binaries) are validated in a sandbox fork of the
consumer, never directly in a production repo.

## Approvals

PRs typed `MINOR`, `PATCH` or `NONE` can be merged by the maintainers without extra review. A
`MAJOR` PR needs the owner's approval: it breaks every consumer that moves to the new major.

> [!NOTE]
> This is a maintainer rule, not a GitHub setting: `main` has no branch protection.
