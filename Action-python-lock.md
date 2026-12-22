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

An out of date lock fails the step: run `uv lock` and commit `uv.lock`. What is **not** limited, or
can break:

- A package that is not in the lock installs without limit.
- A package the lock takes from version control (git) installs without limit, and is named in a notice.
- Local paths and workspace members are left out of the constraints; their dependencies are in.
- Build dependencies (`build-system.requires`) of an isolated build: pip 26.2 and newer do not apply
  `PIP_CONSTRAINT` to them (25.3 to 26.1 apply it with a deprecation warning).
- A tool installed later in the same job at a version other than the locked one (for example a pinned
  Ruff) fails with a resolution conflict.
- All extras and dependency groups are exported, so a project with `tool.uv.conflicts` fails.
