# Workflow: python-module-ci

`Kings-Platform/KingsActions/.github/workflows/python-module-ci.yml@v2`

Checks a Python module on a matrix of Python versions and runners: [python-check](Actions-python#python-check),
optional ruff (`ruff check` and `ruff format --check`), [python-unit-test](Actions-python#python-unit-test)
and an optional package-build smoke test ([python-package-build](Actions-python#python-package-build)).
The checkout has the full history because a version read from git tags needs it. Overview:
[Python modules](Python-modules).

## Inputs

| Name | Default | Description |
|---|---|---|
| `python-versions` | `["3.13"]` | JSON list of Python versions |
| `os` | `["ubuntu-latest"]` | JSON list of runners |
| `working-directory` | `.` | Folder of the project (where `pyproject.toml` lives) |
| `ruff` / `ruff-version` | `false` / pinned | Turns ruff on |
| `install` / `requirements` | `.[test]` / `''` | `pip install` target and an optional requirements file |
| `runner` / `tests-dir` / `pattern` / `pytest-args` | `auto` / `tests` / `test*.py` / `''` | Test runner (`auto` = pytest when importable or configured, else unittest) |
| `qt` | `false` | Qt runtime libraries on Linux and `QT_QPA_PLATFORM=offscreen` |
| `artifacts` | `''` | Glob uploaded only when the tests fail (image diffs) |
| `build-check` | `false` | Builds the package once, without publishing |

## Caller permissions

`contents: read`.

## Usage

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  ci:
    uses: Kings-Platform/KingsActions/.github/workflows/python-module-ci.yml@v2
    with:
      os: '["ubuntu-latest", "macos-latest"]'
      ruff: true
      qt: true                          # Qt runtime libs on Linux + QT_QPA_PLATFORM=offscreen
      artifacts: tests/**/diff_*.png    # uploaded only when the tests fail
      build-check: true                 # builds the package once, without publishing
```
