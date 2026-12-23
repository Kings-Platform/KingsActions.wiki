# Action: gitflow-sync-open

`Kings-Platform/KingsActions/actions/gitflow-sync-open@v2`

Brings the commits of a source branch back into a target branch (default `main` into `develop`) through a pull request meant to be
merged with a **merge commit**. Run it from a workflow on push to the source branch. Steps, in order:

1. The target already contains the source (`compare target...source`, `ahead_by` 0): notice, nothing else.
2. If `labels` is set, every label must already exist in the repository, otherwise the action fails before writing anything (the labels API would silently create them).
3. The sync branch (`branch`, default `sync/<source>-to-<target>`):
   - missing: created at the source tip, read from the API;
   - exists and has no commit absent from the source (`compare source...branch`, `ahead_by` 0): moved to the source tip, as a fast-forward (no force);
   - exists and has a commit absent from the source, but the target already has it: a leftover of an earlier sync, moved to the source tip (force);
   - exists and has a commit absent from both: someone resolved a conflict there, so it is **never overwritten**. A notice says so and the action goes on with it as it is.
4. The open PR with that head and base is reused, else one is opened (not a draft, body in Portuguese saying it brings what is already on the source and goes in with a merge commit).
5. `mergeable` is polled for a bounded time (12 reads, 5 seconds apart; `null` means GitHub has not computed it yet). On a conflict GitHub runs no `pull_request` workflow, so this is the only place that can tell someone: one comment in Portuguese (hidden marker, so a later run does not repeat it) that mentions `notify` when given, plus a `::warning::`. The step still exits 0.

Branch names are URL-encoded in the compare and branch API paths; the ref paths keep their slashes.

The action names no organization or bot. The token needs `Contents`, `Pull requests` and `Issues` write (a GitHub App token, so the pull request pipeline starts; the default token does not start it).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `github-token` | Yes | | Token that writes branches, pull requests and comments |
| `source` | No | `main` | Branch whose commits are carried back |
| `target` | No | `develop` | Branch that receives them |
| `branch` | No | `sync/<source>-to-<target>` | Sync branch |
| `title` | No | `Sync <source> → <target>` | Pull request title |
| `labels` | No | empty | Comma-separated labels; they must exist |
| `notify` | No | empty | Login mentioned on a conflict |
| `repository` | No | current repo | Repository to sync |

## Outputs

| Name | Description |
|---|---|
| `pr-number` | Number of the sync PR; empty when the target already contained the source |
| `conflict` | `true` when GitHub reports the PR cannot be merged cleanly |

## Usage

```yaml
on:
  push:
    branches: [main]

jobs:
  sync:
    runs-on: ubuntu-latest
    permissions: {}
    steps:
      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.BOT_CLIENT_ID }}
          private-key: ${{ secrets.BOT_PRIVATE_KEY }}
          permission-contents: write
          permission-pull-requests: write
          permission-issues: write

      - uses: Kings-Platform/KingsActions/actions/gitflow-sync-open@v2
        with:
          labels: sync
          notify: octocat
          github-token: ${{ steps.app.outputs.token }}
```

Pair it with [gitflow-sync-merge](Action-gitflow-sync-merge) in the PR pipeline. The sync branch needs no protection; the App must be a
bypass actor of the target branch ruleset.
