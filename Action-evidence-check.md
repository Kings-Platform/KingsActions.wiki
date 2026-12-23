# Action: evidence-check

`Kings-Platform/KingsActions/actions/evidence-check@v2`

Gates a pull request on the Notion evidence pages linked in its description: the step fails when
any linked evidence is not in the approved status (and, with `require-evidence`, when there is
none). Most consumers call it through the reusable workflow [evidence-check](Workflow-evidence-check);
use the action directly to pass a custom `github-token`.

#### Index

- [Inputs](#inputs)
- [Permissions](#permissions)
- [Modes](#modes)
- [Rules](#rules)
- [Optional step: notion-sync](#optional-step-notion-sync)
- [Usage](#usage)
- [Notes](#notes)

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `notion-token` | Yes | | Read-only Notion integration token |
| `data-source-id` | Yes | | Data source of the evidence database; linked pages must belong to it |
| `github-token` | No | `${{ github.token }}` | Reads PRs and workflow runs and re-runs them (`pull-requests: read`, `actions: write`) |
| `section` | No | `Evidence` | Heading of the PR description section that holds the links |
| `status-property` | No | `Status` | Status property of the evidence page (`status` or `select` type) |
| `approved-status` | No | `Approved` | Value that counts as approved |
| `pr-property` | No | `''` | Optional property that must reference the PR URL (`url`, `rich_text` or `title`; the PR number is matched exactly). Missing or unreadable = not approved |
| `skip-label` | No | `no-evidence` | PR label that skips the check (reported as success) |
| `require-evidence` | No | `'false'` | `'true'` fails a PR with no evidence link in the section |
| `base` | No | `''` | Sweep only open PRs targeting this branch (empty = all) |
| `skip-drafts` | No | `'true'` | Do not evaluate draft PRs (passes with a notice). `'false'` evaluates them |
| `rerun-workflow` | No | `''` | File name of the caller workflow the sweep re-runs (e.g. `pr.yml`), or a comma or newline separated list when branches use different layouts (`pr.yml, pre-merge.yml`); a file that does not exist is skipped when there is more than one. Empty = the running workflow, from `GITHUB_WORKFLOW_REF` |
| `rerun-job` | No | `''` | Name of the evidence job in the caller workflow (e.g. `Evidence`). Set: the sweep judges that job's conclusion, not the run's, and re-runs only that job and its dependents. Matched by ` / ` segments, ignoring case, so `Evidence` finds `Evidence`, `Evidence / evidence`, `pipeline / Evidence / evidence`. Empty = judge and re-run the whole run |
| `pr-number` | No | `''` | Sweep only this PR on any event (used by the edited helper after a description edit) |
| `wait-seconds` | No | `'1200'` | How long the sweep waits for unfinished runs, shared by the whole sweep, before skipping them with a warning. `0` = do not wait |
| `notion-sync` | No | `'false'` | `'true'` adds the second step that writes the PR on each evidence page |
| `notion-sync-token` | No | `''` | Notion token with **write** access to the evidence database; required when `notion-sync` is `'true'` |
| `pr-url-property` | No | `PR` | URL property that receives the PR link |
| `pr-relation-property` | No | `''` | Relation property that receives the matching page of the synced PR table (found by its `PR Number`). Empty = only the URL |

## Permissions

`actions: write`, `pull-requests: read`, `contents: read`. The sweep needs `actions: write` to
re-run runs; without it the token is refused and the sweep fails with
`grant actions: write to the caller`.

## Modes

| Event | What it does |
|---|---|
| `pull_request` | Reads the PR fresh from the API (not the event snapshot, so a re-run sees the current description and labels), evaluates it, writes a job summary. Fails when the evidence is missing or not approved |
| `schedule`, `workflow_dispatch`, or any event with `pr-number` | **Sweep.** Lists the open PRs (filtered by `base`, or just `pr-number`), and for each one finds the `pull_request` runs of the caller workflow (every file of `rerun-workflow`) for the head commit and re-runs a run when its conclusion differs from the fresh evaluation; with `rerun-job`, only the evidence job of the run, judged by its own conclusion |
| Anything else | Fails with `unsupported event` |

Sweep details, per PR:

| Case | Action |
|---|---|
| PR from a fork | `skipped (fork)` |
| Draft PR | `skipped (draft)` |
| No `pull_request` run for the head commit | `skipped (no run)`, with a warning |
| Run not completed | Waited for, up to `wait-seconds`; still running then: `skipped (run in progress)`, with a warning |
| PR closed while the sweep waited | `skipped (closed)` |
| Run conclusion matches the evaluation | `up to date` |
| Run differs | `re-run` (`POST /actions/runs/{id}/rerun`) |
| `rerun-job` set, job conclusion matches | `up to date` |
| `rerun-job` set, job differs | `re-run` of that job only (`POST /actions/jobs/{id}/rerun`, which also re-runs its dependents, such as `Result`) |
| `rerun-job` set, job skipped (an earlier job failed) | `skipped (job skipped)` |
| `rerun-job` set, no job of that name in the run | `skipped (no such job)`, with a warning |
| Run too old to re-run (403/422) | `skipped (cannot be re-run)`, with a warning |

**Waiting for a run.** A re-run needs the run to be complete, so the sweep (one PR with `pr-number`
included) first judges every PR whose runs are finished, then polls the others together every 15 s, up to
`wait-seconds` in all. Each poll reads the PR again: a push brings new runs to judge, a closed PR is
dropped. This is how an approval that arrives while the PR's run is still in `Tests` reaches an `Evidence`
job that already failed.

The sweep never fails because a PR is not approved; only on errors (one PR's error does not hide
the others, the job fails at the end). The result is a table in the job summary. This is how an
approval made in Notion reaches the PR: a schedule, or a webhook calling `workflow_dispatch`.

## Rules

| Case | Result |
|---|---|
| Draft PR (`skip-drafts`) | Passes with a notice, Notion is not called |
| PR carries `skip-label` | Passes |
| No evidence link in the section | Passes, unless `require-evidence: 'true'` |
| Every linked evidence approved | Passes |
| Any linked evidence missing, pending or not referencing the PR | **Fails** |
| Notion or GitHub unreachable, bad token | **Fails as an error**, never as "not approved" |

A linked page that is not an evidence (404/403 for the integration, or outside `data-source-id`) is
ignored with a `::warning` and listed in the summary, by id only, as "ignored (not an evidence)": a task card
or a tracker page, for example. Prefer keeping those links in their own section. Evidence rows show the page's
unique ID when it has one (`EVD-7 — <title>`).

## Optional step: notion-sync

With `notion-sync: 'true'` a second step runs after the verification, even when it failed
(`!cancelled()`), and writes the PR link on every evidence page in the section.

- Runs only on `pull_request` events; in the sweep it emits a notice and does nothing.
- Fills the PR property only when it is **empty**: the first PR keeps the evidence when a later one (an
  epic merged to its base) cites it too. To move an evidence to another PR, clear the property.
- **Never fails the job**: every error becomes a `::warning` and a summary line.
- Empty `notion-sync-token` → warning, nothing written.
- `pr-relation-property`: the target table comes from the evidence database schema; the page is
  searched by `PR Number` (when several repos share the table, the page whose title equals the PR
  title wins). Not found → warning, no relation is set. Existing relations are kept.

## Usage

```yaml
jobs:
  evidence:
    runs-on: ubuntu-latest
    permissions:
      actions: write
      pull-requests: read
      contents: read
    steps:
      - uses: Kings-Platform/KingsActions/actions/evidence-check@v2
        with:
          notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
          data-source-id: <evidence database data source id>
```

No checkout is needed: it reads everything through the APIs.

## Notes

- `GITHUB_WORKFLOW_REF` names the **caller** workflow even inside a reusable workflow, so the sweep
  re-runs the caller's runs by default.
- PRs from forks get a read-only token and no secrets, so they cannot be evaluated.
