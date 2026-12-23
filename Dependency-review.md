# Dependency review

What the `Dependency review` step of a pull request checks, and what to do when it is red.

[plugin-pipeline](Workflow-plugin-pipeline), [scripts-pipeline](Workflow-scripts-pipeline) and this repository's own CI run
[`dependency-review-action`](https://github.com/actions/dependency-review-action) in `Verify` on pull
requests. It reads only what the pull request adds or changes, and only high and critical
vulnerabilities fail, in any scope (runtime, development or unknown): a CI-only tool also runs with the
repository's token. It needs a public repository or GitHub Advanced Security.

## What it catches

- **Catches:** an exact version (`==`), a range whose versions are all vulnerable, `package-lock.json`,
  `uv.lock`, an action used by exact tag (`@v40.0.0`) or by a major tag whose versions are all vulnerable
- **Does not see:** a dependency with no version, an open range (`>=x`), an action pinned by SHA, a major
  tag (`@v4`) with only some vulnerable versions

## When it is red

Move to the patched version shown in the job summary. When the log shows an API error
instead of a vulnerability, re-run the job. No input covers a false alarm or an accepted risk: talk to
the owner.
