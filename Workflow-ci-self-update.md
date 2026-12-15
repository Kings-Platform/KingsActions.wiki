# Workflow: ci-self-update

`Kings-Platform/KingsActions/.github/workflows/ci-self-update.yml@v2`

Lets a CI-only pull request merge itself, with no label. The workflow merges the PR directly as a
GitHub App (a direct merge uses the App's ruleset bypass; GitHub auto-merge does not) if **all** hold:
the author is in `allowed-authors`, the PR is not a draft, every changed path (a rename counts both
paths) starts with one of `allowed-paths`, the title has no `[MAJOR]`, `[MINOR]` or `[PATCH]`, and the
`required-check` is completed and successful on the PR head. A PR that does not qualify is left alone,
silently (no comment, no label). While the check is not green the run exits without acting, so the
caller also triggers on the finished pipeline workflow (below). The merge is pinned to the head commit
it checked. Runs the [ci-self-update](Action-ci-self-update) action.

The workflow names no organization or bot: the App comes from the secrets, the authors from the input.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `allowed-authors` | Yes | | Comma-separated logins whose PRs may be merged |
| `allowed-paths` | No | `.github/` | Comma-separated path prefixes |
| `merge-method` | No | `squash` | `squash`, `merge` or `rebase` |
| `required-check` | No | `pipeline / Result` | Check run that must be successful before the merge |

## Secrets

| Name | Required | Description |
|---|---|---|
| `app-id` | Yes | App ID or client ID of the GitHub App that merges (Pull requests and Contents write; it needs the ruleset bypass) |
| `app-private-key` | Yes | Private key of that App |

## Caller permissions

`pull-requests: read`. The App must be a bypass actor of the branch ruleset (`pull_request` mode).

## Usage

The `workflow_run` trigger re-runs the merge when the pipeline finishes (only a successful run
continues); the action then finds the open PRs of that head commit. `workflow_run` runs the workflow
file of the default branch.

```yaml
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
  workflow_run:
    workflows: [pipeline]   # name of the caller's pipeline workflow
    types: [completed]

permissions: {}

jobs:
  ci-self-update:
    uses: Kings-Platform/KingsActions/.github/workflows/ci-self-update.yml@v2
    permissions:
      pull-requests: read
    with:
      allowed-authors: my-bot[bot]
    secrets:
      app-id: ${{ secrets.BOT_APP_ID }}
      app-private-key: ${{ secrets.BOT_PRIVATE_KEY }}
```
