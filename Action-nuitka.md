# Action: nuitka

`Kings-Platform/KingsActions/actions/nuitka@v2`

Builds the Windows `.exe` (single file or standalone folder) with Nuitka from the repo's entry module, found from the `pyproject.toml`
project name. Needs a Windows runner and the dependencies already installed (see [build](Action-build)).

The entry module must expose `__app_name__`, `__version__`, `__icon_win__`, `__company__`,
`__description__` and `__copyright__`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `mode` | No | `'onefile'` | `onefile` builds a single `.exe`; `standalone` builds the folder `dist/<app-name>` with `<app-name>.exe` and its dependencies inside |
| `path` | No | `'.'` | Repo root (where `pyproject.toml` lives) |
| `python` | No | `'python'` | Interpreter to use (the `python` output of [build](Action-build)) |
| `plugins` | No | `''` | Space-separated Nuitka plugins (e.g. `pyqt6`) |
| `console-mode` | No | `'disable'` | `--windows-console-mode`: `disable`, `attach`, `force` or `hide` |
| `include-data-dir` | No | `''` | Space-separated `<source>=<target>` dirs; `{entry}` = entry module name |
| `include-package-data` | No | `''` | Space-separated packages whose data files to embed |
| `extra-args` | No | `''` | Extra Nuitka arguments, appended before the entry module. Must not contain `--onefile` or `--standalone` (`mode` sets it) |

## Outputs

| Name | Description |
|---|---|
| `app-name` | App name (`__app_name__`) |
| `company` | Company name (`__company__`), the publisher for [inno-setup](Action-inno-setup) |
| `exe-path` | Path of the generated `.exe` (inside the folder in `standalone` mode) |
| `dist-path` | `standalone`: the folder `dist/<app-name>`. `onefile`: the folder that holds the `.exe` |

## Modes

- `onefile` (default): `--onefile`, one `dist/<app-name>.exe`.
- `standalone`: `--standalone`; Nuitka's `dist/<entry>.dist` folder is renamed to `dist/<app-name>` (an existing folder of that name is replaced). Zip it with [to-zip](Action-to-zip), which accepts a folder, or package it with [inno-setup](Action-inno-setup). If the `<entry>.dist` folder is missing the action fails with an error naming it.

## Usage

```yaml
- id: build
  uses: Kings-Platform/KingsActions/actions/build@v2
- id: exe
  uses: Kings-Platform/KingsActions/actions/nuitka@v2
  with:
    python: ${{ steps.build.outputs.python }}
    include-data-dir: '{entry}/assets={entry}/assets'
    extra-args: '--include-module=my_plugin'
```

> [!WARNING]
> `extra-args` is POSIX shell-quoted on every OS, Windows included: quote values with spaces and use
> forward slashes in paths.
