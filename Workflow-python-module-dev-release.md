# Workflow: python-module-dev-release

`Kings-Platform/KingsActions/.github/workflows/python-module-dev-release.yml@v2`

Delivers a [dev build](Dev-releases) of any branch of a Python package: `ci` → `dev-release`
([Delivery graph](Delivery-graph)). The caller triggers it with `workflow_dispatch`.

- `ci`: [python-module-ci](Workflow-python-module-ci), on the dispatched commit, with the same inputs.
- `dev-release`: [dev-version](Action-dev-version) (`source: tags`) reads the highest release tag and
  adds the bump and the run number (`1.2.3` released gives `1.2.4-dev.17`); then
  [release-publish](Action-git#release-publish) creates that tag on the dispatched commit and a
  GitHub **pre-release**; the package is built **from the tag**
  ([python-package-build](Actions-python#python-package-build)) and must carry the PEP 440 form
  `1.2.4.dev17`; the files are attached to the pre-release and uploaded as the artifact `python-dist`.

It does **not** publish to PyPI: dev releases are installed from the GitHub pre-release (wheel URL or
git tag, see [Dev releases](Dev-releases#dev-releases-never-reach-pypi)).

## Requirement on the package

The version must come from the git tag (hatch-vcs, setuptools-scm) and must ignore pre-release tags,
or the build after the first dev release fails. The `pyproject.toml` setting is in
[Dev releases](Dev-releases#hatch-vcs-ignore-pre-release-tags). The build itself sets
`SETUPTOOLS_SCM_PRETEND_VERSION`, so the wheel carries exactly the dev version. A static `version`
fails the version check.

## Inputs

The [python-module-ci](Workflow-python-module-ci) inputs (`python-versions`, `os`, `ruff`, `install`,
`qt`, `build-check`, ...), plus:

| Name | Default | Description |
|---|---|---|
| `bump` | `patch` | `patch`, `minor` or `major`: how the next version is derived from the latest release. An epic that will become a major uses `major` |
| `tag-prefix` | `''` | Prefix of the release tags and of the pre-release tag (`v` gives `v1.2.4-dev.17`) |
| `python-version` | `3.13` | Python of the build |
| `working-directory` | `.` | Folder of the Python project |

It has no `release-type`: there is no type to read.

Optional secret `actions-bot-private-key` ([Kings Actions Bot](Kings-Actions-Bot)).

## Outputs

| Name | Description |
|---|---|
| `version` | Pre-release version, SemVer (`1.2.4-dev.17`) |
| `tag` | Pre-release tag, with the prefix |

## Caller permissions

`permissions: {}` at the top of the caller and `contents: write` on the job.

## Usage

```yaml
# <consumer>/.github/workflows/dev-release.yml
on:
  workflow_dispatch:

permissions: {}

jobs:
  dev-release:
    uses: Kings-Platform/KingsActions/.github/workflows/python-module-dev-release.yml@v2
    permissions:
      contents: write
    # with: bump, tag-prefix, working-directory, ruff, qt, ... (same as python-module-release)
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

There is no `concurrency` group: a manual run, and the run number keeps each pre-release unique.
