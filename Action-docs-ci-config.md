# Action: docs-ci-config

`Kings-Platform/KingsActions/actions/docs-ci-config@v2`

Resolves the settings of the docs checks from the inputs: the arguments of an offline
[lychee](https://github.com/lycheeverse/lychee) link check, the markdownlint globs and the markdownlint
config. The caller's own markdownlint config wins; the light default shipped in the action folder is
used only when the caller has none. Shared by both jobs of [docs-ci](Workflow-docs-ci), so they cannot
diverge.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `paths` | No | `**/*.md` | Markdown globs to check, one per line |
| `exclude` | No | `''` | Globs to skip, one per line. Empty = none |

## Outputs

| Name | Description |
|---|---|
| `lychee-args` | Arguments for lychee, shell-quoted: `--offline --include-fragments --no-progress`, one `--exclude-path` regex per excluded glob, then the paths |
| `globs` | markdownlint globs, one per line, exclusions negated with `!` |
| `markdownlint-config` | Path of the default markdownlint config; **empty** when the caller has its own |

## Permissions

None.

## Usage

```yaml
- id: config
  uses: Kings-Platform/KingsActions/actions/docs-ci-config@v2
  with:
    exclude: |
      drafts/**
- uses: lycheeverse/lychee-action@<sha>
  with:
    args: ${{ steps.config.outputs.lychee-args }}
- uses: DavidAnson/markdownlint-cli2-action@<sha>
  with:
    config: ${{ steps.config.outputs.markdownlint-config }}
    globs: ${{ steps.config.outputs.globs }}
```

## Notes

- A caller config is any of `.markdownlint-cli2.{jsonc,yaml,cjs,mjs}` or
  `.markdownlint.{jsonc,json,yaml,yml,cjs,mjs}` in the workspace root. When one exists the `config`
  output is empty and markdownlint-cli2 finds it by itself, so the default's disabled rules are not
  merged in.
- The default disables `MD013` (line length), `MD033` (inline HTML), `MD041` (first line a heading) and `MD060` (table column alignment)
  and restricts `MD024` (duplicate headings) to siblings. Everything else stays on.
- `exclude` globs become `--exclude-path` regexes for lychee (`**` crosses folders, `*` and `?` stay in
  one) and `!glob` entries for markdownlint.
