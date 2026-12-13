# Action: pr-title-recheck

`Kings-Platform/KingsActions/actions/pr-title-recheck@v2`

Run on `pull_request: [edited]`, through the workflow [pr-title-recheck](Workflow-pr-title-recheck).

1. Skips an `edited` event that did not change the title (`changes.title`), and fork PRs.
2. Finds the latest non-cancelled `pull_request` run of `workflow` for the head commit; waits for it
   to complete, polling every 15 s up to `wait-seconds`.
3. Reads what the `PR title` step of that run's `Verify` job concluded (the job is matched by the
   last part of its name, `<caller job> / Verify`).
4. Reads the live title and labels. Same validity as the step: does nothing. Different: `POST
   /actions/jobs/{job_id}/rerun`, which re-runs `Verify` and the jobs that need it.

A step with no verdict (skipped, cancelled, missing) is left alone. The job and step names are
constants in the script, checked against `scripts-pipeline.yml` and `plugin-pipeline.yml` by a unit test. Re-running the `Verify` job of a called workflow through the API works and re-runs its dependents.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `workflow` | Yes | | File name of the pipeline workflow |
| `pattern` / `none-keyword` / `no-version-label` | No | `''` / `NONE` / `no-version` | Same as `pr-title-check` |
| `wait-seconds` | No | `1200` | Bound for a run in progress |
| `github-token` | No | `${{ github.token }}` | Needs `actions: write`, `pull-requests: read` |
