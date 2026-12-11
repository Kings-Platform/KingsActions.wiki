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
| `sha` | No | `''` | Commit whose PR labels are read (post-merge, when there is no PR number) |
| `github-token` | No | `${{ github.token }}` | Token that reads the labels |
| `required` | No | `'true'` | `'false'` reports an empty type instead of failing when the title has none |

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

## Notes

- The type in the title wins over the label when both are present.
- A custom `pattern` without a named group `type` is an error.
