# Claude Code plugins

For repos with a marketplace at `.claude-plugin/marketplace.json` (local plugins with
`source: ./plugins/<name>`, or `./` for a single-plugin repo). Source of truth:
[README](https://github.com/Kings-Platform/KingsActions#claude-code-plugins).

| Piece | What it is |
|---|---|
| [plugin-ci](Workflow-plugin-ci) | Pre-merge checks, no credentials: validate, lint, Python tests |
| [plugin-release](Workflow-plugin-release) | `ci` → `release` → `deploy`: each changed plugin gets its own tag sequence |
| [plugin-eval](Workflow-plugin-eval) | `claude plugin eval` with a cost ceiling; spends credit, the caller decides when |
| [Plugin actions](Actions-plugins) | `plugin-validate`, `plugin-lint`, `plugin-version-set`, `plugin-release-plan`, `plugin-release-prepare`, `plugin-eval`, `plugin-eval-usage` |

## Tags

Each plugin has its own sequence `x.y.z-<suffix>` (for example `1.2.0-core`); the suffix is mapped
per plugin in the `suffixes` input. The type comes from the PR title ([Versioning](Versioning)).
The version of every plugin is written to its `plugin.json` and the current releases to
`RELEASES.md` ([releases-file](Action-releases-file)) in **one** bot commit (`[skip ci]`) on
`main`; each tag then points at the `plugin.json` that carries its version. A plugin changed by the
push without a suffix fails the run.

## Typical consumer

- `pre-merge.yml`: [pr-title](Workflow-pr-title) and [plugin-ci](Workflow-plugin-ci).
- `release.yml`: [plugin-release](Workflow-plugin-release) on push to `main` (and a manual run with
  `release-type` and `plugins`), passing `actions-bot-private-key`
  ([Kings Actions Bot](Kings-Actions-Bot)).
- `eval.yml`: [plugin-eval](Workflow-plugin-eval) by `workflow_dispatch` or a label, never on every push.
