# Workflow: wiki-sync

`Kings-Platform/KingsActions/.github/workflows/wiki-sync.yml@v2`

Publishes a PR's wiki change when the PR is merged. A GitHub wiki is a separate git repository
(`<repo>.wiki.git`) with no pull requests, and only its default branch is rendered, so the change for
PR `#N` is prepared on the wiki branch `pr-N`. On merge, the [wiki-merge](Action-wiki-merge) action
merges that branch into the wiki default branch (`Merge wiki for #N`), pushes it and deletes the branch.

| Situation | Result |
|---|---|
| Wiki branch `pr-N` exists | Merged into the wiki, branch deleted |
| No `pr-N` branch | Notice, nothing changes |
| Merge conflict | Fails, nothing pushed, branch kept |

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | Yes | | Number of the merged PR |

## Secrets

| Name | Required | Description |
|---|---|---|
| `actions-bot-private-key` | No | Kings Actions Bot private key; the bot pushes to the wiki. Empty = the default token |

## Caller permissions

`contents: write` on the calling job.

## Usage

```yaml
on:
  pull_request:
    types: [closed]

permissions: {}

jobs:
  wiki-sync:
    if: github.event.pull_request.merged == true
    permissions:
      contents: write
    uses: Kings-Platform/KingsActions/.github/workflows/wiki-sync.yml@v2
    with:
      pr-number: ${{ github.event.pull_request.number }}
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

Add `branches: [main]` to the trigger when only PRs into `main` should publish (as in this repo);
leave it out when work also merges into `develop` or epic branches.

## Notes

- Checks out nothing, so no PR code runs on the `pull_request` `closed` event.
- The wiki must be enabled and have at least one page.
- Never commit straight to the wiki `master`: the next merge would still work, but the change skips review.
- Used by KingsActions itself, MC-DesignSystem (through the Maria-Cacau-Actions wrapper) and KingsCareer.
