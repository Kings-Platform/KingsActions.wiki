# Workflow: ui-snapshot

`Kings-Platform/KingsActions/.github/workflows/ui-snapshot.yml@v2`

Runs the UI snapshot tests of a PR and reads their JSON report: new images become baselines
automatically (proved by a second run), changed ones fail the job and wait for acceptance in a
sticky PR comment. How it behaves, the report contract and when to accept:
[UI snapshot tests](UI-snapshot-tests).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `runs-on` | Yes | | Runner label. Pin the image (e.g. `windows-2025`): baselines depend on the OS and the fonts |
| `setup-command` | No | `''` | Shell run before the tests (dependencies, font check). Empty = skip |
| `test-command` | Yes | | Runs the tests and writes the report; may exit non-zero when images changed; honours `SNAPSHOT_IDS` |
| `generate-command` | Yes | | Regenerates baselines from `SNAPSHOT_IDS` (comma-separated) and `SNAPSHOT_MODE` (`ids` or `all`) |
| `baselines` | No | `tests/snapshots` | The only folder that is ever committed |
| `report` | No | `snapshot-report.json` | Path of the report the test command writes |

[ui-snapshot-accept](Workflow-ui-snapshot-accept) takes the same inputs.

## Secrets

Optional `actions-bot-private-key`: the baselines, the comment and the label are written as the bot, and
its push starts the PR checks again (see [Kings Actions Bot](Kings-Actions-Bot)).

## Job

One job, `snapshot`, with `contents: write`, `pull-requests: write` and `issues: write`. Steps:
[bot-token](Action-git#bot-token), checkout of the PR head branch, Python 3.13, `setup-command`,
`test-command` (a non-zero exit does not stop the job), then [snapshot-report](Actions-ui-snapshot#snapshot-report)
`classify`, upload of the images, `publish` (comment, preview images, label `new-components`), and for
new stories: `generate-command`, a second `test-command` for those ids, `verify`, and
[snapshot-commit](Actions-ui-snapshot#snapshot-commit). A last step, mode `pending`, fails the job
when something changed and was not accepted (and for new images of a fork, which are never pushed).

## Caller permissions

`contents: write`, `pull-requests: write`, `issues: write`.

## Usage

```yaml
# <consumer>/.github/workflows/ui-snapshot.yml
name: ui-snapshot
on:
  pull_request:
jobs:
  snapshot:
    permissions:
      contents: write
      pull-requests: write
      issues: write
    uses: Kings-Platform/KingsActions/.github/workflows/ui-snapshot.yml@v2
    with:
      runs-on: windows-2025
      setup-command: |
        python -m pip install -e .[test]
      test-command: python -m pytest tests/ui
      generate-command: python tools/generate_snapshots.py
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Notes

- The commands run with `bash -e` through `eval`. For PowerShell call it from the command.
- Concurrency: one run per PR; a newer push cancels the one in progress.
