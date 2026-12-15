# Actions: PyQt checks

The actions behind [pyqt-app-ci](Workflow-pyqt-app-ci), each usable on its own.

#### Index

- [import-all](#import-all)
- [optional-pytest](#optional-pytest)
- [pyqt-app-ci](#pyqt-app-ci)

## import-all

`Kings-Platform/KingsActions/actions/import-all@v2`

Imports every module of a Python package in the current interpreter and fails when any import
raises, printing each traceback in its own log group. It catches what compiling cannot: a missing
dependency, a wrong import path, an error at module level. A `SystemExit` at module level counts as a
failure too, and the run goes on to the next module.

- The modules are the `.py` files of the package folder on disk. `*.__main__` modules are always
  skipped, because importing one starts the app.
- The package must be installed, or importable from `working-directory` (which is added to
  `sys.path`).

| Input | Required | Default | Description |
|---|---|---|---|
| `package` | Yes | | Importable package name, e.g. `my_app` |
| `exclude` | No | `''` | Module-name globs to skip, one per line (e.g. `my_app.legacy.*`) |
| `qt-platform` | No | `''` | Value for `QT_QPA_PLATFORM` (e.g. `offscreen`). Empty = the variable is left alone |
| `working-directory` | No | `.` | Folder the package lives in, relative to the workspace |

Needs Python set up first (the step calls `python`).

```yaml
- uses: Kings-Platform/KingsActions/actions/import-all@v2
  with:
    package: my_app
    exclude: |
      my_app.legacy.*
```

## optional-pytest

`Kings-Platform/KingsActions/actions/optional-pytest@v2`

Runs pytest on a folder when it exists and holds tests; otherwise it skips with a `::notice::` and
succeeds, so a project can wire the step before it has any tests. A run that fails, or hits the
timeout, fails the step. Skipped when the path does not exist, or when pytest collects no test (exit
code 5). pytest is installed when it is missing.

| Input | Required | Default | Description |
|---|---|---|---|
| `path` | Yes | | Folder or file to run, relative to `working-directory` |
| `ignore` | No | `''` | Paths to leave out (`--ignore`), one per line |
| `timeout` | No | `600` | Seconds before the run is killed and fails. `0` = none |
| `args` | No | `''` | Extra pytest arguments, e.g. `-x -q` |
| `qt-platform` | No | `''` | Value for `QT_QPA_PLATFORM` (e.g. `offscreen`). Empty = the variable is **removed**, so Qt uses the real platform |
| `working-directory` | No | `.` | Folder the paths are relative to |

The empty `qt-platform` is deliberate: a smoke test exists to run on the real platform, and an
inherited `offscreen` would hide its bugs.

```yaml
- uses: Kings-Platform/KingsActions/actions/optional-pytest@v2
  with:
    path: tests/smoke
    timeout: '300'
```

## pyqt-app-ci

`Kings-Platform/KingsActions/actions/pyqt-app-ci@v2`

The checks of [pyqt-app-ci](Workflow-pyqt-app-ci) as steps: Python setup, install, compile, import every
module, smoke tests, ruff and unit tests, in that order. The caller does the checkout (with the full
history when the version comes from git tags). Used by the `pyqt-app-ci` workflow and by
[app-distribution](Workflow-app-distribution), so both run the very same checks.

| Input | Required | Default | Description |
|---|---|---|---|
| `package` | Yes | | Importable name of the app package |
| `python-version` | No | `''` | Empty = the one in `.python-version`, else 3.13 |
| `install` | No | `.` | `pip install -e` target |
| `import-exclude` | No | `''` | Module globs the import check skips, one per line |
| `smoke-tests` | No | `tests/smoke` | Smoke test folder, skipped when it does not exist |
| `smoke-timeout` | No | `300` | Seconds before the smoke tests are killed |
| `tests` | No | `tests` | Unit test folder, skipped when it does not exist |
| `ruff` | No | `true` | `'true'` runs `ruff check` on the package |
| `ruff-version` | No | `0.17.7` | Pinned ruff version |
