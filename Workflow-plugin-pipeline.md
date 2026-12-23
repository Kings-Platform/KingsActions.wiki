# Workflow: plugin-pipeline

`Kings-Platform/KingsActions/.github/workflows/plugin-pipeline.yml@v2`

The whole PR pipeline of a Claude Code plugin repository as one graph, in one workflow. Supersedes
[plugin-ci](Workflow-plugin-ci), [pr-title](Workflow-pr-title), [workflow-audit](Workflow-workflow-audit)
and the PR-triggered use of [plugin-eval](Workflow-plugin-eval) for plugin repos. Overview:
[Claude Code plugins](Claude-Code-plugins).

#### Index

- [Graph](#graph)
- [The eval spends quota](#the-eval-spends-quota)
- [The required check](#the-required-check)
- [What stays outside the graph](#what-stays-outside-the-graph)
- [Inputs](#inputs)
- [Caller permissions](#caller-permissions)
- [Usage](#usage)
- [Migrating](#migrating-from-plugin-ci-plugin-eval-pr-title-and-workflow-audit)

## Graph

```text
Verify ─┬─>  Eval (<plugin>) ...  ->  Result  ->  Self-update
Python ─┘
```

| Job | What it does |
|---|---|
| `Verify` (Linux) | Steps `PR title` (PR events), `Setup Node`, `Install Claude Code`, `Validate plugins`, `Lint plugins`, `Workflow audit`, `Secret scan` (PR events, the [gitleaks](Action-gitleaks) action; no input turns it off), `Dependency review` (PR events, high and critical only, in any scope; see [Dependency review](Dependency-review)), `Eval scope`. Each runs after a successful checkout even if an earlier one failed; the job fails if any did |
| `Python` | In parallel with `Verify`: calls [python-quality](Workflow-python-quality) (Ruff with `python-lint`, then the `python-tests` folder) |
| `Eval (<plugin>)` | Matrix over `plugins`, `needs: [Verify, Python]`, runs only when `Eval scope` said `true`. Each leg calls [plugin-eval](Workflow-plugin-eval) (cost ceiling, usage report, artifact) |
| `Result` | `if: always()`; runs [jobs-result](Action-jobs-result) over `toJSON(needs)` with `allow-skipped: eval`. `Eval` may be skipped; anything else not green is red |
| `Self-update` | After a green `Result`, on a PR: merges a CI-only PR of the Kings Agent when the caller passes `actions-bot-private-key` ([self-update](Workflow-self-update)). Never a required check |

## The eval spends quota

[eval-scope](Actions-plugins#eval-scope) lets it run only for a `pull_request`, when input `eval` is
`true`, the PR is not a draft, comes from the same repository and changes a file matching
`eval-paths` (read through the API: no history checkout, no `paths:` filter on the workflow). A skipped
`Eval` keeps `Result` green; one skipped because `Verify` failed leaves `Verify` red, and a cancelled
one is red. A newer push cancels the run, eval included. The caller listens to `opened`, `synchronize`,
`reopened` and `ready_for_review`. On a push (the release) there is no eval.

## The required check

Require only `<caller job id> / Result` (for a caller job `pipeline`: `pipeline / Result`). The eval
legs show as `pipeline / Eval (<plugin>) / eval`. Do not use `paths:` filters on the calling workflow: a required check
that never starts blocks the PR.

## What stays outside the graph

- **The labeler.** It needs `pull-requests: write`, which the pipeline never asks for. Keep it as an
  extra job of the same `pr.yml`: it runs in parallel, is not part of `Result`, and the workflow still
  fires once per PR.
- **The release.** `release.yml` calls the same pipeline first (a `ci` job), then `plugin-release`
  with `ci: false`; the `PR title`, `Secret scan`, `Dependency review` and `Eval scope` steps are skipped on a push.
- **The title recheck.** Same as for scripts: [`pr-title-recheck`](Workflow-pr-title-recheck)
  on `pull_request: edited` re-runs `Verify` (and with it `Eval`, which runs only if it is now in
  scope and Verify turned green) when the title's validity changed. Re-running the `Verify` job of a
  called workflow through the API works and re-runs its dependents.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `strict` / `python-tests` | `true` / `tests` | Same as [`plugin-ci`](Workflow-plugin-ci) |
| `python-lint` / `python-format` | `false` / `false` | Ruff lint, and the `ruff format --check` too, in the `Python` job |
| `pr-title` | `true` | Turns the `PR title` step on (pull_request events only) |
| `pr-title-pattern` / `pr-title-none-keyword` / `pr-title-no-version-label` | `''` / `NONE` / `no-version` | The `pr-title-check` inputs of the same name |
| `audit` | `true` | Turns the `Workflow audit` step off with `false` |
| `audit-min-severity` / `audit-config` | `high` / `''` | The `zizmor` inputs `min-severity` and `config` |
| `eval` | `false` | Turns the `Eval` jobs on. It spends quota, so it is opt-in |
| `eval-paths` | `''` | Globs (one per line; `*` stays inside a folder, `**` crosses) of the files that justify an eval. Empty = any changed file |
| `plugins` | `["."]` | JSON list of plugin directories, one `Eval` job each |
| `eval-max-cost-usd` / `eval-threshold` / `eval-case` / `eval-tag` / `eval-ablation` / `eval-runs` / `eval-model` / `eval-judge-model` | `2` / `''` / `''` / `''` / `none` / `1` / `''` / `''` | The [`plugin-eval`](Workflow-plugin-eval) inputs `max-cost-usd`, `threshold`, `case`, `tag`, `ablation`, `runs`, `model` and `judge-model`; the cost ceiling is per plugin |
| secret `private-names` | none | `plugin-lint` names; skipped when unset |
| secrets `anthropic-api-key` / `claude-code-oauth-token` | none | The eval credential: one of them, or both and [the variable chooses](Workflow-plugin-eval#plan-or-api-credit) |
| secret `actions-bot-private-key` | none | Turns the [`Self-update`](Workflow-self-update) job on; without it nothing is merged |

## Caller permissions

`contents: read` and `pull-requests: read` on the calling job, in the PR workflow and in the release
workflow that calls it on push: a called workflow cannot hold more than its caller.

## Usage

```yaml
# .github/workflows/pr.yml
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
permissions: {}
jobs:
  pipeline:
    permissions:
      contents: read
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/plugin-pipeline.yml@v2
    with:
      audit-min-severity: low
      eval: true
      eval-paths: plugins/**
      plugins: '["plugins/kings-core", "plugins/kings-swift"]'
      eval-max-cost-usd: '10'
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}
      claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  label:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/labeler@v7
        with:
          sync-labels: true
```

Pair it with [pr-title-recheck](Workflow-pr-title-recheck#usage) so a title edit re-checks the title. If the repo
overrides `pr-title-pattern`, `pr-title-none-keyword` or `pr-title-no-version-label`, pass the same values to the
recheck. An eval by hand is a separate workflow: [plugin-eval](Workflow-plugin-eval#usage).

The release workflow calls the same pipeline as its `ci` job, then [plugin-release](Workflow-plugin-release) with
`ci: false`:

```yaml
# <consumer>/.github/workflows/release.yml
name: release
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      release-type:
        type: choice
        options: [patch, minor, major]
      plugins:
        description: Plugin names (empty = all)
        type: string
        default: ''
permissions: {}
jobs:
  ci:
    permissions:
      contents: read
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/plugin-pipeline.yml@v2
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}
  release:
    needs: ci
    permissions:
      contents: write
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/plugin-release.yml@v2
    with:
      ci: false
      suffixes: |
        kings-core=core
        kings-swift=swift
      release-type: ${{ inputs.release-type }}
      plugins: ${{ inputs.plugins }}
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Migrating from plugin-ci, plugin-eval, pr-title and workflow-audit

1. Add `pr.yml` (above) and [`title-recheck.yml`](Workflow-pr-title-recheck#usage) (the `with:` of `pr.yml` carries what `eval.yml` had:
   the plugin list as `plugins`, the `paths:` as `eval-paths`, the cost ceiling), switch `release.yml`
   to the `ci` job plus `plugin-release` with `ci: false`, and reduce `eval.yml` to the manual
   `workflow_dispatch` one. Keep the `label` job in `pr.yml` and delete `labels.yml`.
2. Delete `pre-merge.yml`, `pr-title.yml` and `workflow-audit.yml`. The eval's old `run-eval` label
   trigger is gone: push, or mark the PR ready, to run it again (or run `eval.yml` by hand).
3. Change the **required checks** of the ruleset: remove `plugins / ...` (`plugin-ci`), `pr-title` and
   `audit / audit`, add `pipeline / Result`. The migration PR's own run produces the new check, so add
   it there while the old ones still pass; once merged, remove the old names (open PRs need a rebase
   onto the new workflows to produce `pipeline / Result`).
4. Check the graph on a PR: break the title, fix it (no push) and watch `Verify` re-run; open a
   draft and see `Eval` skipped with `Result` green; mark it ready and see the eval run.
