# Actions: Claude Code plugins

The actions behind [plugin-ci](Workflow-plugin-ci), [plugin-release](Workflow-plugin-release) and
[plugin-eval](Workflow-plugin-eval). Overview: [Claude Code plugins](Claude-Code-plugins).

#### Index

- [plugin-validate](#plugin-validate)
- [plugin-lint](#plugin-lint)
- [plugin-version-set](#plugin-version-set)
- [plugin-release-plan](#plugin-release-plan)
- [plugin-release-prepare](#plugin-release-prepare)
- [plugin-eval](#plugin-eval)
- [plugin-eval-usage](#plugin-eval-usage)
- [eval-scope](#eval-scope)

## plugin-validate

Runs `claude plugin validate` on the repo root and on every local plugin of the marketplace. Needs
the Claude Code CLI on `PATH`; no credential. `strict` (default `true`) fails on warnings too.

## plugin-lint

Checks skill and agent frontmatter (name matches the file, description, agent tools and model),
relative Markdown links, `${CLAUDE_PLUGIN_ROOT}` paths and, with `private-names`, names that must not
appear (reported by file and line only).

## plugin-version-set

Writes `version` into a plugin's `.claude-plugin/plugin.json`, keeping key order, indent and the
trailing newline. Writes the file only: commit it with the run's other changes.

## plugin-release-plan

Lists the plugins to release as JSON (`name`, `dir`, `suffix`): the ones whose directory changed
between `before` and `sha`, or the ones named in `plugins` (manual run), or all of `suffixes` when
there is no previous commit. `suffixes` is one `plugin-name=suffix` per line.

## plugin-release-prepare

For each planned plugin, computes the next version (latest published release with its suffix plus
the bump), writes it into `plugin.json` and its row in the releases file
([releases-file](Action-releases-file)) and returns the `matrix` (with the tag), the release-commit
`message` and `release-sha`. On a re-run it reuses the release commit already pushed.

## plugin-eval

Runs `claude plugin eval` on one plugin with a cost ceiling (`max-cost-usd`), writing the HTML report
and the JSON result to `output-dir`. Fails when no credential is set.

## plugin-eval-usage

Reports the tokens and the cost of an eval run as a notice, a step summary table and the outputs
`tokens` and `cost-usd`. Never fails the job. The cost is the CLI's list-price estimate; when the
result has no token count it reads the transcripts, and otherwise says `Token count not reported`.

## eval-scope

`Kings-Platform/KingsActions/actions/eval-scope@v2`

Decides without a checkout whether a PR is worth an eval: output `run` is `true` only for a
`pull_request` that is not a draft, comes from the same repository and changes a file matching `paths`
(globs, one per line; `*` stays inside a folder, `**` crosses; empty = any change). The files come from
`GET /pulls/{n}/files` (a rename counts both paths). Needs `pull-requests: read`. Used by
[plugin-pipeline](Workflow-plugin-pipeline).
