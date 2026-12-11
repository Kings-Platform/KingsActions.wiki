# Action: build

`Kings-Platform/KingsActions/actions/build@v2`

Runs the repo's own build script, `build.bat` on Windows and `build.sh` elsewhere, looked up at the
repo root or in `scripts/`. When the script creates its own venv, exposes that venv's Python for
the next steps. Python must be set up beforehand (`actions/setup-python`).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Repo root (where to look for the build script) |
| `args` | No | `''` | Argument passed to the build script (e.g. a `pyproject.toml` extras group) |

## Outputs

| Name | Description |
|---|---|
| `python` | Interpreter for the next steps: the venv's created by the script, else the current one |

## Usage

```yaml
- uses: actions/setup-python@v7
  with:
    python-version: '3.13'
- id: build
  uses: Kings-Platform/KingsActions/actions/build@v2
  with:
    args: build
- run: '"${{ steps.build.outputs.python }}" -m pytest'
```
