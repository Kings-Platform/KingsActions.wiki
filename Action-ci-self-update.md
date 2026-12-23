# Action: ci-self-update

`Kings-Platform/KingsActions/actions/ci-self-update@v2`

Merges a CI-only PR directly, with no label, if **all** hold: the PR targets the repository's default branch (read from the PR itself, nothing is hardcoded; a sync PR into another branch is left alone), the author of the PR and of every commit in it is in `allowed-authors` (a commit whose email maps to no account fails), the head is still the commit the pipeline tested (`head-sha`), the PR
is not a draft, it changes at least one file (an empty file list never qualifies), every changed path (a rename counts both paths) is one of `allowed-paths` or inside one and the
title has no `[MAJOR]`, `[MINOR]` or `[PATCH]`. Anything else is left alone, silently (no comment, no
label). The merge is direct, with `--admin` (`gh` applies the GitHub App's ruleset bypass only with it; GitHub
auto-merge does not) and pinned to the tested commit, so a push that lands meanwhile is never merged untested.

A temporary failure of GitHub (a 5xx, a rate limit, a timeout, a base branch that another merge just moved) is
tried again up to three times, after 5, 15 and 30 seconds. A refusal (permission, branch rule, a new commit
in the PR) fails at once.

It is meant to be the **last job of the PR pipeline**, after the job that is the required check
(`needs: [result]`, with the `if` of the example below: without a status function in it, a skipped job
of the pipeline would skip this one too). The run itself proves the check
is green, so the action reads no check. There is no `workflow_run` workflow: it only fires for workflows
already on the default branch, and zizmor rejects it. The job is not a required check; the pipeline's
`Result` stays the only one.

The action names no organization or bot: the App comes from the token, the authors from the input. The App
needs `Pull requests` and `Contents` write on the repository and must be a bypass actor of the branch
ruleset (`pull_request` mode). If the base branch or the default branch cannot be read from the PR, the action fails and merges nothing.

The base and the default branch come from the same call that reads the PR, so the permissions are unchanged: the App token needs contents write, pull requests write and metadata read; the job token only `pull-requests: read`.

The [self-update](Workflow-self-update) workflow
wraps this action with the Kings Actions Bot. With `workflows-only: true` it accepts only
`.github/workflows/`, for a repository that keeps code elsewhere in `.github/`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | Yes | | Number of the PR |
| `github-token` | Yes | | GitHub App token that reads the PR and merges it |
| `allowed-authors` | Yes | | Comma-separated logins whose PRs may be merged |
| `allowed-paths` | No | `.github/` | Comma-separated folders or files |
| `head-sha` | No | the event's PR head | Commit the pipeline tested; a PR whose head moved past it is left alone |
| `merge-method` | No | `squash` | `squash`, `merge` or `rebase` |
| `repository` | No | current repo | Repository of the PR |

## Usage

```yaml
  self-update:
    name: Self-update
    needs: [result]
    if: ${{ !cancelled() && needs.result.result == 'success' && github.event_name == 'pull_request' }}
    runs-on: ubuntu-latest
    permissions:
      pull-requests: read
    steps:
      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.BOT_CLIENT_ID }}
          private-key: ${{ secrets.BOT_PRIVATE_KEY }}
          permission-pull-requests: write
          permission-contents: write

      - uses: Kings-Platform/KingsActions/actions/ci-self-update@v2
        with:
          pr-number: ${{ github.event.pull_request.number }}
          allowed-authors: my-bot[bot]
          github-token: ${{ steps.app.outputs.token }}
```
