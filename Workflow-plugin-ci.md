# Workflow: plugin-ci

`Kings-Platform/KingsActions/.github/workflows/plugin-ci.yml@v2`

**Superseded by [plugin-pipeline](Workflow-plugin-pipeline)**, kept working for current consumers.

Checks Claude Code plugins without credentials: [plugin-validate](Actions-plugins#plugin-validate)
(`claude plugin validate` on the marketplace and each plugin, strict by default),
[plugin-lint](Actions-plugins#plugin-lint) (optionally with private names from a secret) and the
repo's Python `unittest` tests when the folder exists. Overview: [Claude Code plugins](Claude-Code-plugins).

## Inputs

| Name | Default | Description |
|---|---|---|
| `strict` | `true` | Fail validation on warnings too (`--strict`) |
| `python-tests` | `tests` | Folder of Python tests, run when it exists |

Optional secret `private-names`: names that must not appear in the plugins.

## Caller permissions

`contents: read`.

## Usage

```yaml
on:
  pull_request:
    branches: [main]

jobs:
  title:
    permissions:
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/pr-title.yml@v2
  plugins:
    permissions:
      contents: read
    uses: Kings-Platform/KingsActions/.github/workflows/plugin-ci.yml@v2
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}  # optional
```
