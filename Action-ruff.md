# Action: ruff

`Kings-Platform/KingsActions/actions/ruff@v2`

Installs a pinned [Ruff](https://docs.astral.sh/ruff/) and lints the caller's Python, with GitHub
annotations; optionally checks the formatting too. Used by
[plugin-pipeline](Workflow-plugin-pipeline) when `python-lint` is on.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Path to lint, relative to the caller's checkout |
| `format` | No | `'false'` | Also fail when `ruff format --check` would reformat a file |
| `version` | No | `'0.17.7'` | Ruff version to install |

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- uses: Kings-Platform/KingsActions/actions/ruff@v2
  with:
    format: 'true'
```

## Notes

- **The rules are the caller's.** Ruff reads the repo's own `ruff.toml`, `.ruff.toml` or
  `[tool.ruff]` in `pyproject.toml`; the action bundles no policy. Without a config, Ruff's
  defaults apply.
- Lint and format both run, so one log shows every problem; the step fails if either fails.
