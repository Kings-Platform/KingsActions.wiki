# Delivery graph standard

Every workflow that delivers on a push to `main` shows the same boxes, in this order:
`ci` → `release` → `deploy`. Source of truth: [README](https://github.com/Kings-Platform/KingsActions#delivery-graph-standard).

#### Index

- [The boxes](#the-boxes)
- [Hardening](#hardening)
- [Environments](#environments)
- [Who follows it](#who-follows-it)
- [PyPI exception](#pypi-exception)

## The boxes

| Box | What it does | Permissions |
|---|---|---|
| `ci` | Lint, tests and build check of that commit. `release` has `needs: ci`, so a failing check never releases | `contents: read` |
| `release` | Its **first step** reads the release type from the PR title or label ([pr-title-check](Action-pr-title-check) with `required: 'false'`). Every later step is guarded by an `if:` on `major`, `minor` or `patch` | `contents: write` |
| `deploy` | `needs: release` and `if: needs.release.outputs.released == 'true'`. Takes the release to where it is consumed: per-plugin GitHub Releases, the package on PyPI, the static site on GitHub Pages, the moved major tag | what the target needs |

- A `[NONE]` title or the `no-version` label: the `release` job ends **green** at its first step with
  `released: 'false'`, no version is computed and `deploy` is skipped.
- A merge from a PR with **no type and no label** is not silent: the first step fails the job (see
  [Versioning](Versioning#a-merge-without-a-type-fails)). A direct push with no type still ends green
  with a warning.
- `release` outputs `released`, `version` and `tag`; `deploy` reads them.
- A repo with nothing to deploy stops at `ci` → `release`. There is no separate `plan` job and no
  job mixes testing with version, tag, release or publish.
- A workflow may have **several `deploy` boxes in parallel** (for example a package and a docs site),
  each with its own `needs: release` and `if:`.

## Hardening

- Every workflow starts with `permissions: {}`; each job grants only what it needs.
- `release` and `deploy` serialize with a `concurrency` group and `cancel-in-progress: false`, so a
  merge never cancels a release in flight. They also set `queue: max`, so consecutive runs wait in
  order instead of a pending one being replaced. actionlint 1.7.12 rejects the key, so the repo's
  `.github/actionlint.yaml` ignores that one message until a release knows it.
- Every `deploy` declares an `environment` with `name` and `url` (the release page or the package
  page): see [Environments](#environments).
- Writes are made as the [Kings Actions Bot](Kings-Actions-Bot).

## Environments

The name says **where the delivery goes**, never what the job does (`pypi`, not `publish`), in lowercase:

| Use | Name | Protection |
|---|---|---|
| Publish to a destination outside the repository | The destination: `pypi`, `github-pages` (the name GitHub gives to Pages) | Deployment branches limited to the release branch (`main`) |
| GitHub Release or moved major tag | `release` ([plugin-release](Workflow-plugin-release) takes another name in its `environment` input) | None |
| Wait for a person's approval | What is approved: `release-evidence` | Required reviewer |

GitHub creates an environment on its first use with no protection, so create a publishing one **before**
the first deploy: Settings → Environments → New environment → Deployment branches and tags → Selected
branches and tags → `main`. Without the limit, anyone who can push a branch could publish from it.

The PyPI trusted publisher holds the environment name: renaming it means changing it on PyPI too.

## Who follows it

| Workflow | Graph |
|---|---|
| `main` (this repo) | `ci` (`validate`) → `release` → `deploy` (`major-tag-move`) |
| [plugin-release](Workflow-plugin-release) | `ci` ([plugin-ci](Workflow-plugin-ci)) → `release` (one bot commit) → `deploy` (matrix: tag and Release of each plugin) |
| [python-module-release](Workflow-python-module-release) | `ci` ([python-module-ci](Workflow-python-module-ci)) → `release`; the caller adds `deploy` (PyPI) |
| [python-module-dev-release](Workflow-python-module-dev-release) | `ci` (skippable with `skip-ci`) → `dev-release` (tag, pre-release, package); no PyPI deploy. Manual run, so no `concurrency` group |
| [site-publish](Workflow-site-publish) | The `deploy` box of a caller, after its `release`: `check` (Pages is on) → `build` ([site-build](Workflow-site-build) on the release tag) → `deploy` (GitHub Pages). Skipped unless `released` is `'true'` |
| [app-distribution](Workflow-app-distribution) | `validation` → `app-distribution` (one Windows job, only when the version changed: the [pyqt-app-ci](Actions-pyqt#pyqt-app-ci) steps with `ci`, opt-in and unskippable, then build, installer and its test with `installer`, unskippable) → `release-publish`. Partly on the standard: build and release are still separate jobs without the `released` output |
| [app-dev-release](Workflow-app-dev-release), [app-snapshot](Workflow-app-snapshot) | `dev-version` → `ci` (opt-in, skippable with `skip-ci`) → build → `installer-test` (with `installer`, skippable with `skip-installer-test`) → `release-publish`. Same caveat |
| [publish-release](Workflow-publish-release), [pr-release](Workflow-pr-release) | Not on the standard yet: check and publish in one job, or a release branch |

A job after a skipped `ci` is skipped too unless its `if` has a status function, so every job after a
skippable or opt-in `ci` tests its ancestors with `!cancelled()` (as `plugin-release`'s `deploy` does).

A nested `ci` call runs on the same commit and counts toward the caller's check names
(`release / ci / ...`). GitHub allows up to ten levels of nested reusable workflows, and a nested
workflow's token permissions can only be the same or narrower than the caller's.

## PyPI exception

PyPI trusted publishing cannot run inside a reusable workflow, so `python-module-release` stops at
`release` and the **caller** owns the `deploy` job. See [Python modules](Python-modules).
