# Workflow: python-quality

`Kings-Platform/KingsActions/.github/workflows/python-quality.yml@v2`

The Python checks of any repo type as one `Python` job: [python-ruff-lint](Action-python-ruff-lint) lint (and optionally
format) with the repo's own Ruff config, then the `unittest` folder. A pipeline calls it as a job, in
parallel with its own checks; another language gets its own `<lang>-quality` workflow in the same shape.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `tests` | No | `'tests'` | Folder for `unittest discover`, run when it holds `.py` files. Empty = skip |
| `lint` | No | `false` | Lint with Ruff, using the repo's `ruff.toml`, `.ruff.toml` or `[tool.ruff]` |
| `format` | No | `false` | With `lint`, also fail on files `ruff format` would change |

## Usage

```yaml
jobs:
  python:
    permissions:
      contents: read
    uses: Kings-Platform/KingsActions/.github/workflows/python-quality.yml@v2
    with:
      lint: true
```

## Notes

- Ruff and Tests both run once the checkout worked, so one run shows every problem.
- The rules are the repo's: the workflow bundles no Ruff policy and no coverage floor.
