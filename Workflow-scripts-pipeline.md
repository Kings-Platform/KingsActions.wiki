# Workflow: scripts-pipeline

`Kings-Platform/KingsActions/.github/workflows/scripts-pipeline.yml@v2`

The whole PR pipeline of a script repository as one graph, in one workflow. Supersedes
[scripts-ci](Workflow-scripts-ci), [pr-title](Workflow-pr-title) and [workflow-audit](Workflow-workflow-audit)
for script repos. Overview and migration: [README](https://github.com/Kings-Platform/KingsActions#one-workflow-per-pr).

## Graph

```text
Verify  ->  Tests (<os>) ...  ->  Result
```

| Job | What it does |
|---|---|
| `Verify` (Linux) | Steps `PR title` (PR events), `Shell lint`, `Text guard`, `Extra script`, `Workflow audit`, `Secret scan` (PR events, the [gitleaks](Action-gitleaks) action; no input turns it off), `Dependency review` (PR events, high and critical only, in any scope; see [the README](https://github.com/Kings-Platform/KingsActions#a-red-dependency-review)). Each runs after a successful checkout even if an earlier one failed; the job fails if any did |
| `Tests (<os>)` | Matrix over `os`, `needs: Verify`. Steps `Shell syntax` (non-Linux only), `Bats`, `Python`, `Node`, `Extra script` (non-Linux only) |
| `Result` | `if: always()`; runs [jobs-result](Action-jobs-result) over `toJSON(needs)`. Green only if every job succeeded; skipped counts as red |

## The required check

Require only `<caller job id> / Result` (for a caller job `pipeline`: `pipeline / Result`). Do not use
`paths:` filters on the calling workflow: a required check that never starts blocks the PR.

## Inputs

Every input of [scripts-ci](Workflow-scripts-ci) with the same meaning, plus `pr-title` (`true`),
`pr-title-pattern`, `pr-title-none-keyword`, `pr-title-no-version-label`, `audit` (`true`),
`audit-min-severity` (`high`) and `audit-config`. Secret `private-names` feeds `text-guard`.

## Caller permissions

`contents: read` and `pull-requests: read` on the calling job, in both the PR workflow and the
release workflow that calls it on push (a called workflow cannot hold more than its caller).

## Usage

```yaml
# .github/workflows/pr.yml
on:
  pull_request:
    branches: [main]
permissions: {}
jobs:
  pipeline:
    permissions:
      contents: read
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/scripts-pipeline.yml@v2
    with:
      bash32-portable: true
    secrets:
      private-names: ${{ secrets.PRIVATE_NAMES }}
```

Pair it with [pr-title-recheck](Workflow-pr-title-recheck) so a title edit re-checks the title.
