# KingsActions

Generic [GitHub Actions](https://docs.github.com/actions) for any project: composite actions and
reusable workflows, written once and consumed by tag. This repo says *what* runs; each consumer
decides *when* (the trigger and the permissions live in the consumer's own thin workflow).

#### Index

- [How to consume](#how-to-consume)
- [Guides](#guides)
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
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

A composite action is used as a step:

```yaml
steps:
  - uses: Kings-Platform/KingsActions/actions/git/branch-check@v2
```

> [!IMPORTANT]
> Permissions propagate from the caller to the reusable workflow, never the other way around. Each
> workflow page lists what the caller must grant.

## Guides

| Guide | What it covers |
|---|---|
| [Delivery graph](Delivery-graph) | The `ci` → `release` → `deploy` standard, `[NONE]` and hardening |
| [Versioning](Versioning) | Version by PR title, `no-version`, the failing merge without a type, tags, suffix tags, `RELEASES.md` |
| [Dev releases](Dev-releases) | `X.Y.Z-dev.N` builds of a branch: format, next version and `bump`, no PyPI, hatch-vcs setup |
| [UI snapshot tests](UI-snapshot-tests) | Compare rendered images to baselines in the PR: flow, report contract, when and how to accept |
| [Kings Actions Bot](Kings-Actions-Bot) | Why and how workflows write as the bot App, who signs commits and tags, and the fallback |
| [Script repositories](Script-repositories) | Shell, Python and Node script repos with `scripts-ci` |
| [Docs repositories](Docs-repositories) | Markdown-only repos with `docs-ci`: offline link and anchor check plus markdownlint |
| [Python modules](Python-modules) | CI, release, dev builds, hatch-vcs and PyPI trusted publishing |
| [Claude Code plugins](Claude-Code-plugins) | Plugin CI, per-plugin releases and evals |

## Reusable workflows

| Workflow | What it does |
|---|---|
| [app-distribution](Workflow-app-distribution) | Checks branch and version, builds the Windows `.exe` with Nuitka, zips it and publishes the release |
| [app-dev-release](Workflow-app-dev-release) | Builds the `.exe` and publishes it as a pre-release `X.Y.Z-dev.<run>` |
| [installer-check](Workflow-installer-check) | Builds the installer and runs the installer test without publishing, for the release pull request |
| [app-snapshot](Workflow-app-snapshot) | Old name of `app-dev-release` (alias until the next major) |
| [dev-dependency-check](Workflow-dev-dependency-check) | Fails a PR into `main` or `release/*` when `pyproject.toml` pins a pre-release dependency |
| [docs-ci](Workflow-docs-ci) | Checks a Markdown docs repo offline: local links and anchors with lychee, structure with markdownlint |
| [evidence-check](Workflow-evidence-check) | Fails the job unless every Notion evidence page linked in the PR is approved; sweeps open PRs on `schedule`/`workflow_dispatch`, re-running only the evidence job with `rerun-job` |
| [actions-flow-diff](Workflow-actions-flow-diff) | Draws the workflows a PR changes and keeps the drawing in one comment |
| [plugin-pipeline](Workflow-plugin-pipeline) | One graph per PR for plugin repos: `Verify` -> `Eval` -> `Result` (the one required check) |
| [plugin-ci](Workflow-plugin-ci) | Superseded: validates and lints Claude Code plugins, no credentials |
| [plugin-eval](Workflow-plugin-eval) | Runs `claude plugin eval` with a cost ceiling |
| [plugin-release](Workflow-plugin-release) | `ci` → `release` → `deploy` for plugins, one tag sequence per plugin |
| [pr-release](Workflow-pr-release) | Creates `release/<version>` with the bumped version and badge, and opens its PR |
| [pr-title](Workflow-pr-title) | Fails when the PR title has no release type and the PR has no `no-version` label |
| [scripts-pipeline](Workflow-scripts-pipeline) | One graph per PR for script repos: `Verify` -> `Tests` -> `Result` (the one required check) |
| [pr-title-recheck](Workflow-pr-title-recheck) | Re-runs the pipeline's `Verify` after a PR title edit changed its validity, and with `data-source-id` only the evidence job after an edit changed its verdict |
| [publish-release](Workflow-publish-release) | Checks branch and version and publishes the release `<tag-prefix><version>` |
| [python-module-ci](Workflow-python-module-ci) | Checks a Python module on a matrix of versions and runners |
| [pyqt-app-ci](Workflow-pyqt-app-ci) | Fast PR checks of a PyQt desktop app on one pinned runner: install, compile, import every module, smoke tests, ruff, unit tests |
| [python-module-dev-release](Workflow-python-module-dev-release) | `ci` → `dev-release`: tags `X.Y.Z-dev.N`, creates a pre-release and builds the package; never published to PyPI |
| [python-module-release](Workflow-python-module-release) | `ci` → `release` for a Python package; the caller adds the PyPI `deploy` |
| [scripts-ci](Workflow-scripts-ci) | Checks a repo of shell, Python and Node scripts |
| [ui-snapshot](Workflow-ui-snapshot) | Runs the UI snapshot tests of a PR: new images become baselines, changed ones wait for acceptance in a sticky comment |
| [ui-snapshot-accept](Workflow-ui-snapshot-accept) | Accepts the listed changes (checkbox or label): regenerates, proves and commits the baselines as the bot |
| [python-quality](Workflow-python-quality) | Python checks as one job: Ruff (opt-in) and unit tests |
| [workflow-audit](Workflow-workflow-audit) | Audits workflows and actions with zizmor, failing at or above a severity |

## Composite actions

| Action | What it does |
|---|---|
| [actionlint](Action-actionlint) | Installs a pinned actionlint and lints the workflows of the repo |
| [app-build](Action-app-build) | Builds the app `.exe` on Windows: Python, Nuitka cache, build script and Nuitka |
| [assets-check](Action-assets-check) | Checks the asset folders: safe SVGs, file names, size limit, no conflict markers |
| [build](Action-build) | Runs the repo's `build.bat`/`build.sh` and exposes the Python of the venv it created |
| [check-version](Action-check-version) | Compares the `pyproject.toml` version with the latest published release |
| [dev-dependency-check](Action-dev-dependency-check) | Fails when a `pyproject.toml` dependency pins a pre-release version; skips PR bases that are not guarded |
| [artifact-link](Action-artifact-link) | Puts the link of a browsable artifact in the run summary and in one PR comment |
| [ci-self-update](Action-ci-self-update) | Merges a CI-only PR directly, as the last job of the PR pipeline |
| [gitflow-sync-open](Action-gitflow-sync-open) | Opens or updates the PR that carries one branch back into another (main → develop) |
| [gitflow-sync-merge](Action-gitflow-sync-merge) | Merges that PR with a merge commit, as the last job of its pipeline |
| [app-ci-inputs](Action-app-ci-inputs) | Fails early when the app's CI is on but `runs-on` or `package` is empty |
| [dev-release-notes](Action-dev-release-notes) | Writes the notes of a dev build; opens with a warning when CI was skipped and who started the run |
| [dev-version](Action-dev-version) | Builds the dev release version `X.Y.Z-dev.<run>` plus its PEP 440 and numeric forms (alias `snapshot-version`) |
| [docs-ci-config](Action-docs-ci-config) | Resolves the lychee arguments, markdownlint globs and config of the docs checks |
| [evidence-check](Action-evidence-check) | The Notion evidence gate behind the workflow of the same name |
| [graphify-update](Action-graphify-update) | Updates the knowledge graph with graphify, forcing the rebuild when refused |
| [import-all](Actions-pyqt#import-all) | Imports every module of a package and fails when any import raises |
| [python-isort-imports](Action-python-isort-imports) | Sorts Python imports with isort and reports how many files changed |
| [installer-test](Action-installer-test) | Installs, starts, updates and uninstalls the real Windows installer and fails with the step that broke |
| [installer-previous](Action-installer-previous) | Downloads the installer of the latest release that ships one, for the update test |
| [inno-setup](Action-inno-setup) | Packages a Nuitka standalone folder into a per-user Windows installer with Inno Setup |
| [nuitka](Action-nuitka) | Builds the `.exe` with Nuitka from the entry module metadata |
| [release-manifest](Action-release-manifest) | Writes the signed `latest.json` an app reads to find its newest version |
| [Plugin actions](Actions-plugins) | `plugin-validate`, `plugin-lint`, `plugin-version-set`, `plugin-release-plan`, `plugin-release-prepare`, `plugin-eval`, `plugin-eval-usage`, `eval-scope` |
| [optional-pytest](Actions-pyqt#optional-pytest) | Runs pytest on a folder when it exists and has tests; otherwise skips with a notice |
| [jobs-result](Action-jobs-result) | Final gate of a job graph: green only if every needed job succeeded |
| [pr-title-recheck](Action-pr-title-recheck) | Workflow-side logic of the title recheck |
| [pr-title-check](Action-pr-title-check) | Reads the release type from a PR title or squash commit subject; fails a merge that carries none |
| [Python actions](Actions-python) | `python-check`, `python-unit-test`, `python-package-build` |
| [python-lock](Action-python-lock) | Limits the job's `pip install` to the versions in the project's `uv.lock` |
| [releases-file](Action-releases-file) | Keeps a `RELEASES.md` table with the current release of each component |
| [Script checks](Actions-scripts) | `shell-lint`, `text-guard`, `shell-unit-test` (alias `bats-run`), `node-unit-test` (alias `node-test`) |
| [snapshot-commit](Actions-ui-snapshot#snapshot-commit) | Commits only the baselines folder as the bot |
| [snapshot-report](Actions-ui-snapshot#snapshot-report) | Classifies the UI snapshot report, publishes the comment, guards and closes the accept flow |
| [snapshot-version](Action-snapshot-version) | Old name of `dev-version` (alias until the next major) |
| [to-zip](Action-to-zip) | Compresses a file into a `.zip` next to it |
| [version-bump](Action-version-bump) | Computes the next version from the latest release tag (optionally per suffix) plus a bump type |
| [python-ruff-lint](Action-python-ruff-lint) | Installs a pinned Ruff and lints the caller's Python with its own config |
| [openapi-lint](Action-openapi-lint) | Lints an OpenAPI description with a pinned Redocly CLI |
| [python-ruff-imports](Action-python-ruff-fix#python-ruff-imports) | Sorts Python imports with a pinned Ruff |
| [python-ruff-format](Action-python-ruff-fix#python-ruff-format) | Formats Python files with a pinned Ruff |
| [gitleaks](Action-gitleaks) | Scans the commits of a pull request for secrets with a pinned, checksum-verified gitleaks |
| [zizmor](Action-zizmor) | Installs a pinned zizmor and audits workflows and actions offline |
| [git/actions-cache-clear](Action-git#actions-cache-clear) | Deletes an Actions cache entry by key |
| [git/actions-notice](Action-git#actions-notice) | Emits a notice annotation when the message is set |
| [git/badge-update](Action-git#badge-update) | Updates the version badge and release link in the README |
| [git/bot-token](Action-git#bot-token) | Mints a Kings Actions Bot token, falling back to the default token |
| [git/branch-check](Action-git#branch-check) | Fails the run when not on the expected branch |
| [git/branch-release](Action-git#branch-release) | Computes the bump, creates `release/<version>` and bumps `pyproject.toml` |
| [git/commit-bot](Action-git#commit-bot) | Commits what changed as the Kings Actions Bot and pushes |
| [git/major-tag-move](Action-git#major-tag-move) | Moves the major tag (`v2`) with a single forced push, as the bot |
| [git/pr-ensure](Action-git#pr-ensure) | Creates the PR of a branch, or reuses/reopens the existing one |
| [git/release-publish](Action-git#release-publish) | Creates or reuses a release, fills its notes, uploads an optional asset |
| [git/tag-create](Action-git#tag-create) | Creates a tag on the current commit as the bot, moving it if it exists |
| [git/tag-delete](Action-git#tag-delete) | Deletes the test tag of a published version |

## More

- [Maintenance](Maintenance): how a release of this repo happens.
- Full reference and long input tables: the [README](https://github.com/Kings-Platform/KingsActions#readme).
- [Standards](Standards): PR titles, labels, branches, pinning, adding a new action.
