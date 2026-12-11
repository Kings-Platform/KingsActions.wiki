# KingsActions

Generic [GitHub Actions](https://docs.github.com/actions) for any project: composite actions and
reusable workflows, written once and consumed by tag. This repo says *what* runs; each consumer
decides *when* (the trigger and the permissions live in the consumer's own thin workflow).

#### Index

- [How to consume](#how-to-consume)
- [Reusable workflows](#reusable-workflows)
- [Composite actions](#composite-actions)
- [More](#more)

## How to consume

Reference the **major tag** (`@v2`), never `@main` or an exact version. The major tag moves to
every compatible release; the exact tag (`v2.1.0`) never moves.

```yaml
# <consumer>/.github/workflows/release.yml
on:
  push:
    branches: [main]
    paths: ['pyproject.toml']

permissions:
  contents: write
  pull-requests: read

jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/publish-release.yml@v2
    with:
      tag-prefix: v
```

A composite action is used as a step:

```yaml
steps:
  - uses: Kings-Platform/KingsActions/actions/git/branch-check@v2
```

> [!IMPORTANT]
> Permissions propagate from the caller to the reusable workflow, never the other way around. Each
> workflow page lists what the caller must grant.

## Reusable workflows

| Workflow | What it does |
|---|---|
| [app-distribution](Workflow-app-distribution) | Checks branch and version, builds the Windows `.exe` with Nuitka, zips it and publishes the release |
| [app-snapshot](Workflow-app-snapshot) | Builds the `.exe` and publishes it as a pre-release `x.y.z.<run>-SNAPSHOT` |
| [code-standardize](Workflow-code-standardize) | Sorts imports with isort, updates the graphify graph and commits the result |
| [evidence-check](Workflow-evidence-check) | Fails the job unless every Notion evidence page linked in the PR is approved; sweeps open PRs on `schedule`/`workflow_dispatch` |
| [pr-release](Workflow-pr-release) | Creates `release/<version>` with the bumped version and badge, and opens its PR |
| [pr-title](Workflow-pr-title) | Fails when the PR title has no release type and the PR has no `no-version` label |
| [publish-release](Workflow-publish-release) | Checks branch and version and publishes the release `<tag-prefix><version>` |
| [workflow-audit](Workflow-workflow-audit) | Audits workflows and actions with zizmor, failing at or above a severity |

## Composite actions

| Action | What it does |
|---|---|
| [app-build](Action-app-build) | Builds the app `.exe` on Windows: Python, Nuitka cache, build script and Nuitka |
| [build](Action-build) | Runs the repo's `build.bat`/`build.sh` and exposes the Python of the venv it created |
| [check-version](Action-check-version) | Compares the `pyproject.toml` version with the latest published release |
| [evidence-check](Action-evidence-check) | The Notion evidence gate behind the workflow of the same name |
| [graphify-update](Action-graphify-update) | Updates the knowledge graph with graphify, forcing the rebuild when refused |
| [isort-fix](Action-isort-fix) | Sorts Python imports with isort and reports how many files changed |
| [nuitka](Action-nuitka) | Builds the `.exe` with Nuitka from the entry module metadata |
| [pr-title-check](Action-pr-title-check) | Reads the release type from a PR title or squash commit subject |
| [snapshot-version](Action-snapshot-version) | Builds the snapshot tag `x.y.z.<run>-SNAPSHOT` |
| [to-zip](Action-to-zip) | Compresses a file into a `.zip` next to it |
| [version-bump](Action-version-bump) | Computes the next version from the latest release tag plus a bump type |
| [zizmor](Action-zizmor) | Installs a pinned zizmor and audits workflows and actions offline |
| [git/actions-cache-clear](Action-git#actions-cache-clear) | Deletes an Actions cache entry by key |
| [git/actions-notice](Action-git#actions-notice) | Emits a notice annotation when the message is set |
| [git/badge-update](Action-git#badge-update) | Updates the version badge and release link in the README |
| [git/branch-check](Action-git#branch-check) | Fails the run when not on the expected branch |
| [git/branch-release](Action-git#branch-release) | Computes the bump, creates `release/<version>` and bumps `pyproject.toml` |
| [git/commit-bot](Action-git#commit-bot) | Sets the bot identity, commits what changed and pushes |
| [git/major-tag-move](Action-git#major-tag-move) | Moves the major tag (`v2`) with a single forced push |
| [git/pr-ensure](Action-git#pr-ensure) | Creates the PR of a branch, or reuses/reopens the existing one |
| [git/release-publish](Action-git#release-publish) | Creates or reuses a release, fills its notes, uploads an optional asset |
| [git/tag-create](Action-git#tag-create) | Creates a tag on the current commit, moving it if it exists |
| [git/tag-delete](Action-git#tag-delete) | Deletes the test tag of a published version |

## More

- [Maintenance](Maintenance): how a release of this repo happens.
- [Standards](Standards): PR titles, labels, branches, pinning, adding a new action.
