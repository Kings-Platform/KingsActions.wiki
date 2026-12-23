# Workflow: scripts-ci

`Kings-Platform/KingsActions/.github/workflows/scripts-ci.yml@v2`

**Superseded by [scripts-pipeline](Workflow-scripts-pipeline)**, kept working for current consumers.

Checks a repo of scripts, one job per runner of `os` (default `["ubuntu-latest", "macos-latest"]`).
Every part has defaults and skips itself when there is nothing to check, so a repo passes only what
it needs. Overview: [Script repositories](Script-repositories).

## Parts

[shell-lint](Actions-scripts#shell-lint), [text-guard](Actions-scripts#text-guard),
[bats](Actions-scripts#shell-unit-test), [python-check](Actions-python#python-check),
[node tests](Actions-scripts#node-unit-test), then an optional repo script (`extra-script`).

## Inputs

| Input | Default | What it does |
|---|---|---|
| `os` | `["ubuntu-latest", "macos-latest"]` | JSON list of runners, one job each |
| `paths` / `exclude` | `.` / `node_modules`, `.git`, `venv`, `.venv` | What `shell-lint`, `text-guard` and `python-check` scan (dirs, files or globs, one per line) |
| `shell-lint` | `true` | Turns `shell-lint` on |
| `shell` | `bash` | Shell for `-n` and shellcheck |
| `syntax-check` | `true` | `<shell> -n` on each script; on macOS also `/bin/bash` (3.2) |
| `shellcheck-severity` | `warning` | Minimum shellcheck severity; empty = skip. Installed when missing |
| `forbidden` | `''` | Regexes forbidden in script lines (comments ignored) |
| `bash32-portable` | `false` | Adds `declare -A`, `mapfile`, `readarray`, `${x,,}`, `${x^^}`, `local -n` and `&>>` to `forbidden` |
| `forbid-echo-e` | `false` | Adds `echo -e` |
| `shebang` | `''` | Regex the first line of every script must match |
| `conflict-markers` | `true` | Fails on `<<<<<<<` / `>>>>>>>` (and `=======` between them) in any tracked text file |
| `bats` / `bats-tests-dir` / `bats-filter` / `bats-jobs` | `true` / `tests` / `''` / `1` | bats tests; no `.bats` file = skipped. Tests use `bats_load_library bats-assert` |
| `python` / `python-version` | `true` / `3.13` | Compiles every `.py` |
| `python-tests-dir` / `python-pattern` / `python-requirements` | `''` / `test*.py` / `''` | `unittest discover` and a requirements file to install first |
| `node` / `node-version` | `false` / `lts/*` | Turns `node-unit-test` on |
| `node-install` / `node-check-paths` / `node-tests-dir` | `''` / `''` / `tests` | `npm ci` folder, `node --check` folders, `node --test` folder |
| `extra-script` / `extra-script-shell` | `''` / `bash` | A repo script run last |
| secret `private-names` | none | `text-guard` names; skipped when unset |

Shell files are the `.sh`/`.bash` files plus extensionless files with a `sh`/`bash`/`dash`/`ksh`
shebang. Only tracked files are scanned. Every action can also be used on its own.

## Caller permissions

`contents: read`.

## Usage

A bash-heavy repo that must run on macOS bash 3.2, with bats tests and a repo check of its own:

```yaml
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  scripts:
    uses: Kings-Platform/KingsActions/.github/workflows/scripts-ci.yml@v2
    with:
      bash32-portable: true
      forbid-echo-e: true
      shebang: '^#!/bin/bash$'
      bats-tests-dir: tests
      node: true
      node-check-paths: Scripts
      extra-script: scripts/ci-checks.sh
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}
```

A Python repo with a few shell helpers, on Linux only:

```yaml
jobs:
  scripts:
    uses: Kings-Platform/KingsActions/.github/workflows/scripts-ci.yml@v2
    with:
      os: '["ubuntu-latest"]'
      bats: false
      python-tests-dir: tests
      python-requirements: requirements.txt
```
