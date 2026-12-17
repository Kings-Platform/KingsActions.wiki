# UI snapshot tests

Two reusable workflows compare the images a UI test run renders against the baselines committed in
the repo, and move the review of a changed image to the PR. They know nothing about the toolkit or
the language: the caller passes the commands, and the test run reports through a JSON file. Source
of truth for the inputs: the pages of the two workflows and the
[README](https://github.com/Kings-Platform/KingsActions#ui-snapshot-tests).

| Workflow | Runs | Role |
|---|---|---|
| [ui-snapshot](Workflow-ui-snapshot) | On every PR update | Runs the tests, reads the report, adds new baselines, asks for acceptance of changed ones |
| [ui-snapshot-accept](Workflow-ui-snapshot-accept) | On the accept checkbox or label | Regenerates the accepted baselines and commits them |

The actions behind them are [snapshot-report and snapshot-commit](Actions-ui-snapshot).

#### Index

- [Vocabulary](#vocabulary)
- [Report contract](#report-contract)
- [What a run does](#what-a-run-does)
- [The sticky comment](#the-sticky-comment)
- [When to accept](#when-to-accept)
- [How to accept](#how-to-accept)
- [When accept does nothing](#when-accept-does-nothing)
- [Setting it up in a repo](#setting-it-up-in-a-repo)
- [Good to know](#good-to-know)

## Vocabulary

| Term | Meaning |
|---|---|
| Story | One rendered image, identified by an `id` (`ds_button/primary-hover`) |
| Baseline | The committed image a story is compared against |
| Expected / obtained / diff | The baseline, the image this run rendered, and the picture of their difference |

## Report contract

The `test-command` writes a JSON report (default `snapshot-report.json`); every path is relative to
the repo root.

```json
{
  "version": 1,
  "baselines": "tests/snapshots",
  "stories": [
    {"id": "ds_button/primary-hover", "status": "changed",
     "expected": "tests/snapshots/ds_button/primary-hover.png",
     "obtained": "out/ds_button/primary-hover.png",
     "diff": "out/ds_button/primary-hover.diff.png"}
  ]
}
```

| Status | Meaning |
|---|---|
| `same` | Rendered image equals the baseline |
| `new` | There is no baseline yet |
| `changed` | The image differs from the baseline |
| `error` | The story could not be compared; handled like `changed` |

Rules the report must follow, otherwise the run fails with an error naming the problem:

- `version` is `1` and `stories` is a list.
- An `id` uses letters, digits and `_ . - /` only, starts with a letter or digit and has no `..`.
- `expected`, `obtained` and `diff` are relative paths with no `..` (backslashes are normalized).
- The test command **may exit non-zero** when images changed: the report is read anyway. A missing
  or invalid report fails the job and the message says whether the test command had failed.
- When the environment variable `SNAPSHOT_IDS` (comma-separated) is set, the test command must run
  **only those ids**. That is how a baseline is proved after it is regenerated.
- The `generate-command` regenerates baselines from `SNAPSHOT_IDS` and `SNAPSHOT_MODE` (`ids` for
  the listed ones, `all` for every image).

## What a run does

`ui-snapshot` reads the report and decides by the worst status, `changed` or `error` first:

| Report | Result |
|---|---|
| All `same` | Passes. A sticky comment that still asks for acceptance is reset to "no differences" |
| Only `new` | Generates the new baselines, **proves them** (re-runs the tests for those ids, all must be `same`), commits only the `baselines` folder as the bot (the push runs the PR checks again), adds the label `new-components` and comments the new images. The job passes |
| Any `changed` or `error` | Generates nothing, **fails the job** and upserts the sticky comment with before, after and diff images (and the new ones, if any), plus the accept checkbox |

New images become baselines automatically because there is nothing to compare them with, and a
second run guards against flaky output: a baseline is only kept when a repeat run of the same ids
matches it. The bot comment shows the generated images so they can still be reviewed.

Every run writes the job summary (a table of the statuses and the ids) and uploads the report and
the images of anything not `same` as the artifact `ui-snapshot` (7 days).

## The sticky comment

One comment per PR, owned by the bot and recognized by the marker `<!-- ui-snapshot -->`. It is
edited in place on every run, never duplicated.

- Under the title, `Rodada de <short sha>, <dd/mm HH:MM>` (UTC-3): the PR head commit the run
  tested, linked, and when the comment was written. GitHub shows only the creation date of an edited
  comment, so this line is what tells a fresh comment from an old one.
- Every run rebuilds the comment with the checkbox unticked: a tick given to older images never
  carries over to a new push.

- Each changed story is a collapsible block with the before, after and diff images; new ones are
  listed under their own heading. At most 40 stories are shown, the rest is in the artifact.
- The last line is the checkbox `- [ ] Aceitar as alterações acima`, which carries the ids to accept
  in a hidden `<!-- snapshot-ids: ... -->`. The text is fixed: the accept flow matches it.
- The images are committed to the orphan branch `snapshots-preview`, under `<pr>/<run>/<id>/`, and
  read through `raw.githubusercontent.com`. A private repository does not render them there, so the
  comment shows broken images: use the artifact instead.
- When a round passes, any earlier comment (pending, accepted or an older round) is rewritten to "no
  differences" with the new round; after an accept it says which commit holds the new baselines.

## When to accept

A `changed` story is a question to the author: *did I mean to change how this looks?*

| Situation | What to do |
|---|---|
| The diff is the change the PR makes (a restyled component) | Accept: the new image becomes the baseline of the repo |
| The diff is unrelated to the PR, or looks like noise (a pixel shift, a missing font) | Do not accept. Fix the cause (code, fonts, runner image) and push: the next run reports again |
| A story is `error` | Look at the job log first; accepting regenerates the image, so accept only when the new render is right |
| Many images changed on purpose (theme, font or size change across the design system) | Label `snapshots:all` regenerates every image instead of ticking each id |
| An image is `new` | Nothing to accept: it is already committed. Check it in the comment and make sure it is the render you want |

Accepting is a commit on the PR branch: the baselines are reviewed with the code in the PR diff, and
a wrong accept is reverted like any commit. Pin the runner image (`windows-2025`, not `windows-latest`)
because baselines depend on the OS and the fonts.

## How to accept

| Way | Accepts | Who |
|---|---|---|
| Tick the checkbox of the sticky comment | The ids listed in the comment | Someone with write, maintain or admin permission |
| Label `snapshots:accept` | The ids of the sticky comment | The same |
| Label `snapshots:all` | Every image (mode `all`) | The same |

In all three the accept flow then: regenerates the baselines (`generate-command`), **proves** them
with a second run of the tests (every story must be `same`), commits only the `baselines` folder as
the bot, rewrites the comment as "accepted in commit `<sha>`" (or "all images") and removes the
label. The commit starts the PR checks again, so the PR goes green by itself.

## When accept does nothing

The `guard` job decides first. When any rule fails, the accept job **does not run**; the workflow
still succeeds, a notice and the job summary state the reason. Nobody gets an error for a click that
was not allowed.

| Rule | Skipped when |
|---|---|
| Permission | The actor has less than write |
| Fork | The PR head is in another repository: baselines are never pushed to forks |
| Branch | The PR branch is `main`, `develop` or `epic/**` |
| Comment | For the checkbox: the edited comment is not the bot's sticky comment, the box is not ticked, or the edit did not tick it (an edit that only changes other text does nothing). For `snapshots:accept`: the PR has no bot sticky comment |
| Label | Any other `snapshots:*` label |
| Ids | The comment lists no ids |

## Setting it up in a repo

A consumer adds two thin workflows (full examples in the
[README](https://github.com/Kings-Platform/KingsActions#callers)): one on `pull_request` that calls
`ui-snapshot`, and one that calls `ui-snapshot-accept` on `issue_comment` (`edited`) and on
`pull_request` (`labeled`), with an `if:` so that it only starts for a PR comment or a `snapshots:`
label. Both grant `contents: write`, `pull-requests: write` and `issues: write`, pass the commands,
and pass the optional secret `actions-bot-private-key` ([Kings Actions Bot](Kings-Actions-Bot)).

Things that bite:

- **`issue_comment` always runs the workflow file of the default branch.** The accept caller must be
  merged there before the checkbox works; testing it on a feature branch only works with the labels.
- With the bot key the baseline push starts the PR checks again; with the default token it does not.
- The commands run through `bash -e` and `eval` (Git Bash on Windows runners); for PowerShell call it
  from the command (`pwsh -File ...`). Python 3.13 is set up first, so `python` works in all of them.
- The `baselines` folder is the only path ever committed: whatever else the tests leave in the
  working tree is not staged.

## Good to know

- A PR from a **fork** is only compared and reported: nothing is pushed or commented, and a
  `changed` or `new` result fails the job.
- The accept job runs the PR branch's test code with the bot token. That is why only people with
  write access can start it, and why forks and protected branches are refused.
- New runs of `ui-snapshot` cancel the one in progress for the same PR; an accept run is queued
  instead of cancelled, because dropping it would lose the click.
