# Workflow: docs-eval

`Kings-Platform/KingsActions/.github/workflows/docs-eval.yml@v2`

Checks whether an AI finds and applies the rules of a docs repository by reading only its files. For
each YAML case, Claude answers the question with `Read`, `Grep` and `Glob` over a copy of the repo without the cases, and a judge
model checks the answer against the expected points. Spends API credit (or the plan's limit, with an
OAuth token). The work is done by the [docs-eval](Action-docs-eval) action. Overview:
[Docs repositories](Docs-repositories#docs-eval).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `model` | No | `haiku` | Model that answers; `sonnet` is the stronger, costlier option |
| `judge-model` | No | `haiku` | Model that judges the answers |
| `runs` | No | `3` | Answer-and-judge runs per case |
| `min-pass` | No | `2` | Passing runs a case needs |
| `parallel` | No | `4` | Cases evaluated at the same time |
| `cases-dir` | No | `evals` | Directory with the case files (`*.yaml`) |
| `changed-only` | No | `true` | On a pull request, run only the cases whose sources or case file changed |
| `max-cost-usd` | No | `2` | Hard cost ceiling in USD |
| `fail-on-error` | No | `false` | Fail the job when a case fails or the ceiling is reached; otherwise only report |

## Secrets

| Name | Description |
|---|---|
| `claude-code-oauth-token` | Claude Code OAuth token (this or `anthropic-api-key`) |
| `anthropic-api-key` | Anthropic API key |

Pass one, or both and choose with the variable `CLAUDE_BILLING`:
[Plan or API credit](Workflow-plugin-eval#plan-or-api-credit).

## Caller permissions

`contents: read`.

## Usage

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  eval:
    uses: Kings-Platform/KingsActions/.github/workflows/docs-eval.yml@v2
    with:
      model: sonnet  # opt-in; haiku by default
    secrets:
      claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

## Case file

```yaml
- id: flow-no-evidence
  area: fluxo
  question: Quando posso usar a label no-evidence num PR?
  expected:              # points the answer must state
    - Só em PRs do tipo CI ou Docs
  sources:               # docs that must be enough to answer (globs)
    - fluxo/**/*.md
```

## Notes

- A case whose `sources` match no file is **skipped**, not failed: it waits for the docs to exist.
- With `changed-only`, a case runs when one of its sources or its own case file changed in the PR;
  outside a pull request every case runs.
- A case passes when at least `min-pass` of its `runs` pass; a run passes only when every expected
  point is stated (the judge's points, not just its verdict). A paraphrase passes, a contradiction fails.
- The ceiling is checked before each call; cases left out are reported `not-run`.
- Results go to the job summary (one row per case, with cost) and to the `docs-eval-report` artifact.

> [!WARNING]
> Every run spends credit. Keep the trigger narrow (a PR touching the docs or the cases) and prefer `haiku`.
