# Delivery graph standard

Every workflow that delivers on a push to `main` shows the same boxes, in this order:
`ci` → `release` → `deploy`. This is the detail of flows 3 and 4 of
[the four flows](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/README.md), the standard every
repository follows.

#### Index

- [The boxes](#the-boxes)
- [Hardening](#hardening)
- [Concurrency groups](#concurrency-groups)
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
  each with its own `needs: release` and `if:`. Each box is then named after where it takes the release:
  `deploy / tag`, `deploy / package`, `deploy / site`.

## Hardening

- Every workflow starts with `permissions: {}`; each job grants only what it needs.
- `release` and `deploy` serialize with a `concurrency` group and `cancel-in-progress: false`, so a
  merge never cancels a release in flight. They also set `queue: max`, so consecutive runs wait in
  order instead of a pending one being replaced. actionlint 1.7.12 rejects the key, so the repo's
  `.github/actionlint.yaml` ignores that one message until a release knows it.
- Where the group sits differs: see [Concurrency groups](#concurrency-groups).
- Every `deploy` declares an `environment` with `name` and `url` (the release page or the package
  page): see [Environments](#environments).
- Writes are made as the [Kings Actions Bot](Kings-Actions-Bot).

## Concurrency groups

| Workflow | Group | Level |
|---|---|---|
| `main` (this repo) | `release` | Workflow: covers `ci`, `release`, `deploy / tag` and `deploy / site`; the last two set none |
| `plugin-release` | `plugin-release-<repo>` on `release`; `plugin-deploy-<repo>-<suffix>` on each `deploy` matrix entry | Job |
| `python-module-release` | `python-module-release-<repo>` on `release` (it has no `deploy` job) | Job |
| `python-module-dev-release` | none: a manual run, and the run number keeps each pre-release unique | n/a |
| `app-dev-release` | none: a manual run, same reason | n/a |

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
| `main` (this repo) | `ci` (`pipeline`) → `release` → `deploy / tag` (`major-tag-move`) → `deploy / site` ([site-publish](Action-site-publish)) |
| [plugin-release](Workflow-plugin-release) | `ci` ([plugin-ci](Workflow-plugin-ci)) → `release` (one bot commit) → `deploy` (matrix: tag and Release of each plugin) |
| [python-module-release](Workflow-python-module-release) | `ci` ([python-module-ci](Workflow-python-module-ci)) → `release`; the caller adds `deploy` (PyPI) |
| [python-module-dev-release](Workflow-python-module-dev-release) | `ci` (skippable with `skip-ci`) → `dev-release` (tag, pre-release, package); no PyPI deploy. Manual run, so no `concurrency` group |
| [site-publish](Workflow-site-publish) | The `deploy` box of a caller, after its `release`: one job, `site`: check that Pages is on → [site-build](Action-site-build) on the release tag → deploy to GitHub Pages. Skipped unless `released` is `'true'`. A caller that wants its own job name uses the [site-publish action](Action-site-publish) |
| [app-distribution](Workflow-app-distribution) | `validation` → `app-distribution` (one Windows job, only when the version changed: the [pyqt-app-ci](Actions-pyqt#pyqt-app-ci) steps with `ci`, opt-in and unskippable, then build, installer and its test with `installer`, unskippable) → `release-publish`. Partly on the standard: build and release are still separate jobs; the workflow exposes `released` and `tag` |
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
