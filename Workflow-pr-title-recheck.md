# Workflow: pr-title-recheck

`Kings-Platform/KingsActions/.github/workflows/pr-title-recheck.yml@v2`

Helper for [scripts-pipeline](Workflow-scripts-pipeline) and [plugin-pipeline](Workflow-plugin-pipeline). Editing a PR title does not start the PR
workflow, and a re-run reuses the old event payload. This workflow runs the
[pr-title-recheck](Action-pr-title-recheck) action: when the title's validity changed it re-runs the
pipeline's `Verify` job and its dependents. With `data-source-id` it also rechecks the Notion evidence after **any** edit (a link added to the description, a label changed since the run) and re-runs only the evidence job when its verdict changed, never the tests. **Never make it a required check.**

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `workflow` | Yes | | File name of the workflow that calls the pipeline (e.g. `pr.yml`) |
| `pattern` / `none-keyword` / `no-version-label` | No | `''` / `NONE` / `no-version` | Must match the pipeline's `pr-title-*` inputs |
| `wait-seconds` | No | `1200` | How long to wait for a run still in progress |
| `data-source-id` | No | `''` | Evidence database data source. Set: the evidence recheck is on. Empty = title only |
| `rerun-workflow` | No | `''` (= `workflow`) | The PR workflow of the evidence, or a comma separated list while branches use different layouts |
| `rerun-job` | No | `''` | Name of the evidence job in the PR workflow, the only job re-run |
| `section` / `status-property` / `approved-status` / `pr-property` / `skip-label` / `require-evidence` / `skip-drafts` | No | as in [evidence-check](Workflow-evidence-check) | Must match what the Evidence job of the PR workflow passes |

Secret `notion-token` (read-only Notion integration): required when `data-source-id` is set.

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

With the evidence recheck:

```yaml
    with:
      workflow: pr.yml
      data-source-id: <evidence database data source id>
      rerun-workflow: pr.yml, pre-merge.yml
      rerun-job: Evidence
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
```

The title job is skipped before it starts a runner when an `edited` event did not change the title. The evidence job (`Recheck evidence`) runs after it on any edit, skips fork PRs, and waits for a run still in progress. Labels are read live but nothing listens to label events: after changing `skip-label`, edit the description or re-run the `Evidence` job by hand. One recheck per PR at a time: a newer edit replaces the one still waiting.
