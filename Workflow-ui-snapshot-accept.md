# Workflow: ui-snapshot-accept

`Kings-Platform/KingsActions/.github/workflows/ui-snapshot-accept.yml@v2`

Accepts the changes listed in the sticky comment of [ui-snapshot](Workflow-ui-snapshot) (or every
image, with the `snapshots:all` label): checks who asks and which branch, regenerates the baselines,
proves them with a second run and commits them as the bot. The rules, the ways to accept and when
nothing happens: [UI snapshot tests](UI-snapshot-tests#how-to-accept).

## Inputs and secret

The same as [ui-snapshot](Workflow-ui-snapshot#inputs), and the optional secret
`actions-bot-private-key`.

## Jobs

| Job | Runner | Permissions | What it does |
|---|---|---|---|
| `guard` | ubuntu | `contents: read`, `pull-requests: read`, `issues: read` | [snapshot-report](Actions-ui-snapshot#snapshot-report) `guard`: outputs `allowed`, `mode`, `ids`, `branch`, `pr-number`. A refusal is a notice and a summary, never a failure |
| `accept` | `runs-on` | `contents: write`, `pull-requests: write`, `issues: write` | Only when `allowed`: checkout of the PR branch, `generate-command`, second `test-command`, `verify`, [snapshot-commit](Actions-ui-snapshot#snapshot-commit), then `accepted` (rewrites the comment, removes the label) |

## Caller permissions

`contents: write`, `pull-requests: write`, `issues: write` on the calling job.

## Usage

```yaml
# <consumer>/.github/workflows/ui-snapshot-accept.yml
name: ui-snapshot-accept
on:
  issue_comment:
    types: [edited]
  pull_request:
    types: [labeled]
jobs:
  accept:
    if: >-
      (github.event_name == 'issue_comment' && github.event.issue.pull_request) ||
      (github.event_name == 'pull_request' && startsWith(github.event.label.name, 'snapshots:'))
    permissions:
      contents: write
      pull-requests: write
      issues: write
    uses: Kings-Platform/KingsActions/.github/workflows/ui-snapshot-accept.yml@v2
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

- An `issue_comment` run always uses the workflow file of the **default branch**: merge this caller
  there before the checkbox works.
- The accept job runs the PR branch's test code with the bot token, which is why only people with
  write access can start it.
- Runs are queued per PR, never cancelled, so a click is not lost.
