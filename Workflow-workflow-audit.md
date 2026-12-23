# Workflow: workflow-audit

`Kings-Platform/KingsActions/.github/workflows/workflow-audit.yml@v2`

Audits the caller's workflows and actions with [zizmor](https://docs.zizmor.sh), offline, and
annotates the findings in the PR. Wraps the [zizmor action](Action-zizmor) after a checkout without
persisted credentials.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `min-severity` | No | `'high'` | Lowest severity that fails the job: `informational`, `low`, `medium` or `high`. Findings below it are not reported |
| `config` | No | `''` | zizmor config path. Empty = the repo's own `zizmor.yml` or `.github/zizmor.yml`, else the [default policy](Standards#pinning-policy) bundled with the action |
| `path` | No | `'.'` | Path to audit |
| `version` | No | `'1.33.1'` | zizmor version to install |

## Caller permissions

`contents: read`.

## Usage

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  audit:
    uses: Kings-Platform/KingsActions/.github/workflows/workflow-audit.yml@v2
```

> [!TIP]
> Start at `high` and tighten to `low` once clean. This repo audits itself at `low`.
