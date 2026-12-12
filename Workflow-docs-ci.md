# Workflow: docs-ci

`Kings-Platform/KingsActions/.github/workflows/docs-ci.yml@v2`

Checks a repo of Markdown docs with no code and no network call, so it cannot flake on an outside
site. Two independent jobs, each switched by an input: `links` (local links and heading anchors, with
lychee offline) and `markdownlint` (structure). Both resolve their settings with the
[docs-ci-config](Action-docs-ci-config) action. Overview: [Docs repositories](Docs-repositories).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `links` | No | `true` | Run the offline link and anchor check |
| `lint` | No | `true` | Run markdownlint |
| `paths` | No | `**/*.md` | Markdown globs to check, one per line |
| `exclude` | No | `''` | Globs to skip, one per line |

## Caller permissions

`contents: read`.

## Usage

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  docs:
    uses: Kings-Platform/KingsActions/.github/workflows/docs-ci.yml@v2
    with:
      exclude: |
        drafts/**
```

## Notes

- `links` runs lychee with `--offline --include-fragments`: relative links to files and `#heading`
  anchors must resolve; `http(s)` links are neither requested nor reported. It does not fail when no
  file matches.
- `markdownlint` uses the repo's own config when it has one; otherwise the light default of
  [docs-ci-config](Action-docs-ci-config#notes) applies.
- lychee and markdownlint-cli2 actions are pinned by commit SHA; each job has `contents: read` and a
  checkout without credentials.
