# Workflow: site-publish

`Kings-Platform/KingsActions/.github/workflows/site-publish.yml@v2`

The `deploy` box of a static site: after a release, builds the site from the release **tag** and
deploys it to GitHub Pages. It never enables Pages.

```mermaid
flowchart LR
  C[check] --> B[build] --> D[deploy]
```

| Job | Does |
|---|---|
| `check` | [pages-check](Action-pages-check): fails with what to enable when Pages is off. Skipped unless `released` is `'true'` |
| `build` | [site-build](Workflow-site-build) on `refs/tags/<tag>`, after [wiki-wait](Action-wiki-wait), with the Pages artifact |
| `deploy` | `actions/deploy-pages` in the `github-pages` environment of the caller's repository, one at a time (`concurrency: pages-deploy`) |

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `released` | Yes | | The release job's `released` output; anything but `'true'` skips every job |
| `tag` | Yes | | The release job's `tag` output |
| `command`, `site-dir` | Yes | | As in [site-build](Workflow-site-build) |
| `runs-on`, `python-version`, `working-directory`, `install`, `qt`, `env`, `wiki`, `wiki-env` | No | as site-build | |
| `wiki-wait` | No | `true` | With `wiki: true`, wait for the merged PR's wiki texts to be published |
| `wiki-wait-timeout` | No | `600` | Seconds |

Output: `page-url`.

## Caller permissions

`contents: read`, `pull-requests: read`, `pages: write` and `id-token: write` on the calling job. A
called workflow cannot raise permissions, so the caller must grant all four; for a workflow from another
organization `id-token: write` must be explicit.

## Usage

```yaml
jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/python-module-release.yml@v2
    # ...

  site:
    needs: release
    if: needs.release.outputs.released == 'true'
    permissions:
      contents: read
      pull-requests: read
      pages: write
      id-token: write
    uses: Kings-Platform/KingsActions/.github/workflows/site-publish.yml@v2
    with:
      released: ${{ needs.release.outputs.released }}
      tag: ${{ needs.release.outputs.tag }}
      install: -e ".[docs]"
      command: python -m docs_site
      site-dir: build/docs-site/site
      qt: true
      wiki: true
```

## What the owner enables

Once, in the consumer repository: Settings, Pages, Build and deployment, Source = `GitHub Actions`. The
`github-pages` environment is created by GitHub on the first deployment. Nothing in this workflow enables
either of them.

## Notes

- Why the deploy is here and not in the caller (unlike PyPI): [README](https://github.com/Kings-Platform/KingsActions#why-a-reusable-workflow-can-deploy-to-pages).
- The wiki sync runs in parallel with the release; `wiki-wait` makes the build read the published texts.
  A wiki merge conflict keeps the `pr-<number>` branch and the wait fails after the timeout: fix the
  wiki and re-run the job.
