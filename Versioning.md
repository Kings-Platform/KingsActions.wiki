# Versioning

How a version is decided, for this repo and for consumers. Source of truth:
[README](https://github.com/Kings-Platform/KingsActions#versioning). How this repo's own release runs: [Maintenance](Maintenance).

#### Index

- [Type by PR title](#type-by-pr-title)
- [No version](#no-version)
- [Tags](#tags)
- [Suffix tags](#suffix-tags)
- [RELEASES.md](#releasesmd)
- [Where each flow reads the type](#where-each-flow-reads-the-type)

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

## Tags

The latest published release tag is the single source of truth for the version: there is no version
in `pyproject.toml`. Drafts and pre-releases do not count. A re-run reuses the version already on the
commit.

| Tag | Example | Behavior |
|---|---|---|
| Exact | `v2.1.0` | Never moves |
| Major | `v2` | Moves to every compatible release |

Consumers reference the major tag, never `@main` or an exact version.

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
