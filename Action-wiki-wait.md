# Action: wiki-wait

`Kings-Platform/KingsActions/actions/wiki-wait@v2`

Waits until the wiki branch of a merged PR is gone, which means [wiki-sync](Workflow-wiki-sync) published
its texts. [wiki-merge](Action-wiki-merge) pushes the default branch before it deletes the branch, so
"gone" is "published". A missing branch returns at once.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | No | | Empty = the merged PR of `sha`, looked up through the API (`pull-requests: read`) |
| `sha` | No | `${{ github.sha }}` | |
| `repository` | No | `${{ github.repository }}` | |
| `branch-prefix` | No | `pr-` | |
| `timeout-seconds` | No | `600` | |
| `interval-seconds` | No | `10` | |
| `token` | No | `${{ github.token }}` | |

## Notes

- A commit with no merged PR is a notice and nothing is waited for.
- On timeout it fails naming the PR: the `wiki-sync` run has not finished or failed (a merge conflict keeps
  the branch). Fix it and re-run.
