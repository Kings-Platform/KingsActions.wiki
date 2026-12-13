# Action: pages-check

`Kings-Platform/KingsActions/actions/pages-check@v2`

Reads the repository's Pages settings and fails with what to change when Pages is not enabled or is
published from a branch instead of GitHub Actions. Read-only: it never enables or changes Pages.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `repository` | No | `${{ github.repository }}` | |
| `token` | No | `${{ github.token }}` | Needs `pages: read` (`pages: write` also works) |

## Notes

- The message names the settings page: Settings, Pages, Build and deployment, Source = `GitHub Actions`.
