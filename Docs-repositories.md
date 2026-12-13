# Docs repositories

A repo that is only Markdown (no code, no deploy) is checked by one reusable workflow,
[docs-ci](Workflow-docs-ci). It makes no network call, so it cannot flake on an outside site. Source of
truth: [README](https://github.com/Kings-Platform/KingsActions#docs-repositories).

| Part | Tool | What it checks |
|---|---|---|
| `links` job | [lychee](https://github.com/lycheeverse/lychee) with `--offline --include-fragments` | Relative links to files and `#heading` anchors (same file or another) resolve; `http(s)` links are not requested |
| `markdownlint` job | [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) | Structure: heading levels, list style, fenced code language (`MD040`), trailing spaces, table shape |

Both jobs get their settings from [docs-ci-config](Action-docs-ci-config).

## Markdownlint config

When the repo has its own config (`.markdownlint-cli2.*` or `.markdownlint.*`) it is the only one
used. Otherwise the default applies: the stock rules, with prose wrapped at 120 columns (`MD013`,
tables and code excluded), compact table separators `| --- |` (`MD060`), inline HTML allowed (`MD033`)
and `MD024` (duplicate headings) only for sibling headings.

## Caller

```yaml
# <consumer>/.github/workflows/docs-ci.yml
name: docs-ci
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

| Input | Default | What it does |
|---|---|---|
| `links` | `true` | Turns the offline link and anchor check on |
| `lint` | `true` | Turns markdownlint on |
| `paths` | `**/*.md` | Markdown globs to check, one per line |
| `exclude` | `''` | Globs to skip, one per line (for the link check they become `--exclude-path` regexes) |

## Docs eval

Lint and links check the form. [docs-eval](Workflow-docs-eval) checks the content: an AI answers YAML
cases (question, expected points, sources) reading only the repo, and a judge model scores the answer.
Haiku by default, Sonnet by input; informative unless `fail-on-error`.
