# Workflow: publish-release

`Kings-Platform/KingsActions/.github/workflows/publish-release.yml@v2`

Checks the branch (`main`) and the `pyproject.toml` version and, when it is greater than the latest
release, publishes the release `<tag-prefix><version>` on the triggering commit and deletes the
matching test tag.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `tag-prefix` | No | `''` | Prefix of the tag and release name (e.g. `v`) |
| `test-tag-pattern` | No | `{major}.{minor}-Test` | Test tag deleted after publishing; empty = none |

## Outputs

| Name | Description |
|---|---|
| `changed` | `'true'` when the version changed and the release was published |
| `version` | Version from `pyproject.toml` (`x.y.z`) |

## Caller permissions

`contents: write`, `pull-requests: read`.

## Usage

```yaml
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

Steps: [branch-check](Action-git#branch-check), [check-version](Action-check-version),
[release-publish](Action-git#release-publish), [tag-delete](Action-git#tag-delete).
