# Action: check-version

`Kings-Platform/KingsActions/actions/check-version@v2`

Compares the `[project] version` of `pyproject.toml` with the latest published release and reports
whether it changed. Drafts and pre-releases do not count; tags with and without a `v` prefix are
compared together.

## Inputs

None.

## Outputs

| Name | Description |
|---|---|
| `changed` | `'true'` when the version is greater than the latest release |
| `version` | Current version (`x.y.z`) |

## Permissions

`contents: read` and `GH_TOKEN` in the step's environment (it runs `gh release list`).

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- id: check
  uses: Kings-Platform/KingsActions/actions/check-version@v2
  env:
    GH_TOKEN: ${{ github.token }}
```

## Notes

- Fails when `pyproject.toml` has no `version = "x.y.z"` under `[project]`.
- Fails when the release list cannot be read: an error is never treated as "no release yet", which
  would publish a duplicate.
