# Action: python-lock

`Kings-Platform/KingsActions/actions/python-lock@v2`

Makes a job install the versions the project locked
with [uv](https://docs.astral.sh/uv/), while pip keeps installing. It exports `uv.lock` as a
constraints file and sets `PIP_CONSTRAINT` for the next steps; a `PIP_CONSTRAINT` the job already has
is kept. Without a `uv.lock` in `working-directory` it logs one line, outputs `locked=false` and
installs nothing.

Runs on Linux, macOS and Windows.

## Inputs

| Input | Default | Description |
|---|---|---|
| `working-directory` | `.` | Folder that holds `uv.lock`; parent folders are not searched |
| `uv-version` | `0.14.0` | uv, installed in a virtual environment of its own |

## Outputs

| Output | Description |
|---|---|
| `locked` | `true` when `PIP_CONSTRAINT` was set, `false` when there is no `uv.lock` |

## Usage

Call it after Python is set up and before the first `pip install`:

```yaml
steps:
  - uses: actions/checkout@v7
    with:
      persist-credentials: false
  - uses: actions/setup-python@v7
    with:
      python-version: '3.13'
  - uses: Kings-Platform/KingsActions/actions/python-lock@v2
  - run: python -m pip install '.[test]'
```

## Notes

An out of date lock fails the step: run `uv lock` and commit `uv.lock`.

- Set `requires-python` in `pyproject.toml`. Without it uv takes the running Python's, so a good lock
  looks out of date on another version (the step warns, or fails saying so).
- Only versions are locked: pip checks neither the lock's hashes nor its index.
- Not limited: packages that are not in the lock, and packages the lock takes from git (named in a notice).
- Local paths and workspace members are left out; their dependencies are in.
- Build dependencies (`build-system.requires`): pip's own isolated builds stop getting `PIP_CONSTRAINT`
  from 26.2. `python -m build` (1.6.1 with pip 26.3.1) still passes it to its build environment.
- All extras and dependency groups are exported, so a project with `tool.uv.conflicts` fails.
- A pinned tool at a version other than the locked one (for example Ruff) conflicts. Install it with
  the variable empty:

```yaml
  - run: python -m pip install 'ruff==0.17.7'
    env:
      PIP_CONSTRAINT: ''
```
