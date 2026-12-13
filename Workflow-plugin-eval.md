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

## Caller permissions

`contents: read`.

> [!WARNING]
> Trigger it by hand (`workflow_dispatch`) or from a label such as `run-eval`, never on every push.
