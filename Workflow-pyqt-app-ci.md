# Workflow: pyqt-app-ci

`Kings-Platform/KingsActions/.github/workflows/pyqt-app-ci.yml@v2`

The fast pull request check of a PyQt desktop app. It runs on **one runner the caller pins**
(`runs-on`, e.g. `windows-2025`, where Qt has its real platform) and stops at the first step that
fails, cheapest first. Unlike [python-module-ci](Workflow-python-module-ci) it has no matrix and no
release part.

| Step | What it catches |
|---|---|
| Install (`pip install -e <install>`) | A broken `pyproject.toml`, unsatisfiable or missing dependencies |
| Compile ([python-check](Actions-python#python-check)) | Syntax errors in the package |
| Import every module ([import-all](Actions-pyqt#import-all)) | A missing dependency, a wrong import path, an error at module level, in **any** module, including the ones no test touches |
| Smoke tests ([optional-pytest](Actions-pyqt#optional-pytest)) | The app starting up on the real Qt platform (`PYTHONFAULTHANDLER=1`, `QT_QPA_PLATFORM` unset, killed after `smoke-timeout`) |
| Lint (`ruff check <package>`, pinned version) | Lint errors; off with `ruff: false` |
| Unit tests ([optional-pytest](Actions-pyqt#optional-pytest)) | Failing tests; the smoke folder is left out |

**Bypass.** The smoke and unit-test steps skip with a `::notice::` and succeed when their folder does
not exist (or holds no test), so the workflow can be wired before the tests are written. A folder
that exists is never bypassed: a failing test fails the job.

[app-dev-release](Workflow-app-dev-release) and [app-distribution](Workflow-app-distribution) can run these checks
before their build (`ci: true`), forwarding these inputs by the same names. The workflow is a thin wrapper of the
[pyqt-app-ci action](Actions-pyqt#pyqt-app-ci); [app-distribution](Workflow-app-distribution) calls the action
directly, as steps of its build job.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `runs-on` | Yes | | Runner label, pinned by the caller |
| `package` | Yes | | Importable name of the app package (e.g. `my_app`) |
| `timeout` | No | `15` | Job timeout in minutes |
| `python-version` | No | `''` | Python version. Empty = the one in `.python-version`, else 3.13 |
| `install` | No | `.` | `pip install -e` target; use `.[test]` when the project has a test extra |
| `import-exclude` | No | `''` | Module globs the import check skips, one per line |
| `smoke-tests` | No | `tests/smoke` | Smoke test folder, run on the real Qt platform |
| `smoke-timeout` | No | `300` | Seconds before the smoke tests are killed and fail |
| `tests` | No | `tests` | Unit test folder (the smoke folder is left out) |
| `ruff` | No | `true` | Run `ruff check` on the package |
| `ruff-version` | No | `0.17.7` | Pinned ruff version |

The pip cache is keyed on `pyproject.toml`. The checkout has the full history because a version read
from git tags needs it.

## Caller permissions

`contents: read`.

## Usage

```yaml
# <consumer>/.github/workflows/app-ci.yml
on:
  pull_request:

permissions: {}

jobs:
  ci:
    permissions:
      contents: read
    uses: Kings-Platform/KingsActions/.github/workflows/pyqt-app-ci.yml@v2
    with:
      runs-on: windows-2025
      package: my_app
      install: .[test]                 # `.` when there is no test extra
      import-exclude: |                # modules that must not be imported in CI
        my_app.legacy.*
```

## Notes

- Concurrency: a newer push to a PR replaces its run; on a branch such as `main` a run in progress
  finishes. GitHub still drops a run that is *pending* behind two newer ones.
- Not on the [Delivery graph](Delivery-graph): it only checks, it does not release.
