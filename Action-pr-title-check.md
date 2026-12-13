# Action: pr-title-check

`Kings-Platform/KingsActions/actions/pr-title-check@v2`

Reads the release type from a PR title, or from the subject of a squash-merge commit. One piece
shared by this repo's PR check, the post-merge parser in `main.yml` and the reusable workflow
[pr-title](Workflow-pr-title), so they cannot diverge.

Default format: `[KTK-1][MINOR] Some title`, the card bracket optional, the type `MAJOR`, `MINOR`,
`PATCH` or the no-release keyword, case-insensitive. The default pattern is:

```text
^(\[[A-Z][A-Z0-9]*-\d+\])?\[(?P<type>MAJOR|MINOR|PATCH|<none-keyword>)\]\s+\S
```

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `title` | Yes | | Title, or commit message (only its first line is read) |
| `pattern` | No | `''` | Regex the first line must match, case-insensitive, with a named group `type`. Empty = the default above |
| `none-keyword` | No | `NONE` | Word of the type bracket that means "no release" |
| `no-version-label` | No | `no-version` | PR label that means "no release" when the title has no type. Empty = ignore labels |
| `pr-number` | No | `''` | PR whose labels are read (`pull_request` events) |
| `live-title` | No | `'false'` | `'true'` reads the current title through the API from `pr-number` (a re-run reuses the stale event payload); `title` stays the fallback without a PR number. Labels are always read live |
| `sha` | No | `''` | Commit whose PR labels are read (post-merge, when there is no PR number) |
| `github-token` | No | `${{ github.token }}` | Token that reads the labels |
| `required` | No | `'true'` | `'false'` reports an empty type instead of failing when the title has none |
| `require-type-on-push` | No | `'true'` | `'false'` lets a push with no type (and no label) report an empty type instead of failing. Only matters with `required: 'false'` |

## Outputs

| Name | Description |
|---|---|
| `type` | `major`, `minor`, `patch` or `none` (whatever the keyword); empty when the title has no valid type |

## Permissions

`pull-requests: read` when a label can decide (`pr-number` or `sha` set).

## Usage

```yaml
# PR gate
- uses: Kings-Platform/KingsActions/actions/pr-title-check@v2
  with:
    title: ${{ github.event.pull_request.title }}
    pr-number: ${{ github.event.pull_request.number }}

# Post-merge: decide whether to release
- id: title
  uses: Kings-Platform/KingsActions/actions/pr-title-check@v2
  with:
    title: ${{ github.event.head_commit.message }}
    sha: ${{ github.sha }}
    required: 'false'
```

## The push guard

With `required: 'false'` the action is the first step of a release job and an empty type means
"nothing to release". On a **push** event that would also hide a merge whose author forgot the type,
so the action then asks the API which pull request the commit came from:

| Commit | Result |
|---|---|
| Subject has a type | That type |
| No type, the PR has the `no-version` label | `none`, with a notice |
| No type, no label, came from a PR | **Fails**, naming the PR and the ways out ([Versioning](Versioning#a-merge-without-a-type-fails)) |
| No type, direct push (no PR) | Empty type and a warning |

The guard only runs on `push` with `sha` set and no `pr-number`: a PR check or a manual run has a
title to fix instead. The PR's *current* title is deliberately not accepted, since the merged commit
is what the release would come from.

## Notes

- The type in the title wins over the label when both are present.
- A custom `pattern` without a named group `type` is an error.
