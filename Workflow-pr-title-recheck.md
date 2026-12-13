# Workflow: pr-title-recheck

`Kings-Platform/KingsActions/.github/workflows/pr-title-recheck.yml@v2`

Helper for [scripts-pipeline](Workflow-scripts-pipeline) and [plugin-pipeline](Workflow-plugin-pipeline). Editing a PR title does not start the PR
workflow, and a re-run reuses the old event payload. This workflow runs the
[pr-title-recheck](Action-pr-title-recheck) action: when the title's validity changed it re-runs the
pipeline's `Verify` job and its dependents. **Never make it a required check.**

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `workflow` | Yes | | File name of the workflow that calls the pipeline (e.g. `pr.yml`) |
| `pattern` / `none-keyword` / `no-version-label` | No | `''` / `NONE` / `no-version` | Must match the pipeline's `pr-title-*` inputs |
| `wait-seconds` | No | `1200` | How long to wait for a run still in progress |

## Caller permissions

`actions: write` and `pull-requests: read`.

## Usage

```yaml
# .github/workflows/title-recheck.yml
on:
  pull_request:
    types: [edited]
permissions: {}
jobs:
  recheck:
    permissions:
      actions: write
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/pr-title-recheck.yml@v2
    with:
      workflow: pr.yml
```

The job is skipped before it starts a runner when an `edited` event did not change the title. One
recheck per PR at a time: a newer edit replaces the one still waiting.
