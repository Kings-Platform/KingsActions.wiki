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

About 30 inputs, grouped by part (`paths`/`exclude`, `shell-lint`..., `bats-*`, `python-*`, `node-*`,
`extra-script`). The full table with defaults is in the
[README](https://github.com/Kings-Platform/KingsActions#script-repositories). The optional secret `private-names` feeds `text-guard`.

## Caller permissions

`contents: read`.

## Usage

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
      bats-tests-dir: tests
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}
```
