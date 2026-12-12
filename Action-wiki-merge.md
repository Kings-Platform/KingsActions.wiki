# Action: wiki-merge

`Kings-Platform/KingsActions/actions/wiki-merge@v2`

Merges the wiki branch `<branch-prefix><pr-number>` into the wiki default branch and deletes it. The
piece behind [wiki-sync](Workflow-wiki-sync).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | Yes | | PR whose wiki branch is merged |
| `token` | Yes | | Token that pushes to the wiki (the Kings Actions Bot) |
| `repository` | No | `${{ github.repository }}` | Repository whose wiki is updated |
| `branch-prefix` | No | `pr-` | Prefix of the wiki branch |
| `git-user-name` | No | Kings Actions Bot | Author of the merge commit |
| `git-user-email` | No | Kings Actions Bot | Email of the merge commit author |

## Notes

- The token goes through `http.extraheader` in environment variables and is masked; it never appears in a URL or argv.
- On a conflict the merge is aborted, an error names the branch and nothing is pushed.
- If the push fails, the branch is kept.
