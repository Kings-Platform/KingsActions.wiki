# Action: artifact-link

`Kings-Platform/KingsActions/actions/artifact-link@v2`

Publishes the link of an uploaded artifact that is **one browsable file** (`actions/upload-artifact@v7`
with `archive: false`: its `artifact-url` opens in the browser). A reviewer finds the link in the run
summary and in **one** pull request comment that lists every round, newest first.

#### Index

- [Inputs](#inputs)
- [Permissions](#permissions)
- [Behavior](#behavior)
- [Usage](#usage)
- [Notes](#notes)

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `url` | Yes | | The `artifact-url` output of the upload. Empty = a notice and nothing written (the upload found no file). Only `https://` is accepted |
| `text` | Yes | | Link text, used as given: the caller adds its own run suffix, e.g. `Regression evidence - 6.1.0 - #42` |
| `title` | Yes | | Heading of the comment and of the summary block |
| `key` | Yes | | Identifies the comment through a hidden marker, so two callers on one PR do not overwrite each other. Must match `^[a-z0-9-]+$` |
| `status` | No | `''` | `job.status` of the caller (`success`, `failure`, `cancelled`), shown beside the link in Portuguese (Sucesso, Falha, Cancelado) |
| `note` | No | `''` | One line under the heading |
| `pr-number` | No | `${{ github.event.pull_request.number }}` | Empty = only the summary is written |
| `github-token` | No | `${{ github.token }}` | Reads and writes the PR comments |

## Permissions

`pull-requests: write` in the caller's job. If GitHub refuses the comment the step fails with an
`::error::` that names it; the link is already in the run summary by then. The caller decides whether
that failure stops the job (`continue-on-error: true` to keep going).

## Behavior

- **Summary first.** The block is written to the run summary before the comment, so a refused comment
  still leaves the link.
- **One comment per `key`.** A hidden marker `<!-- artifact-link: <key> -->` identifies it. The comment is
  a table with one row per round (link, commit, result), newest first. Earlier rounds are read back from
  the existing comment; the table keeps the 30 newest.
- **Same URL, same row.** Running again with a URL already in the table replaces its row (and moves it to
  the top) instead of adding another.
- **Commit.** The short SHA is the pull request **head**, read from the event, not the merge commit in
  `GITHUB_SHA`. Outside a `pull_request` event it falls back to `GITHUB_SHA`.
- **Only a bot's comment is edited.** A comment is edited only when its author is a `Bot` **and** it carries
  the marker; a person's comment with the marker pasted in is never touched, and a new comment is created
  instead. The comments are paginated.
- **Safe text.** `text`, `title` and `note` are collapsed to one line and escaped, so a `|`, a bracket or a
  newline cannot break the table; the URL must be `https://` and its parentheses and pipes are encoded.
- **Windows.** Runs on Windows runners (bash shell): files and the `gh` subprocess use UTF-8 explicitly.

## Usage

```yaml
jobs:
  evidence:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      # ... builds evidence.html ...
      - id: upload
        uses: actions/upload-artifact@v7
        with:
          path: evidence.html
          archive: false
          if-no-files-found: ignore

      - uses: actions/setup-python@v7
        with:
          python-version: '3.13'

      - uses: Kings-Platform/KingsActions/actions/artifact-link@v2
        if: ${{ !cancelled() }}
        with:
          url: ${{ steps.upload.outputs.artifact-url }}
          text: "Regression evidence - 6.1.0 - #${{ github.run_number }}"
          title: Regression evidence
          key: regression
          status: ${{ job.status }}
```

## Notes

- Run Python first with `actions/setup-python`: the step calls `python`. Standard library only.
- `status` is the job's status at the time of the step, so it is `success` while earlier steps passed and
  `failure` after one failed (use `if: ${{ !cancelled() }}` to link a failed round too).
- Two callers on the same PR use two different `key` values; the same `key` shares one comment.
