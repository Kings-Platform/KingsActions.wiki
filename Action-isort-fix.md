# Action: isort-fix

`Kings-Platform/KingsActions/actions/isort-fix@v2`

Sorts Python imports with isort (`isort==9.0.2`) and reports how many files changed. Python must be
set up beforehand.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Path to run isort on |

## Outputs

| Name | Description |
|---|---|
| `changed` | `'true'` when isort changed any file |
| `count` | Number of changed files |

## Usage

```yaml
- uses: actions/setup-python@v7
  with:
    python-version: '3.13'
- id: isort
  uses: Kings-Platform/KingsActions/actions/isort-fix@v2
```

Meant for a code-standardization job of the caller's organization, which commits the result.
