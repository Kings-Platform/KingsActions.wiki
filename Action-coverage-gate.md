# Action: coverage-gate

`Kings-Platform/KingsActions/actions/coverage-gate@v2`

Test coverage gate for a pull request, wrapped around the tests the job already runs, so they run once.
It judges the lines the PR adds or changes and the total. The project opts in by configuring coverage (a
`[tool.coverage]` table in `pyproject.toml`, or a `.coveragerc`), which also says what to measure and
omit; without one, both parts skip with a notice.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `part` | | `enable` before the tests, `check` after them |
| `base-ref` | `''` | Base branch of the pull request. Empty (a push) skips the check |
| `min-new-code` | `80` | Minimum coverage, in percent, of the lines the PR adds or changes |
| `min-total` | `80` | Minimum total coverage (lines and branches, as coverage.py counts) |
| `pytest-cov-version`, `diff-cover-version` | pinned | Tool versions installed by `enable` and `check` |
| `working-directory` | `.` | Folder of the project |

## Permissions

None: it writes nothing to the PR, only the job summary and annotations.

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0               # diff-cover needs the history
    persist-credentials: false
- run: python -m pip install -e ".[test]"
- uses: Kings-Platform/KingsActions/actions/coverage-gate@v2
  with:
    part: enable                 # sets PYTEST_ADDOPTS for every pytest run after it
    base-ref: ${{ github.base_ref }}
- uses: Kings-Platform/KingsActions/actions/optional-pytest@v2
  with:
    path: tests
- uses: Kings-Platform/KingsActions/actions/coverage-gate@v2
  with:
    part: check
    base-ref: ${{ github.base_ref }}
    min-new-code: '80'
    min-total: '80'
```

## Notes

- The new lines are `git diff origin/<base>...HEAD`: the diff against the merge base, so a branch that is behind its
  base is not judged for the base's lines. On a `pull_request` checkout (the merge commit) that is exactly the PR's
  own change. A PR that changes no measured file passes the new-code limit.
- `[tool.coverage.run] relative_files = true` is needed when the tests run on a different OS than the report is read.
- On a pull request, `enable` fails when the base branch has the coverage configuration and the PR does not (read with
  `git show origin/<base>:pyproject.toml`), so deleting it cannot switch the gate off; with neither, it skips. `check`
  fails when the tests left no coverage data (e.g. `--no-cov` or `-p no:cov` in `addopts`): no data is red, never green.
  Pass `base-ref` to both parts.
- The limits are only the inputs: the project's `fail_under` and any `[tool.diff_cover]` table are never read, so a
  project cannot move them (a reusable workflow that hardcodes the inputs keeps them out of the caller's hands too).
- The summary lists what the project's coverage configuration omits, so a widened `omit` is visible in review.
- The job summary has both numbers and the new lines without tests; when the gate fails, those lines are annotated on
  the PR (up to 10 ranges, the summary lists all).
