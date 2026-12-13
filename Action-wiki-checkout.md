# Action: wiki-checkout

`Kings-Platform/KingsActions/actions/wiki-checkout@v2`

Clones a repository's wiki and exports the folder in an environment variable. With `pr-number`, the wiki
branch `<branch-prefix><pr-number>` is used when it exists, else the published branch. Needs no checkout.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | No | the PR that triggered the run | Empty = the published branch |
| `repository` | No | `${{ github.repository }}` | |
| `branch-prefix` | No | `pr-` | |
| `env-name` | No | `DOCS_WIKI` | Variable that receives the path |
| `destination` | No | `${{ runner.temp }}/wiki` | |
| `token` | No | `${{ github.token }}` | For a private wiki. Passed through `http.extraheader`, masked |

Outputs: `path`, and `branch` (the PR branch used, empty for the published one).

## Notes

- Fails with a clear error when the wiki cannot be cloned (not enabled, or no page yet).
- The branch is the one [wiki-merge](Action-wiki-merge) merges on the PR's merge.
