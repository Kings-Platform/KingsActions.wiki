# Workflow: pr-release

`Kings-Platform/KingsActions/.github/workflows/pr-release.yml@v2`

Creates the `release/<version>` branch from `branch` with the bumped `pyproject.toml` version and
README badge, commits it, and opens its PR against `target` (titled `Release <tag-prefix><version>`).
Idempotent: when the release branch already exists it is reused without a new bump or commit, and
the PR is reused or reopened.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `branch` | Yes | | Reference branch to create the release from |
| `target` | No | `main` | Branch the release PR is opened against |
| `bump` | Yes | | `major`, `minor` or `patch` |
| `tag-prefix` | No | `''` | Prefix of the release tag, used in the PR title and the README release link |
| `badge-color` | No | `orange` | Color written in the README version badge |

## Secrets

Optional `actions-bot-private-key`: the branch, the commit and the PR are made as the bot, so the PR's
checks run. See [Kings Actions Bot](Kings-Actions-Bot).

## Steps

[bot-token](Action-git#bot-token) → [branch-release](Action-git#branch-release) → [badge-update](Action-git#badge-update) and
[commit-bot](Action-git#commit-bot) (only when the branch was created) →
[pr-ensure](Action-git#pr-ensure).

## Caller permissions

`contents: write`, `pull-requests: write` (`pull-requests: write` is only used by the fallback without the bot key).

## Usage

```yaml
on:
  workflow_dispatch:
    inputs:
      bump:
        type: choice
        options: [major, minor, patch]

permissions:
  contents: write
  pull-requests: write

jobs:
  release-pr:
    uses: Kings-Platform/KingsActions/.github/workflows/pr-release.yml@v2
    with:
      branch: develop
      bump: ${{ inputs.bump }}
      tag-prefix: v
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

> [!IMPORTANT]
> Without the bot key the PR is opened with `GITHUB_TOKEN`: turn on **Settings → Actions → General →
> Allow GitHub Actions to create and approve pull requests**, and its checks will not start. With the
> key neither applies.
