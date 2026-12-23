# Workflow: plugin-release

`Kings-Platform/KingsActions/.github/workflows/plugin-release.yml@v2`

Releases each Claude Code plugin changed by a push, with its own tag sequence `x.y.z-<suffix>`.
Delivery graph `ci` → `release` → `deploy` ([Delivery graph](Delivery-graph)).

| Job | What it does |
|---|---|
| `ci` | [plugin-ci](Workflow-plugin-ci); a failing check never releases. Skipped with `ci: false` (the caller ran [plugin-pipeline](Workflow-plugin-pipeline) first); `release` then waits for the caller's own `needs` |
| `release` | Reads the type first ([pr-title-check](Action-pr-title-check), or `release-type` on a manual run); with `none` it ends green with `released: 'false'`; a merge from a PR with no type and no label fails the job ([Versioning](Versioning#a-merge-without-a-type-fails)). Otherwise [plugin-release-plan](Actions-plugins#plugin-release-plan) lists the plugins, [plugin-release-prepare](Actions-plugins#plugin-release-prepare) writes every `plugin.json` version and the `RELEASES.md` rows, and [commit-bot](Action-git#commit-bot) pushes **one** bot commit (`[skip ci]`) to the branch |
| `deploy` | Matrix, one entry per plugin: tag and GitHub Release on that commit ([release-publish](Action-git#release-publish) with `tag-suffix`). Never commits. Environment `<environment>` with the release URL |

A re-run finds the bot commit on top of the merge and reuses its versions; `release-publish` reuses
releases that already exist. The push is made as the [Kings Actions Bot](Kings-Actions-Bot); without
the key a ruleset that requires status checks on `main` rejects it.

## Inputs

| Name | Default | Description |
|---|---|---|
| `suffixes` | required | One `plugin-name=suffix` per line; every released plugin needs one |
| `release-type` | `''` | `major`, `minor` or `patch` for a manual run; empty = read the head commit |
| `plugins` | `''` | Manual run: plugin names to release; empty = the plugins changed by the push |
| `releases-path` | `RELEASES.md` | Releases table updated in the bot commit; empty = none |
| `environment` | `release` | GitHub environment of the per-plugin deployments |
| `ci` | `true` | Run `plugin-ci` first; `false` after a `plugin-pipeline` job on the same commit |
| `strict`, `python-tests` | as [plugin-ci](Workflow-plugin-ci) | Passed to `ci` |

Secrets: `actions-bot-private-key` (optional), `private-names` (optional, for `ci`). Output: `released`.

## Caller permissions

On the calling job: `contents: write`, `pull-requests: read`.

## Usage

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      release-type:
        type: choice
        options: [patch, minor, major]
      plugins:
        description: Plugin names (empty = all)
        type: string
        default: ''

jobs:
  release:
    permissions:
      contents: write
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/plugin-release.yml@v2
    with:
      suffixes: |
        kings-core=core
        kings-swift=swift
      release-type: ${{ inputs.release-type }}
      plugins: ${{ inputs.plugins }}
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Concurrency

`release` runs in the group `plugin-release-<repo>`, and each `deploy` matrix entry in
`plugin-deploy-<repo>-<suffix>` (one group per plugin, since a matrix shares the job and a single group
would keep only one pending plugin). Both use `cancel-in-progress: false` and `queue: max`, so
consecutive runs wait in order. actionlint 1.7.12 rejects `queue`; the repo's
`.github/actionlint.yaml` ignores that one message.
