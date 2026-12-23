# Workflow: site-build

`Kings-Platform/KingsActions/.github/workflows/site-build.yml@v2`

Builds a static site and uploads it as a short-lived artifact so a person can open it. It never
publishes. It is one job of a pull request pipeline (a PR starts a single workflow), so a broken link
or a warning that makes the generator exit non-zero fails the PR. [site-publish](Workflow-site-publish)
builds the release with the same action, [site-build](Action-site-build), where the steps are. Nothing in it is
specific to a site generator; Python is the only runtime.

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
| `wiki` | No | `false` | Clone the wiki and export its folder ([Texts from the wiki](#texts-from-the-wiki)) |
| `wiki-env` | No | `DOCS_WIKI` | Variable that receives the wiki folder |
| `wiki-wait` | No | `false` | Wait for the merged PR's wiki branch to be published first |
| `wiki-wait-timeout` | No | `600` | Seconds before that wait fails |
| `upload` | No | `true` | Upload the site as a normal artifact |
| `artifact-name` | No | `site` | |
| `retention-days` | No | `3` | |
| `pages-artifact` | No | `false` | Also upload the Pages artifact (used by `site-publish`) |

Outputs: `size`, the size of the site in bytes, and `pages-artifact-name`, empty when `pages-artifact` is off.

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

The job is in the `needs` of `Result`, so a broken site blocks the merge like any other check. The site is in
the run's artifacts as `site`.

## Texts from the wiki

With `wiki: true` the build clones `<repository>.wiki.git` and exports the folder in the variable
`wiki-env` (default `DOCS_WIKI`), so the generator reads the texts from there:

- **In a PR** the wiki branch `pr-<number>` is used when it exists, else the published branch. That is the
  branch where [Wiki sync](Workflow-wiki-sync) expects the PR's wiki changes, so the PR's site already shows the
  texts the PR brings.
- **After a release** `wiki-sync` runs on `pull_request: closed`, in parallel with the release, so the
  published wiki may still lack the merge's texts. With `wiki-wait: true` (the default of `site-publish`)
  the build first finds the merged PR of the pushed commit, then polls the wiki until `pr-<number>` is gone.
  `wiki-merge` pushes the default branch before it deletes the branch, so "gone" means "published". A
  commit with no PR, or a PR without a wiki branch, returns at once. After `wiki-wait-timeout` seconds
  (default 600) it fails and names the PR: a wiki merge conflict keeps the branch, and re-running the job
  after fixing it is enough.

The wiki is cloned with the job's `GITHUB_TOKEN` (`contents: read`), which also works for a private
repository.

## Notes

- Checks out the full history: a git-versioned backend such as hatch-vcs reads the tags.
- With `wiki: true` in a PR, the wiki branch `pr-<number>` is used when it exists, else the published
  wiki ([wiki-checkout](Action-wiki-checkout)).
- The command's exit code is the verdict: a generator that exits non-zero on a broken link or a warning fails
  the job. A command that exits `0` but leaves `site-dir` missing or empty, or an HTML page empty, fails too.
- `runs-on` picks another runner for a generator that draws images whose fonts must match others already made
  there (e.g. `windows-2025`). On Windows the command runs in `cmd`.
