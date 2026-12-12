# Actions: UI snapshots

The actions behind [ui-snapshot](Workflow-ui-snapshot) and
[ui-snapshot-accept](Workflow-ui-snapshot-accept). Overview: [UI snapshot tests](UI-snapshot-tests).

#### Index

- [snapshot-report](#snapshot-report)
- [snapshot-commit](#snapshot-commit)

## snapshot-report

`Kings-Platform/KingsActions/actions/snapshot-report@v2`

Works on the JSON report a UI test run writes ([contract](UI-snapshot-tests#report-contract)). It does
not know the test framework. Run Python first with `actions/setup-python` (the step calls `python`).
One `mode` per step:

| `mode` | What it does |
|---|---|
| `classify` | Reads the report; outputs `outcome` (`same`, `new` or `changed`), `new-ids`, `changed-ids` and `artifact-paths`; writes the step summary |
| `verify` | Fails unless every story is `same` and every id of `expected-ids` was reported (the proof of a regenerated baseline) |
| `pending` | Fails with the "changes not accepted yet" error |
| `publish` | Uploads the images to the orphan branch `snapshots-preview` and creates or updates the sticky PR comment; with `new-label`, adds that label when only new stories were found |
| `guard` | Decides whether the accept flow may run for the triggering event; outputs `allowed`, `mode`, `ids`, `branch`, `pr-number` |
| `accepted` | Rewrites the sticky comment after the baselines were committed and removes the accept label |

| Input | Default | Used by | Description |
|---|---|---|---|
| `mode` | required | all | One of the modes above |
| `report` | `snapshot-report.json` | all but `guard` | Report path, relative to the repo root |
| `github-token` | `github.token` | `publish`, `guard`, `accepted` | Writes the comment, label and preview branch (`pull-requests: write`, `contents: write`); `guard` needs read access |
| `pr-number` | the event's PR or issue number | `publish`, `accepted` | Pull request number |
| `test-outcome` | `''` | `classify` | Outcome of the test step, quoted in the error when the report is missing |
| `expected-ids` | `''` | `verify` | Comma-separated ids the report must contain |
| `new-label` | `''` | `publish` | Label added when only new stories were found |
| `accepted-ids` | `''` | `accepted` | Ids that were accepted; empty = all |
| `commit-sha` | `''` | `accepted` | Commit that holds the new baselines |
| `commit-changed` | `'true'` | `accepted` | `'true'` when the commit changed anything |
| `accept-label` | `''` | `accepted` | Label to remove from the PR |

Outcome rule: `changed` wins over `new`, so an unreviewed change blocks the automatic baselines.

## snapshot-commit

`Kings-Platform/KingsActions/actions/snapshot-commit@v2`

Commits and pushes **only** the files under the `baselines` folder, as the Kings Actions Bot. Nothing
else the tests left in the working tree is staged, and nothing happens when the folder has no change.
Like [commit-bot](Action-git#commit-bot), the checkout must be on a branch with persisted credentials
and the job needs `contents: write`; mint the token with [bot-token](Action-git#bot-token) and give
it to the checkout so the push starts the PR checks again.

| Input | Default | Description |
|---|---|---|
| `baselines` | `tests/snapshots` | Folder of the baseline images, relative to the repo root |
| `message` | `chore: update UI snapshot baselines` | Commit message |
| `name` / `email` | the Kings Actions Bot | Commit author |

| Output | Description |
|---|---|
| `changed` | `'true'` when a commit was pushed |
| `sha` | Commit that holds the baselines (HEAD when nothing changed) |
