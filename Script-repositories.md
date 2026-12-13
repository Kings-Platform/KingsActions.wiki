# Script repositories

Repos of shell, Python and Node scripts are checked by one reusable workflow,
[scripts-pipeline](Workflow-scripts-pipeline) (one graph per PR: `Verify`, `Tests`, `Result`; it supersedes
[scripts-ci](Workflow-scripts-ci)), plus [pr-title-recheck](Workflow-pr-title-recheck) for title edits. Its parts are independent actions that can also be used alone.
Source of truth: [README](https://github.com/Kings-Platform/KingsActions#one-workflow-per-pr).

| Part | Action | Skips itself when |
|---|---|---|
| Shell lint (syntax, shellcheck, forbidden regexes, shebang, conflict markers) | [shell-lint](Actions-scripts#shell-lint) | there is no shell file |
| Private names | [text-guard](Actions-scripts#text-guard) | the secret `private-names` is unset |
| Bats tests | [shell-unit-test](Actions-scripts#shell-unit-test) (alias `bats-run`) | there is no `.bats` file |
| Python compile and unittest | [python-check](Actions-python#python-check) | `python: false` |
| Node check and tests | [node-unit-test](Actions-scripts#node-unit-test) (alias `node-test`) | `node: false` (default) |
| A repo script of its own | `extra-script` input | it is empty |

Each runner of `os` (default Linux and macOS) is one job, so BSD tools and the macOS `/bin/bash`
3.2 are covered. Only tracked files are scanned. `bash32-portable`, `forbid-echo-e` and `shebang`
keep scripts portable.

> [!NOTE]
> A script repo has no release flow of its own here: if it versions by tag, use the
> [PR-title flow](Versioning) with [Delivery graph](Delivery-graph).
