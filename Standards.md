# Standards

Conventions shown by the repo itself. See [Maintenance](Maintenance) for the release flow and [Versioning](Versioning) for how versions are decided.

#### Index

- [PR titles and labels](#pr-titles-and-labels)
- [Branches](#branches)
- [Language and comments](#language-and-comments)
- [Pinning policy](#pinning-policy)
- [Workflow conventions](#workflow-conventions)
- [Adding a new action](#adding-a-new-action)

## PR titles and labels

```text
[KTK-142][PATCH] Title
```

| Part | Rule |
|---|---|
| Card | `[ABC-123]`, optional |
| Type | `MAJOR`, `MINOR`, `PATCH` or `NONE`, case-insensitive |
| Title | Short and direct, in English |

| Label | Where | Effect |
|---|---|---|
| `no-version` | This repo and any consumer of [pr-title](Workflow-pr-title) | A PR without a type passes as "no release": no version and no deploy ([Versioning](Versioning)). The type in the title wins when both exist |
| `no-evidence` | Consumers of [evidence-check](Workflow-evidence-check) (default `skip-label`) | The evidence job passes with "skipped by label" |

## Branches

Trunk-based: a short-lived branch off `main`, a PR to `main`, squash merge. The repo's own CI
(`validate.yml`, `pr-title-check.yml`) runs on PRs targeting `main`.

## Language and comments

- Everything in **English**: code, logs, `::error` messages, input descriptions, README, wiki.
- Comments only for the non-obvious technical *why*.
- Nothing private in the repo (it is public): no company or client data, no Notion ids. Consumers
  pass those as inputs.

## Pinning policy

Enforced by zizmor's `unpinned-uses` rule with the bundled
[`actions/zizmor/zizmor.yml`](https://github.com/Kings-Platform/KingsActions/blob/main/actions/zizmor/zizmor.yml):

```yaml
rules:
  unpinned-uses:
    config:
      policies:
        actions/*: ref-pin
        Kings-Platform/*: ref-pin
        "*": hash-pin
  self-repository:
    disable: true
```

| Source | Rule | Example |
|---|---|---|
| `actions/*` | Ref pin (moving major tag allowed) | `actions/checkout@v7` |
| `Kings-Platform/*` | Ref pin | `Kings-Platform/KingsActions/actions/to-zip@v2` |
| Anything else | Hash pin (commit SHA) | `owner/action@<40-char sha>` |

- Third-party first-party actions use their latest major (today `actions/checkout@v7`,
  `actions/setup-python@v7`).
- Tools installed in a step are pinned too: `isort==9.0.2`, `graphifyy==0.9.105`, zizmor `1.33.1`,
  uv `0.14.0`, gitleaks `8.30.1` (with the SHA-256 of its tarballs), the actionlint installer by commit SHA.
- A finding that cannot be fixed gets an inline `# zizmor: ignore[<rule>]` with the reason on the
  line above (for example `artipacked` on a checkout that must keep credentials to push).

## Workflow conventions

- A workflow's name says **what** it does, never **when**: the trigger belongs to the consumer.
- `permissions: {}` at the top of every workflow, minimal `permissions` per job; they propagate only from the caller to the reusable workflow.
- Workflows that deliver follow the [Delivery graph](Delivery-graph) (`ci` → `release` → `deploy`); every write is made as the [Kings Actions Bot](Kings-Actions-Bot) token, with the default token only as a fallback.
- `release` and `deploy` serialize with a `concurrency` group, `cancel-in-progress: false` and `queue: max` (runs wait in order). actionlint 1.7.12 does not know `queue`, so `.github/actionlint.yaml` ignores that message.
- **No script logic inline in the YAML.** A `run:` takes a single command line only (`pip install x`,
  `eval "$CMD"`, `python3 "$GITHUB_ACTION_PATH"/script.py`); anything with an `if`, a loop or a built
  string becomes a script in the action folder. That is why even the actionlint install is an
  [action](Action-actionlint), and why the `pending` failure of the UI snapshot flow is a mode of
  [snapshot-report](Actions-ui-snapshot#snapshot-report).
- Each `.yml` should be readable in 30 seconds; otherwise extract an action.
- Inside a reusable workflow or composite action, reference this repo's actions by full path:
  `Kings-Platform/KingsActions/actions/...@v2`. A `./` path resolves in the **caller's** checkout.
  Exception: this repo's own CI (`main.yml`, `pr-title-check.yml`, `validate.yml`) uses
  `./actions/...`, because the action may not exist yet at the major tag.
- Every internal `@vN` reference points to the **same** major; a unit test enforces it.

## Adding a new action

1. **Folder.** `actions/<name>/` (or `actions/git/<name>/` for git and GitHub operations) with
   `action.yml` and its script next to it. No script logic lives in the YAML (see
   [Workflow conventions](#workflow-conventions)).
2. **Script.** Python 3.13, standard library only, by default; Bash only for very short scripts.
3. **`action.yml`.** `using: composite`; every input has a `description`, `required` and a
   `default` when optional; inputs reach the script through `env:`, never interpolated into `run:`.
   The script is called from the action folder: `python3 "${{ github.action_path }}"/<script>.py`.
4. **Tests.** A `tests/test_<name>.py` with `unittest` (load the script through `tests/loader.py`
   like the existing tests). `tests/test_action_yaml.py` parses every `action.yml`.
5. **README.** Add a row to the *Actions* table (and to the *Workflows* table for a new reusable
   workflow), plus a wiki page (or a section of a grouped page such as [Actions-scripts](Actions-scripts))
   linked from [Home](Home) and the sidebar. Keep long input tables in one place and link to them.
6. **PR.** Title `[CARD][MINOR] Add the <name> action`; `validate` must pass (actionlint,
   compileall, tests, zizmor at `low`).
