# Workflow: pr-title

`Kings-Platform/KingsActions/.github/workflows/pr-title.yml@v2`

Fails when the PR title has no release type (`[CARD-1][MINOR] Title`) and the PR has no
`no-version` label. Runs the same [pr-title-check](Action-pr-title-check) action this repo uses on
itself.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pattern` | No | `''` | Regex the title must match, case-insensitive, with a named group `type`. Empty = `[ABC-123][TYPE] title` (card optional) |
| `none-keyword` | No | `NONE` | Word of the type bracket that means "no release" |
| `no-version-label` | No | `no-version` | PR label that passes the check as "no release" |

## Caller permissions

`pull-requests: read`.

## Usage

```yaml
on:
  pull_request:
    types: [opened, edited, synchronize, reopened, labeled, unlabeled]

permissions:
  pull-requests: read

jobs:
  pr-title:
    uses: Kings-Platform/KingsActions/.github/workflows/pr-title.yml@v2
    # with:
    #   none-keyword: NO-VER
    #   pattern: '^(?P<type>MAJOR|MINOR|PATCH|NO-VER): \S'
```

The post-merge side of the same rule (a merge to `main` with no type fails the release) is in
[Versioning](Versioning#a-merge-without-a-type-fails).

Include `edited`, `labeled` and `unlabeled` so fixing the title or the label re-runs the check.
