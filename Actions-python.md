# Actions: Python

The actions behind [python-module-ci](Workflow-python-module-ci) and
[python-module-release](Workflow-python-module-release); [scripts-ci](Workflow-scripts-ci) also uses
`python-check`.

To install the versions of a project's `uv.lock`, see [python-lock](Action-python-lock).

#### Index

- [python-check](#python-check)
- [python-unit-test](#python-unit-test)
- [python-package-build](#python-package-build)

## python-check

`Kings-Platform/KingsActions/actions/python-check@v2`

Sets up Python, optionally installs a requirements file, compiles every `.py` (syntax errors become
`::error` annotations) and runs `unittest discover` on `tests-dir` when set.

## python-unit-test

`Kings-Platform/KingsActions/actions/python-unit-test@v2`

Sets up Python, installs the project (`.[test]` by default, so test dependencies live in an extra of
`pyproject.toml`), runs pytest or unittest (`runner: auto` picks pytest when it is importable after
the install or a pytest config exists) and writes a passed/failed/skipped table to the job summary.
`artifacts` uploads files (for example image diffs) only when the tests fail. `qt: true` installs
the Qt runtime libraries on Linux and sets `QT_QPA_PLATFORM=offscreen`. Outputs `runner` and `failed`.

## python-package-build

`Kings-Platform/KingsActions/actions/python-package-build@v2`

Builds the wheel and sdist with `python -m build` (an isolated PEP 517 build) and uploads them as an
artifact (`python-dist` by default).

- Fails early on a shallow checkout, or when tags are missing, if the backend reads the version
  from git (hatch-vcs, setuptools-scm): the checkout needs `fetch-depth: 0`.
- A repo with **no tag at all** (before its first release) builds with a warning and the backend's
  development version, instead of failing.
- `expected-version` fails the step when the built files do not carry that version (the release
  workflow passes the release version).
- Outputs `dist-dir`, `version` and `files`.
