# Workflow: evidence-check

`Kings-Platform/KingsActions/.github/workflows/evidence-check.yml@v2`

Fails the job unless every Notion evidence page linked in the PR description is approved. On
`pull_request` it evaluates the PR; on `schedule` and `workflow_dispatch` it **sweeps** the open PRs
and re-runs the caller workflow's latest `pull_request` run of each PR whose result is stale.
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
| `rerun-workflow` | No | `''` | File name of the caller workflow the sweep re-runs (empty = the running one) |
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

The evidence job lives in a workflow of the consumer's (here `pre-merge`), so the result shows on
the PR:

```yaml
name: pre-merge

on:
  pull_request:
    types: [opened, edited, synchronize, reopened, labeled, unlabeled, ready_for_review, converted_to_draft]
  workflow_dispatch:  # a webhook or a Notion automation triggers it: it only re-runs the PRs' runs

permissions:
  actions: write
  pull-requests: read
  contents: read

jobs:
  evidence:
    uses: Kings-Platform/KingsActions/.github/workflows/evidence-check.yml@v2
    with:
      data-source-id: <evidence database data source id>
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
```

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

Triggered by `workflow_dispatch` (or `schedule`) on the **same** caller workflow. For each open,
non-fork, non-draft PR it finds the newest `pull_request` run of that workflow for the PR's head
commit and re-runs it when the fresh evaluation differs from the run's conclusion; the re-run then
evaluates the PR and updates the check. Runs in progress, PRs without a run and runs too old to
re-run are skipped. Re-running needs `actions: write`. See
[the action page](Action-evidence-check#modes) for every case.

## Notes

- To make it required, add the job (in the PR checks, `evidence / evidence` here) to the target
  branch's protection or ruleset.
- `skip-drafts` relies on `ready_for_review` and `converted_to_draft` in the `pull_request` types.
- Scheduled workflows only run from the default branch; GitHub disables schedules after 60 days
  without repo activity.
- Commits pushed with `GITHUB_TOKEN` do not trigger workflows; the sweep covers them.
- PRs from forks get a read-only token and no secrets, so they cannot be evaluated.
- The workflow does not expose the action's `github-token` input: it always uses `github.token`.
