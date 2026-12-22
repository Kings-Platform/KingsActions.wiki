# Workflow: plugin-pipeline

`Kings-Platform/KingsActions/.github/workflows/plugin-pipeline.yml@v2`

The whole PR pipeline of a Claude Code plugin repository as one graph, in one workflow. Supersedes
[plugin-ci](Workflow-plugin-ci), [pr-title](Workflow-pr-title), [workflow-audit](Workflow-workflow-audit)
and the PR-triggered use of [plugin-eval](Workflow-plugin-eval) for plugin repos. Overview and migration:
[README](https://github.com/Kings-Platform/KingsActions#one-workflow-per-pr-1).

## Graph

```text
Verify ─┬─>  Eval (<plugin>) ...  ->  Result
Python ─┘
```

| Job | What it does |
|---|---|
| `Verify` (Linux) | Steps `PR title` (PR events), `Setup Node`, `Install Claude Code`, `Validate plugins`, `Lint plugins`, `Workflow audit`, `Secret scan` (PR events, the [gitleaks](Action-gitleaks) action; no input turns it off), `Dependency review` (PR events, high and critical only, in any scope; see [the README](https://github.com/Kings-Platform/KingsActions#a-red-dependency-review)), `Eval scope`. Each runs after a successful checkout even if an earlier one failed; the job fails if any did |
| `Python` | In parallel with `Verify`: calls [python-quality](Workflow-python-quality) (Ruff with `python-lint`, then the `python-tests` folder) |
| `Eval (<plugin>)` | Matrix over `plugins`, `needs: [Verify, Python]`, runs only when `Eval scope` said `true`. Each leg calls [plugin-eval](Workflow-plugin-eval) (cost ceiling, usage report, artifact) |
| `Result` | `if: always()`; runs [jobs-result](Action-jobs-result) over `toJSON(needs)` with `allow-skipped: eval`. `Eval` may be skipped; anything else not green is red |

## The eval spends quota

[eval-scope](Actions-plugins#eval-scope) lets it run only for a `pull_request`, when input `eval` is
`true`, the PR is not a draft, comes from the same repository and changes a file matching
`eval-paths` (read through the API: no history checkout, no `paths:` filter on the workflow). A skipped
`Eval` keeps `Result` green; one skipped because `Verify` failed leaves `Verify` red, and a cancelled
one is red. A newer push cancels the run, eval included. The caller listens to `opened`, `synchronize`,
`reopened` and `ready_for_review`. On a push (the release) there is no eval.

## The required check

Require only `<caller job id> / Result` (for a caller job `pipeline`: `pipeline / Result`). The eval
legs show as `pipeline / Eval (<plugin>) / eval`. Do not use `paths:` filters on the calling workflow.

## Inputs

`strict` (`true`) and `python-tests` (`tests`) as [plugin-ci](Workflow-plugin-ci), now run by the `Python` job; `python-lint` (`false`) and
`python-format` (`false`) turn on Ruff there; `pr-title` (`true`),
`pr-title-pattern`, `pr-title-none-keyword`, `pr-title-no-version-label`; `audit` (`true`),
`audit-min-severity` (`high`), `audit-config`; `eval` (`false`), `eval-paths` (`''` = any change),
`plugins` (`["."]`), `eval-max-cost-usd` (`2`), `eval-threshold`, `eval-case`, `eval-tag`,
`eval-ablation` (`none`), `eval-runs` (`1`), `eval-model`, `eval-judge-model`.

Secrets: `private-names` (optional), `anthropic-api-key` or `claude-code-oauth-token` (for the eval).

## Caller permissions

`contents: read` and `pull-requests: read` on the calling job, in the PR workflow and in the release
workflow that calls it on push. The labeler needs `pull-requests: write`: keep it as an extra job of
the consumer's own `pr.yml`.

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

Pair it with [pr-title-recheck](Workflow-pr-title-recheck) so a title edit re-checks the title, and call
it as the `ci` job of the release workflow, followed by [plugin-release](Workflow-plugin-release) with
`ci: false`.
