# Workflow: dev-dependency-check

`Kings-Platform/KingsActions/.github/workflows/dev-dependency-check.yml@v2`

Fails a PR when `pyproject.toml` pins a pre-release dependency (`-dev`, `.devN`, or caller patterns).
Call it on every PR: it reads `github.base_ref` itself and does nothing unless the base is in
`base-refs` (`main` and `release/*` by default). Checks out, sets up Python 3.13 and runs the
[dev-dependency-check](Action-dev-dependency-check) action. Overview:
[Python modules](Python-modules#dev-dependency-guard).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pyproject` | No | `pyproject.toml` | Path of the `pyproject.toml` |
| `patterns` | No | `-dev` and `\.dev\d*` | Regexes (one per line) replacing the default ones |
| `extra-patterns` | No | `''` | Regexes (one per line) added to `patterns` |
| `base-refs` | No | `main` and `release/*` | PR base branches (globs, one per line) the check runs for |

## Caller permissions

`contents: read`.

## Usage

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  dev-dependency-check:
    uses: Kings-Platform/KingsActions/.github/workflows/dev-dependency-check.yml@v2
    with:
      extra-patterns: '\.charlie'     # added to the defaults; `patterns` would replace them
```

## Notes

- There is no `base-ref` input: the workflow passes `github.base_ref` itself, so it only makes sense on
  `pull_request` triggers.
- The job has `contents: read` only and the checkout keeps no credentials.
