# Action: job-rerun

`Kings-Platform/KingsActions/actions/job-rerun@v2`

Makes an event the run could not see count without a new commit: it finds the latest `pull_request` run of
a workflow for the PR's head commit, waits for it to finish and re-runs one job. It suits a job that reads
live PR data (labels, for instance) when that data changes after the run. A helper, never a required check.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `workflow` | Yes | | File name of the workflow whose run is re-run (e.g. `pr.yml`) |
| `job` | Yes | | Name of the job. Inside a called workflow a job is named `<caller job> / <job>`; the last part is matched |
| `head-sha` | No | the triggering PR's | Head commit of the PR |
| `head-repository` | No | the triggering PR's | Repository the PR branch comes from |
| `wait-seconds` | No | `1200` | How long to wait for a run still in progress; after that it is left alone, since it reads the live PR itself |
| `github-token` | No | `${{ github.token }}` | Reads the runs and re-runs the job |

## Permissions

`actions: write`.

## Usage

```yaml
# <consumer>/.github/workflows/recheck.yml
on:
  pull_request:
    types: [labeled, unlabeled]

permissions: {}

jobs:
  rerun:
    if: ${{ github.event.label.name == 'needs-docs' }}
    runs-on: ubuntu-latest
    permissions:
      actions: write
    steps:
      - uses: Kings-Platform/KingsActions/actions/job-rerun@v2
        with:
          workflow: pr.yml
          job: Docs
```

## Notes

- A fork PR, a missing run and a missing job are skipped with a notice; it fails only on an API error.
- For the PR title and the Notion evidence, use [pr-title-recheck](Workflow-pr-title-recheck).
