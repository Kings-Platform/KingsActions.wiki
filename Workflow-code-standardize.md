# Workflow: code-standardize

`Kings-Platform/KingsActions/.github/workflows/code-standardize.yml@v2`

Sorts Python imports with [isort-fix](Action-isort-fix), updates the graphify graph with
[graphify-update](Action-graphify-update), emits a summary notice and commits the result with
[commit-bot](Action-git#commit-bot) (`chore: isort + graphify [skip ci]`). Python 3.13.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Path to standardize |

## Caller permissions

`contents: write`.

## Usage

```yaml
on:
  push:
    branches: [develop]

permissions:
  contents: write

jobs:
  standardize:
    uses: Kings-Platform/KingsActions/.github/workflows/code-standardize.yml@v2
```

> [!WARNING]
> It pushes a commit to the checked-out branch: run it on a branch event, not on a `pull_request`
> (a detached merge ref). The push uses the default token, so it does not trigger other workflows.
