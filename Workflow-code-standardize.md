# Workflow: code-standardize

`Kings-Platform/KingsActions/.github/workflows/code-standardize.yml@v2`

Sorts Python imports with [isort-fix](Action-isort-fix), updates the graphify graph with
[graphify-update](Action-graphify-update), emits a summary notice and commits the result with
[commit-bot](Action-git#commit-bot) (`chore: isort + graphify`, no `[skip ci]`: it may become a PR head, which must get its
required checks). Python 3.13.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Path to standardize |

## Secrets

Optional `actions-bot-private-key`: the commit is pushed with the bot token (see
[Kings Actions Bot](Kings-Actions-Bot)).

## Caller permissions

`contents: write`.

## Usage

```yaml
on:
  push:
    branches: [develop]

permissions:
  contents: write

jobs:
  standardize:
    uses: Kings-Platform/KingsActions/.github/workflows/code-standardize.yml@v2
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

> [!WARNING]
> It pushes a commit to the checked-out branch: run it on a branch event, not on a `pull_request`
> (a detached merge ref). Without the bot key the push uses the default token: it does not trigger
> other workflows and a ruleset that requires status checks rejects it.
