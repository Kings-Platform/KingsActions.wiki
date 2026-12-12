# Action: dev-dependency-check

`Kings-Platform/KingsActions/actions/dev-dependency-check@v2`

Fails when a dependency of `pyproject.toml` (`[project].dependencies` and every
`[project.optional-dependencies]` group) pins a pre-release version such as `==1.2.0-dev.3` or
`>=2.0.0.dev1`. It emits one `::error` per offending requirement. With `base-ref` set it skips itself
unless the PR base is guarded, so one call on every PR guards only `main` and `release/*`. Used by the
reusable workflow [dev-dependency-check](Workflow-dev-dependency-check); overview in
[Python modules](Python-modules#dev-dependency-guard).

Only the **version spec** of each requirement is matched, never the package name or extras, so a
package called `devtools` does not trip the default patterns. Needs Python 3.11+ (`tomllib`) and no
checkout step beyond having `pyproject.toml` on disk.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pyproject` | No | `pyproject.toml` | Path of the `pyproject.toml` |
| `patterns` | No | `-dev` and `\.dev\d*` | Regexes, one per line, searched in each version spec. **Replaces** the defaults when set |
| `extra-patterns` | No | `''` | Regexes, one per line, **added** to whatever `patterns` is (e.g. `\.charlie`) |
| `base-ref` | No | `''` | Base branch of the PR (`github.base_ref`). Empty = always check |
| `base-refs` | No | `main` and `release/*` | Base branches (globs, one per line) the check runs for; any other base is skipped with a notice |

## Outputs

None. The step fails when any pre-release pin is found.

## Permissions

None beyond `contents: read` for the checkout the caller already makes.

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- uses: actions/setup-python@v7
  with:
    python-version: '3.13'
- uses: Kings-Platform/KingsActions/actions/dev-dependency-check@v2
  with:
    base-ref: ${{ github.base_ref }}
    extra-patterns: '\.charlie'
```

## Notes

- A PR into a feature branch is skipped, so a feature branch can still depend on a
  [dev build](Dev-releases); the pin has to go before the merge into `main` or `release/*`.
- Use `patterns` to change what counts as a pre-release; use `extra-patterns` to add to it.
