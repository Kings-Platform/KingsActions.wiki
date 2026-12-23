# Workflow: plugin-eval

`Kings-Platform/KingsActions/.github/workflows/plugin-eval.yml@v2`

Runs `claude plugin eval` on one plugin with a hard cost ceiling and uploads the report as an
artifact. Every run, even one stopped by the ceiling or a failing score, ends with a usage report
([plugin-eval-usage](Actions-plugins#plugin-eval-usage)). It **spends API credit**: needs the secret
`anthropic-api-key` or `claude-code-oauth-token`, and the caller decides when it runs. [plugin-pipeline](Workflow-plugin-pipeline) calls it once per plugin for PRs; call it directly for a manual-only eval.

## Inputs

| Name | Default | Description |
|---|---|---|
| `plugin` | `.` | Plugin directory |
| `max-cost-usd` | `2` | Hard cost ceiling in USD |
| `threshold` | `''` | Fail when any case scores below this (0..1); empty = the CLI default |
| `case` / `tag` | `''` | Case name glob / case tags; empty = every case |
| `ablation` | `none` | `none` runs only the with-plugin arm; `with-without` also runs without the plugin |
| `runs` | `1` | Runs per case |
| `model` / `judge-model` | `''` | Models of the agent and the judge; empty = the CLI default |

## Plan or API credit

[plugin-eval](Workflow-plugin-eval), [docs-eval](Workflow-docs-eval) and [plugin-pipeline](Workflow-plugin-pipeline)
take both credentials and use one:

| `CLAUDE_BILLING` (repository or organization **variable**) | Credential used | Who pays |
|---|---|---|
| unset, or anything but `api` | `claude-code-oauth-token`; without it, `anthropic-api-key` | The Claude plan's usage limits |
| `api` | `anthropic-api-key` | The API credit of its Console organization |

Pass both secrets once and change the variable to switch; no workflow changes. With `api` and no API
key the eval fails, it never falls back to the plan.

## Caller permissions

`contents: read`.

## Usage

```yaml
# <consumer>/.github/workflows/eval.yml (manual only)
name: eval
on:
  workflow_dispatch:
    inputs:
      plugin:
        description: Plugin directory
        type: string
        default: plugins/kings-core
      max-cost-usd:
        type: string
        default: '10'
permissions: {}
jobs:
  eval:
    permissions:
      contents: read
    uses: Kings-Platform/KingsActions/.github/workflows/plugin-eval.yml@v2
    with:
      plugin: ${{ inputs.plugin }}
      max-cost-usd: ${{ inputs.max-cost-usd }}
      ablation: none      # default; 'with-without' also runs each case without the plugin
      runs: '1'           # runs per case
      model: ''           # agent model, empty = CLI default
      judge-model: ''     # judge model, empty = CLI default
    secrets:
      claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

> [!WARNING]
> Every run spends credit. Trigger it by hand (`workflow_dispatch`) or from a label such as `run-eval`
> (`on: pull_request: types: [labeled]` with `if: github.event.label.name == 'run-eval'`), never on every push.
