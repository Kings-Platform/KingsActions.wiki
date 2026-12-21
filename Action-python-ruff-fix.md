# Actions: python-ruff-imports and python-ruff-format

`Kings-Platform/KingsActions/actions/python-ruff-imports@v2` and `Kings-Platform/KingsActions/actions/python-ruff-format@v2`

Two separate fixes with a pinned [Ruff](https://docs.astral.sh/ruff/), for a job that standardizes code and
commits the result. Both read the caller's Ruff config and expect Python set up by the caller.

| Action | Runs | Changes |
|---|---|---|
| `python-ruff-imports` | `ruff check --select I --fix` | Only the import blocks: order and grouping, like isort. Other rules never fail it |
| `python-ruff-format` | `ruff format` | The whole file, Black-compatible: quotes, spacing, line breaks, trailing commas |

Ruff wraps a long import one name per line; isort's grid style has no Ruff equivalent. A project that wants
the grid keeps `python-isort-imports`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Path to fix |
| `version` | No | `'0.17.7'` | Ruff version to install |

## Outputs

| Name | Description |
|---|---|
| `changed` | `'true'` when the step changed any file |
| `count` | Files this step changed; a file an earlier step already changed is not counted again |

## Usage

```yaml
- id: imports
  uses: Kings-Platform/KingsActions/actions/python-ruff-imports@v2
- id: format
  if: ${{ inputs.format }}
  uses: Kings-Platform/KingsActions/actions/python-ruff-format@v2
```
