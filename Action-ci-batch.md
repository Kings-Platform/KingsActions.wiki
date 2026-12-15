# Action: ci-batch

`Kings-Platform/KingsActions/actions/ci-batch@v2`

Enables auto-merge on a PR with the opt-in label when it is CI-only; otherwise disables auto-merge,
removes the label and comments why. See [ci-batch](Workflow-ci-batch) for the rules. Needs a token that
writes pull requests (a GitHub App token).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | Yes | | Number of the PR |
| `github-token` | Yes | | Token that reads the PR, edits labels and enables auto-merge |
| `allowed-authors` | Yes | | Comma-separated logins that may use the label |
| `label` | No | `ci-batch` | Opt-in label |
| `allowed-paths` | No | `.github/` | Comma-separated path prefixes |
| `merge-method` | No | `squash` | `squash`, `merge` or `rebase` |
| `repository` | No | current repo | Repository of the PR |
