# Action: docs-eval

`Kings-Platform/KingsActions/actions/docs-eval@v2`

Runs the eval cases of a docs repository with the Claude Code CLI: loads the YAML cases, selects the
ones to run, has a model answer each from the repo's files and a judge model check the answer, and
writes the summary and a JSON report. Used by the [docs-eval](Workflow-docs-eval) workflow, which
installs Python, PyYAML and the CLI before calling it.

## Inputs

Same as the [workflow](Workflow-docs-eval#inputs), plus:

| Name | Required | Default | Description |
|---|---|---|---|
| `base-sha` | No | `''` | Pull request base commit, for `changed-only`. Empty = every case |
| `timeout-seconds` | No | `300` | Timeout of each `claude` call |
| `output-dir` | No | `docs-eval-report` | Where `result.json` is written |

## Permissions

`contents: read`. Needs `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` in the environment.

## Notes

- Each call runs `claude -p --output-format json --setting-sources "" --strict-mcp-config`, so no
  user settings, hooks or MCP servers leak in; the answer gets only `Read`, `Grep` and `Glob`, the
  judge no tools.
- The answer runs in a temporary copy of the repo without the cases folder and `.git`, so the model
  can't read the expected points.
- A failing or timed-out call counts as one failed run, not as a crash.
