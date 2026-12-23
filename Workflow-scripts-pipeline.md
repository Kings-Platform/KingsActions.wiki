# Workflow: scripts-pipeline

`Kings-Platform/KingsActions/.github/workflows/scripts-pipeline.yml@v2`

The whole PR pipeline of a script repository as one graph, in one workflow. Supersedes
[scripts-ci](Workflow-scripts-ci), [pr-title](Workflow-pr-title) and [workflow-audit](Workflow-workflow-audit)
for script repos. Overview: [Script repositories](Script-repositories).

#### Index

- [Graph](#graph)
- [The required check](#the-required-check)
- [What stays outside the graph](#what-stays-outside-the-graph)
- [Inputs](#inputs)
- [Caller permissions](#caller-permissions)
- [Usage](#usage)
- [Migrating](#migrating-from-scripts-ci-pr-title-and-workflow-audit)

## Graph

```text
Verify  ->  Tests (<os>) ...  ->  Result  ->  Self-update
```

| Job | What it does |
|---|---|
| `Verify` (Linux) | Steps `PR title` (PR events), `Shell lint`, `Text guard`, `Extra script`, `Workflow audit`, `Secret scan` (PR events, the [gitleaks](Action-gitleaks) action; no input turns it off), `Dependency review` (PR events, high and critical only, in any scope; see [Dependency review](Dependency-review)). Each runs after a successful checkout even if an earlier one failed; the job fails if any did |
| `Tests (<os>)` | Matrix over `os`, `needs: Verify`. Steps `Shell syntax` (non-Linux only), `Bats`, `Python`, `Node`, `Extra script` (non-Linux only) |
| `Result` | `if: always()`; runs [jobs-result](Action-jobs-result) over `toJSON(needs)`. Green only if every job succeeded; skipped counts as red |
| `Self-update` | After a green `Result`, on a PR: merges a CI-only PR of the Kings Agent when the caller passes `actions-bot-private-key` ([self-update](Workflow-self-update)). Never a required check |

## The required check

Require only `<caller job id> / Result` (for a caller job `pipeline`: `pipeline / Result`). Do not use
`paths:` filters on the calling workflow: a required check that never starts blocks the PR.
The other jobs need no rule, so adding or renaming a matrix leg never touches the ruleset.

## What stays outside the graph

- **Release.** It runs on `push` to `main` and calls the same pipeline first (`needs: ci`, as in the
  [delivery graph](Delivery-graph)); the `PR title` step is skipped there and `pr-title-check`
  reads the squash subject instead.
- **The title recheck.** Editing a PR title does not start the PR workflow, and a re-run would reuse the old
  event payload. `PR title` therefore reads the title live through the API (`live-title`), and
  [pr-title-recheck](Workflow-pr-title-recheck), on `pull_request: edited`, re-runs `Verify` and its dependents
  only when the title's validity changed. A body edit never re-runs `Verify`. It shows red only when the API
  fails.

## Inputs

| Input | Default | What it does |
|---|---|---|
| everything of [`scripts-ci`](Workflow-scripts-ci) | same | Same names, defaults and meaning, except that `shell-lint` runs once in `Verify` on Linux |
| `pr-title` | `true` | Turns the `PR title` step on (pull_request events only) |
| `pr-title-pattern` / `pr-title-none-keyword` / `pr-title-no-version-label` | `''` / `NONE` / `no-version` | The `pr-title-check` inputs of the same name |
| `audit` | `true` | Turns the `Workflow audit` step off with `false` |
| `audit-min-severity` / `audit-config` | `high` / `''` | The `zizmor` inputs `min-severity` and `config` |
| secret `private-names` | none | `text-guard` names; skipped when unset |
| secret `actions-bot-private-key` | none | Turns the [`Self-update`](Workflow-self-update) job on; without it nothing is merged |

## Caller permissions

`contents: read` and `pull-requests: read` on the calling job, in both the PR workflow and the
release workflow that calls it on push. A called workflow cannot hold more than its caller: a missing
grant fails the run at startup, even on a push, where the title step is skipped.

## Usage

```yaml
# .github/workflows/pr.yml
on:
  pull_request:
    branches: [main]
permissions: {}
jobs:
  pipeline:
    permissions:
      contents: read
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/scripts-pipeline.yml@v2
    with:
      bash32-portable: true
      forbid-echo-e: true
      shebang: '^#!/bin/bash$'
      bats-tests-dir: tests
      python-tests-dir: tests
      node: true
      node-check-paths: Scripts
      extra-script: tests/ci/repo-checks.sh
      audit-min-severity: low
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}
```

Pair it with [pr-title-recheck](Workflow-pr-title-recheck#usage) so a title edit re-checks the title. If the repo
overrides the title `pattern`, `none-keyword` or `no-version-label`, pass the same values to the recheck.

The release workflow calls the same pipeline first:

```yaml
# <consumer>/.github/workflows/release.yml (the ci job; the release job stays as it is)
on:
  push:
    branches: [main]
permissions: {}
jobs:
  ci:
    permissions:
      contents: read
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/scripts-pipeline.yml@v2
    with:
      # the same `with:` and secrets as pr.yml
      bash32-portable: true
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}
  release:
    needs: ci
    # ...
```

## Migrating from scripts-ci, pr-title and workflow-audit

1. Add `pr.yml` (above) and [`title-recheck.yml`](Workflow-pr-title-recheck#usage), and switch the `ci` job of `release.yml` to
   `scripts-pipeline` (same `with:`; add `pull-requests: read`; set `audit-min-severity` to what
   `workflow-audit` used).
2. Delete the old `ci.yml` (or keep it only if something else calls it), `pr-title.yml` and
   `workflow-audit.yml`. `release.yml` no longer needs `ci.yml` with `workflow_call`.
3. Change the **required checks** of the ruleset: remove `scripts / ...` (one per runner),
   `pr-title` and `audit / audit`, add `pipeline / Result`. The migration PR's own run produces the new
   check, so add it there while the old ones still pass; once merged, remove the old names (open PRs
   need a rebase onto the new workflows to produce `pipeline / Result`).
4. Check the graph on a PR: break the title, fix it (no push) and watch `Verify` re-run.
