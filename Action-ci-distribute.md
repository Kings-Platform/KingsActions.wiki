# Action: ci-distribute

`Kings-Platform/KingsActions/actions/ci-distribute@v2`

A central repository keeps the official copy of other repositories' files in `<source-dir>/<repo>/<path as in that repo>`, for example
`callers/my-app/.github/workflows/pr.yml`. On push to its default branch this action opens **one PR per repository whose files differ**,
waits for each repository's own pipeline to merge it, and reports what did not go in. A repository is managed while its folder exists.

## What happens to each file

| In the target | Result |
|---|---|
| Equal to the central copy | Nothing |
| Missing, and the target never had it | Added |
| Equal to an earlier central version | Updated to the current one (or deleted, when it was removed centrally) |
| Any other content, or deleted there | **Drift**: never touched, only reported |

Only content is compared, so a difference in the executable bit alone is not distributed. A file removed centrally and added again later
is reported as drift: the target once had it and it is missing.

## Rules

- A file outside `allowed-paths`, a symlink or a shallow clone stops the run before anything is written.
- Each repository gets one commit on `branch`. An existing branch is moved only when every commit it has ahead of the default branch was made by this action; otherwise the repository is reported as blocked.
- An open PR of that branch is reused, with its title and description updated.
- A failure in one repository does not stop the others.
- With drift, a blocked or failed repository, or a PR not merged in `wait-minutes`, the action writes one comment (in Portuguese) on the central PR of the commit, mentioning `notify`, and fails. A re-run updates the same comment.

The token must write `Contents`, `Pull requests` and, for files under `.github/workflows/`, `Workflows` on every target (a GitHub App token).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `title` | Yes | | Pull request title |
| `github-token` | Yes | | Token that writes on the targets and comments on the central PR |
| `source-dir` | No | `callers` | Folder with one subfolder per repository |
| `owner` | No | current owner | Owner of the target repositories |
| `allowed-paths` | No | `.github/` | Comma-separated path prefixes the action may write |
| `branch` | No | `ci/distribute` | Branch opened in each target |
| `labels` | No | empty | Comma-separated labels; they must exist in every target |
| `notify` | No | empty | Login or org/team mentioned in the report |
| `wait-minutes` | No | `30` | Minutes to wait for the merges; `0` = do not wait |
| `repository` | No | current repo | Central repository |
| `sha` | No | current commit | Central commit that is distributed |

## Outputs

| Name | Description |
|---|---|
| `pull-requests` | JSON list of `{repository, number, url, state}`; `state` is `open`, `merged` or `closed` |

## Usage

```yaml
# workflow on push to main of the central repository
jobs:
  distribute:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write   # the report comment on the central PR
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          persist-credentials: false

      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.BOT_CLIENT_ID }}
          private-key: ${{ secrets.BOT_PRIVATE_KEY }}
          owner: ${{ github.repository_owner }}   # the App must be installed on every target

      - uses: Kings-Platform/KingsActions/actions/ci-distribute@v2
        with:
          title: Update CI files
          labels: ci   # optional, must exist in every target
          notify: octocat   # optional login or org/team
          github-token: ${{ steps.app.outputs.token }}
```
