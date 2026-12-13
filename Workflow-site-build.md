# Workflow: site-build

`Kings-Platform/KingsActions/.github/workflows/site-build.yml@v2`

Builds a static site and uploads it as a short-lived artifact so a person can open it. It never
publishes. It is one job of a pull request pipeline (a PR starts a single workflow), so a broken link
or a warning that makes the generator exit non-zero fails the PR. [site-publish](Workflow-site-publish)
reuses it for the release build. The steps are in [site-build (action)](Action-site-build).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `command` | Yes | | Shell command that builds the site, e.g. `python -m docs_site` |
| `site-dir` | Yes | | Folder the command writes, relative to `working-directory` |
| `ref` | No | the run's ref | Branch, tag or SHA to build |
| `runs-on` | No | `ubuntu-latest` | Runner of the build; pick the one whose fonts the generated images must match |
| `python-version` | No | `3.13` | |
| `working-directory` | No | `.` | Folder with `pyproject.toml` |
| `install` | No | `.` | `pip install` arguments, e.g. `-e ".[docs]"`. Empty = skip |
| `qt` | No | `false` | Qt runtime libraries on Linux and `QT_QPA_PLATFORM=offscreen` |
| `env` | No | | Extra environment, one `KEY=value` per line |
| `wiki` | No | `false` | Clone the wiki and export its folder (see below) |
| `wiki-env` | No | `DOCS_WIKI` | Variable that receives the wiki folder |
| `wiki-wait` | No | `false` | Wait for the merged PR's wiki branch to be published first |
| `wiki-wait-timeout` | No | `600` | Seconds before that wait fails |
| `upload` | No | `true` | Upload the site as a normal artifact |
| `artifact-name` | No | `site` | |
| `retention-days` | No | `3` | |
| `pages-artifact` | No | `false` | Also upload the Pages artifact (used by `site-publish`) |

Output: `size`, the size of the site in bytes.

## Caller permissions

`contents: read` and `pull-requests: read` on the calling job.

## Usage

```yaml
jobs:
  docs-site:
    permissions:
      contents: read
      pull-requests: read
    uses: Kings-Platform/KingsActions/.github/workflows/site-build.yml@v2
    with:
      install: -e ".[docs]"
      command: python -m docs_site
      site-dir: build/docs-site/site
      qt: true
      wiki: true

  result:
    needs: [verify, tests, docs-site]
```

## Notes

- Checks out the full history: a git-versioned backend such as hatch-vcs reads the tags.
- With `wiki: true` in a PR, the wiki branch `pr-<number>` is used when it exists, else the published
  wiki ([wiki-checkout](Action-wiki-checkout)).
- A build that exits `0` but leaves `site-dir` missing or empty fails.
