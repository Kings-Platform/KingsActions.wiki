# Workflow: actions-flow-diff

`Kings-Platform/KingsActions/.github/workflows/actions-flow-diff.yml@v2`

Draws the workflows a pull request changes as flowcharts, with what was added, changed or removed, and
keeps them in one comment of the PR. The drawing comes from the YAML, through
[Actions Atlas](https://github.com/Kings-Products/actions-atlas): no AI and no secret. The comment is kept up to
date on each push, and a PR that changes no workflow gets none.

## Inputs

None, and no secret.

## Caller permissions

`contents: read` and `pull-requests: write`. When another workflow calls the `pr.yml` that holds this job,
its calling job must grant them too: GitHub checks the permissions of every nested job before any `if`, and
refuses to start the run.

On an event other than `pull_request` the job is skipped.

## Usage

A job of the PR workflow, beside the pipeline:

```yaml
jobs:
  actions-flow-diff:
    if: ${{ github.event.pull_request.draft != true }}
    permissions:
      contents: read
      pull-requests: write
    uses: Kings-Platform/KingsActions/.github/workflows/actions-flow-diff.yml@v2
```

> [!NOTE]
> Never make it a required check, and keep it out of the `needs` of the job that is: a drawing that
> fails must not hold a merge.

A change inside a composite action does not show, only the workflow files.
