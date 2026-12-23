# Workflow: evidence-check

`Kings-Platform/KingsActions/.github/workflows/evidence-check.yml@v2`

Fails the job unless every Notion evidence page linked in the PR description is approved. On
`pull_request` it evaluates the PR; on `schedule` and `workflow_dispatch` it **sweeps** the open PRs
and re-runs the caller workflow's `pull_request` run of each PR whose result is stale, or only its evidence job (`rerun-job`).
Optionally writes the PR link on each evidence page. A thin wrapper over the
[evidence-check action](Action-evidence-check), which has the full rules.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `data-source-id` | Yes | | Data source of the evidence database; a linked page from anywhere else is ignored |
| `section` | No | `Evidence` | Heading of the PR description section that holds the links |
| `status-property` | No | `Status` | Status property of the evidence page |
| `approved-status` | No | `Approved` | Value that counts as approved |
| `pr-property` | No | `''` | Optional property that must reference the PR URL |
| `skip-label` | No | `no-evidence` | PR label that skips the check |
| `require-evidence` | No | `'false'` | `'true'` fails a PR with no evidence link |
| `base` | No | `''` | Sweep only open PRs targeting this branch (empty = all) |
| `skip-drafts` | No | `'true'` | Draft PRs pass until ready for review |
| `rerun-workflow` | No | `''` | File name of the caller workflow the sweep re-runs, or a comma separated list (`pr.yml, pre-merge.yml`) for branches on different layouts; a listed file that does not exist is skipped (empty = the running one) |
| `rerun-job` | No | `''` | Name of the evidence job in that workflow. Set: the sweep judges that job's conclusion and re-runs only it and its dependents. Matched by ` / ` segments, ignoring case (`Evidence` finds `Evidence / evidence`). Empty = the whole run |
| `notion-sync` | No | `'false'` | `'true'` also writes the PR on each evidence page |
| `pr-url-property` | No | `PR` | URL property that receives the PR link |
| `pr-relation-property` | No | `''` | Relation property for the synced PR table (empty = only the URL) |

All inputs are strings, so booleans are passed quoted (`'true'`).

## Secrets

| Name | Required | Description |
|---|---|---|
| `notion-token` | Yes | Read-only Notion integration shared with the evidence database |
| `notion-sync-token` | No | Notion integration with write access; required when `notion-sync` is `'true'` |

## Caller permissions

`actions: write`, `pull-requests: read`, `contents: read`.

## Usage

The evidence is **one job of the PR workflow** (`pr.yml`), beside the tests; `Result` waits for it.
Three small pieces:

**(a) The job in `pr.yml`**, which evaluates the PR:

```yaml
  evidence:
    name: Evidence
    needs: verify    # not worth a Notion call while Verify is red; skipped, the sweep leaves it alone
    if: ${{ github.event_name == 'pull_request' }}   # the merge into main runs the same file
    permissions:
      actions: write
      pull-requests: read
      contents: read
    uses: Kings-Platform/KingsActions/.github/workflows/evidence-check.yml@v2
    with:
      data-source-id: <evidence database data source id>
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}

  result:
    needs: [verify, tests, evidence]   # and allow-skipped: evidence, for the run on main
```

It shows in the PR checks as `Evidence / evidence`.

**(b) `pre-merge.yml`, a file that only dispatches.** A webhook dispatches this file name when an
evidence is approved, for example
[`webhook-dispatch`](https://github.com/Kings-Platform/KingsWorkers/tree/main/workers/webhook-dispatch) of
KingsWorkers, so the PR reacts in seconds. It runs from the default branch:

```yaml
name: pre-merge
on:
  workflow_dispatch:
permissions: {}
jobs:
  evidence:
    permissions:
      actions: write
      pull-requests: read
      contents: read
    uses: Kings-Platform/KingsActions/.github/workflows/evidence-check.yml@v2
    with:
      data-source-id: <evidence database data source id>
      rerun-workflow: pr.yml
      rerun-job: Evidence
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
```

While open PRs still use the previous layout (the evidence as a job of a `pre-merge.yml` that also
ran on `pull_request`), list both: `rerun-workflow: pr.yml, pre-merge.yml`. Each PR is served by the
run its branch has; a file with no run for the commit is skipped. Drop `pre-merge.yml` from the list once no
open PR uses it. The previous layout's job, `evidence / evidence`, is also found by
`rerun-job: Evidence`.

**(c) The edited helper**: [pr-title-recheck](Workflow-pr-title-recheck) with `data-source-id`
re-evaluates the evidence after a description edit, without repeating the tests. Its evidence inputs must
match what (a) passes.

**Labels.** `skip-label` is read live, but nothing listens to label events (a PR opened with labels
would start extra workflows). After changing the label, re-run the `Evidence` job by hand or edit
the description.

A consumer that keeps the evidence as a job of its own workflow (`pre-merge`, on `pull_request` and
`workflow_dispatch`) works as before without `rerun-job`: the sweep compares the run's conclusion
and re-runs the whole run.

With the optional sync step:

```yaml
    with:
      data-source-id: <evidence database data source id>
      notion-sync: 'true'
      pr-relation-property: GitHub
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
      notion-sync-token: ${{ secrets.NOTION_EVIDENCE_SYNC_TOKEN }}
```

## Sweep mode

Triggered by `workflow_dispatch` (or `schedule`). For each open, non-fork, non-draft PR it finds the
`pull_request` runs of `rerun-workflow` for the PR's head commit and compares the fresh evaluation
with their conclusion. With `rerun-job` it compares the conclusion of that job in the latest attempt
and re-runs only that job and the jobs that need it (`POST /actions/jobs/{id}/rerun`); a job
skipped because an earlier job failed is left alone. A run in progress is waited for, up to 20 minutes for
the whole sweep. PRs without a run and runs too old to re-run are skipped. Re-running needs `actions: write`. See
[the action page](Action-evidence-check#modes) for every case.

## Notes

- `Result` is what to require. A consumer that gates on the evidence job itself adds its name in the
  PR checks (`Evidence / evidence`).
- `skip-drafts` relies on `ready_for_review` and `converted_to_draft` in the `pull_request` types.
- Scheduled workflows only run from the default branch; GitHub disables schedules after 60 days
  without repo activity.
- Commits pushed with `GITHUB_TOKEN` do not trigger workflows; the sweep covers them.
- PRs from forks get a read-only token and no secrets, so they cannot be evaluated.
- The workflow does not expose the action's `github-token` input: it always uses `github.token`.
