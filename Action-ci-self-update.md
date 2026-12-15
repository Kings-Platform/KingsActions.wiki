# Action: ci-self-update

`Kings-Platform/KingsActions/actions/ci-self-update@v2`

Merges a CI-only PR directly: author in `allowed-authors`, every changed path under `allowed-paths`,
title without a release type, not a draft and `required-check` green on the head. Anything else is left
alone, silently; with the check not green yet it does nothing. See [ci-self-update](Workflow-ci-self-update) for the
rules. Needs a token that writes pull requests and merges past the ruleset (a GitHub App token).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | No | | Number of the PR; empty to use `head-sha` |
| `head-sha` | No | | Head commit whose open PRs are handled when `pr-number` is empty |
| `required-check` | No | `pipeline / Result` | Check run that must be successful before the merge |
| `github-token` | Yes | | Token that reads the PR and merges it |
| `allowed-authors` | Yes | | Comma-separated logins whose PRs may be merged |
| `allowed-paths` | No | `.github/` | Comma-separated path prefixes |
| `merge-method` | No | `squash` | `squash`, `merge` or `rebase` |
| `repository` | No | current repo | Repository of the PR |
