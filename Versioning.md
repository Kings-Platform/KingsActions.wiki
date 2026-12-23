# Versioning

How a version is decided, for this repo and for consumers. How this repo's own release runs: [Maintenance](Maintenance).

#### Index

- [Type by PR title](#type-by-pr-title)
- [No version](#no-version)
- [A merge without a type fails](#a-merge-without-a-type-fails)
- [Tags](#tags)
- [Dev releases](#dev-releases)
- [Suffix tags](#suffix-tags)
- [RELEASES.md](#releasesmd)
- [Where each flow reads the type](#where-each-flow-reads-the-type)
- [Migrating from v1 to v2](#migrating-from-v1-to-v2)

## Type by PR title

`[CARD-1][TYPE] Title`: the card is optional, `TYPE` is `MAJOR`, `MINOR`, `PATCH` or `NONE`,
case-insensitive. The release happens **after the merge**, with tags only: nothing is committed
(the plugin flow is the exception: it pushes one bot commit). Merge by **squash**, so the commit
subject is the title. The check is the [pr-title-check](Action-pr-title-check) action, run on the PR
by [pr-title](Workflow-pr-title) and after the merge by each release workflow.

## No version

- `[NONE]` in the title (the word is the input `none-keyword`), or
- the label `no-version` (input `no-version-label`) on a PR without a type.

The title wins when both exist. Either way nothing is released, the `release` job ends green with
`released: 'false'` and `deploy` does not run (see [Delivery graph](Delivery-graph)).

## A merge without a type fails

A merge that carries no type must not skip its release silently. On a `push` event the `release`
job **fails** when the commit came from a pull request whose squash subject has no type and which
has no `no-version` label (it is the [pr-title-check](Action-pr-title-check) guard, run as the first
step of every release workflow).

- The message names the PR and the two ways out: put `[MAJOR|MINOR|PATCH|NONE]` in the subject, or
  add the label to the PR and **re-run the job** (labels are read live).
- Editing the PR title afterwards does not help: the merged subject is what the release came from, so
  the run fails and says so. To release that merge anyway, run the workflow manually with a release
  type (`plugin-release`, `python-module-release`) or merge a follow-up PR.
- A direct push (no PR) keeps the old behavior: no release and a warning.
- Reverts and any other commit made in the GitHub UI go through a PR too, so they need a type as well.
- It needs `pull-requests: read` (the release jobs have it) and is on by default; the input
  `require-type-on-push: 'false'` of the action turns it off.

## Tags

The latest published release tag is the single source of truth for the version: there is no version
in `pyproject.toml`. Drafts and pre-releases do not count. A re-run reuses the version already on the
commit.

| Tag | Example | Behavior |
|---|---|---|
| Exact | `v2.1.0` | Never moves |
| Major | `v2` | Moves to every compatible release |

Consumers reference the major tag, never `@main` or an exact version.

## Dev releases

A dev build of a branch is not a release and has no type. It is tagged `X.Y.Z-dev.N`, where `X.Y.Z`
is the **next** version and `N` the run number; `check-version`, `version-bump` and the release
workflows ignore these tags. Format, the `bump` input and the flows: [Dev releases](Dev-releases).

## Suffix tags

A repo that releases several components gives each one its own sequence with a suffix, number first:
`1.2.0-wd`, `1.2.0-core`. [version-bump](Action-version-bump) takes `tag-suffix` and counts only the
tags with that suffix; [git/release-publish](Action-git#release-publish) takes the same `tag-suffix`.
[plugin-release](Workflow-plugin-release) builds on it, one suffix per plugin.

## RELEASES.md

[releases-file](Action-releases-file) keeps a table with the current release of each component of a
multi-component repo. It only writes the file; the caller commits it with the run's other changes
([plugin-release](Workflow-plugin-release) does it in its single bot commit).

## Where each flow reads the type

| Flow | Reads the type from |
|---|---|
| This repo, [python-module-release](Workflow-python-module-release), [plugin-release](Workflow-plugin-release) | The squash subject of the pushed commit; a manual run takes `release-type` |
| [publish-release](Workflow-publish-release), [app-distribution](Workflow-app-distribution) | The `pyproject.toml` version compared with the latest release (app flow) |
| [pr-release](Workflow-pr-release) | The `bump` input |
| [python-module-dev-release](Workflow-python-module-dev-release), [app-dev-release](Workflow-app-dev-release) | No type: the `bump` input only decides how far the next version is ([Dev releases](Dev-releases)) |

## Migrating from v1 to v2

Breaking changes for consumers that move from `@v1` to `@v2`:

| Change | What to do |
|---|---|
| `evidence-check` publishes no check run; the job itself is the gate | Require the **job** (of your own workflow) in the branch protection instead of the `evidence-approved` check |
| `evidence-check` input `check-name` removed | Delete it from `with:` (a reusable workflow rejects unknown inputs) |
| `evidence-check` permissions: `checks: write` no longer needed; `actions: write` is | Grant `actions: write`, `pull-requests: read`, `contents: read` |
| `evidence-check` with no evidence link passes by default (v1 failed) | Pass `require-evidence: 'true'` to keep the old rule |
| `evidence-check` input `pr-property` now fails when the property is missing or unreadable (v1 approved with a warning) | Use a `url` or `rich_text` property |
| `evidence-check` fails the job on Notion or GitHub errors (outage, bad token) | Nothing: it used to report "not approved" |
| Actions `release-label` and the `release:*` labels are gone | Put the type in the PR title |
| `version-bump` no longer writes `pyproject.toml`; outputs `version` and `reused` (no `changed`) | Read the version from its output |
| `check-version` fails when `gh release list` fails (it used to assume no release) | Give the job `GH_TOKEN` and `contents: read` |
| `release-publish`, `publish-release` and `app-distribution` create the tag on the triggering commit (`target`) | Nothing, unless the release was meant to come from the default branch tip |
| `tag-create` moves a tag with a forced push instead of deleting it first | Nothing |
| `isort` and `graphifyy` installs are pinned | Nothing |
