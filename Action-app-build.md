# Action: app-build

`Kings-Platform/KingsActions/actions/app-build@v2`

Builds the app `.exe` on a **Windows** runner: sets up Python, restores the Nuitka cache (clearing it
first when asked), runs the repo's build script ([build](Action-build)) and Nuitka
([nuitka](Action-nuitka)). Shared by [app-distribution](Workflow-app-distribution) and
[app-dev-release](Workflow-app-dev-release) so the build is always the same. The caller does the checkout.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `mode` | No | `'onefile'` | `onefile` builds a single `.exe`; `standalone` builds the folder `dist/<app-name>` with `<app-name>.exe` and its dependencies inside |
| `clear-cache` | No | `'false'` | `'true'` clears the Nuitka cache before running (clean rebuild) |
| `python-version` | No | `'3.13'` | Python version used in the build |
| `build-args` | No | `''` | Argument passed to the repo's build script (e.g. a `pyproject.toml` extras group) |
| `plugins` | No | `''` | Space-separated Nuitka plugins (e.g. `pyqt6`) |
| `console-mode` | No | `'disable'` | `--windows-console-mode`: `disable`, `attach`, `force` or `hide` |
| `include-data-dir` | No | `''` | Space-separated `<source>=<target>` dirs; `{entry}` = entry module name |
| `include-package-data` | No | `''` | Space-separated packages whose data files to embed (e.g. `tzdata`) |
| `extra-args` | No | `''` | Extra Nuitka arguments, shell-quoted, appended before the entry module |

## Outputs

| Name | Description |
|---|---|
| `company` | Company name (`__company__` of the entry module) |
| `exe-path` | Path of the generated `.exe` (inside the folder in `standalone` mode) |
| `dist-path` | `standalone`: the folder `dist/<app-name>`. `onefile`: the folder that holds the `.exe` |
| `app-name` | App name (`__app_name__` of the entry module) |

## Permissions

`contents: read`; `actions: write` only when `clear-cache` is `'true'` (it calls
[actions-cache-clear](Action-git#actions-cache-clear) with `github.token`).

## Usage

```yaml
jobs:
  build:
    runs-on: windows-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - id: build
        uses: Kings-Platform/KingsActions/actions/app-build@v2
        with:
          plugins: pyqt6
```

## Notes

- Cache key: `nuitka-<runner.os>-<hash of **/pyproject.toml>`, path `.nuitka-cache`. On a clean
  rebuild the `restore-keys` prefix is dropped, so it never falls back to an older entry.
