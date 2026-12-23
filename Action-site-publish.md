# Action: site-publish

`Kings-Platform/KingsActions/actions/site-publish@v2`

The steps of a static site release in the caller's own job: builds the site from the release tag and deploys
it to GitHub Pages. It never enables Pages. The job keeps its own name, environment and URL, so the run graph
shows `deploy / site` as one card.

Steps, in order: checkout of the tag, [pages-check](Action-pages-check), [site-build](Action-site-build) (after
[wiki-wait](Action-wiki-wait) with `wiki`), `actions/deploy-pages`, and a notice with the published URL.

#### Index

- [Inputs](#inputs)
- [Permissions](#permissions)
- [Usage](#usage)
- [What the owner enables](#what-the-owner-enables)
- [One job or three](#one-job-or-three)
- [Why the deploy can be shared](#why-the-deploy-can-be-shared)

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `tag` | One of the two | `''` | Release tag to build, from `refs/tags/<tag>` and never from `main`. Wins over `ref` |
| `ref` | One of the two | `''` | Branch, tag or SHA to publish without a release, for a manual run that fixes a text |
| `command`, `site-dir` | Yes | | As in [site-build](Action-site-build) |
| `python-version`, `working-directory`, `install`, `qt`, `env`, `wiki`, `wiki-env` | No | as site-build | |
| `wiki-wait` | No | `'true'` | With `wiki: true`, wait for the merged PR's wiki texts to be published |
| `wiki-wait-timeout` | No | `'600'` | Seconds before that wait fails |

Output: `page-url`.

## Permissions

`contents: read`, `pull-requests: read`, `pages: write` and `id-token: write`, plus the `github-pages`
environment, on the calling job.

## Usage

With a package to publish too, the graph shows two parallel cards, `deploy / package` and `deploy / site`, each
with its published URL (`environment.url`):

```yaml
# <consumer>/.github/workflows/release.yml (the release job stays as it is)
jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/python-module-release.yml@v2
    # ...

  package:
    name: deploy / package
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: ubuntu-latest
    environment:
      name: pypi
      url: https://pypi.org/project/<package>/${{ needs.release.outputs.version }}/
    permissions:
      id-token: write
    steps:
      # download the distribution and publish it with pypa/gh-action-pypi-publish
      # ...

  site:
    name: deploy / site
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: ubuntu-latest        # or windows-2025
    environment:
      name: github-pages
      url: ${{ steps.site.outputs.page-url }}
    concurrency:
      group: pages-deploy
      cancel-in-progress: false
    permissions:
      contents: read
      pull-requests: read
      pages: write
      id-token: write
    steps:
      - id: site
        uses: Kings-Platform/KingsActions/actions/site-publish@v2
        with:
          tag: ${{ needs.release.outputs.tag }}
          install: -e ".[docs]"
          command: python -m docs_site
          site-dir: build/docs-site/site
          qt: true
          wiki: true
```

The `release` job is any job with the outputs `released` and `tag`: the Python module and app flows have them.

A caller that accepts the nested job name can call the workflow [site-publish](Workflow-site-publish) instead.

## What the owner enables

Nothing here enables Pages, creates an environment or touches a ruleset: the workflow only
reads the setting and fails when it is wrong. The owner of the **consumer** repository does, once:

| Where | What |
|---|---|
| Settings → Pages → Build and deployment → Source | `GitHub Actions` |
| Environment `github-pages` | Created by GitHub on the first deployment; optionally add a protection rule before it (the default allows the default branch only, which is where the publish runs) |

Without the first, the check step fails before any build with a message that names the settings page.

## One job or three

Trade-off of one job: the build runs with the Pages permissions (`pages: write`, `id-token: write`)
instead of read-only ones, and a deploy that fails re-runs the build with it, because a job re-runs
whole. The three-job layout (check, build, deploy) kept the build read-only and re-ran only the deploy,
but its graph shows the nested names (`site / check`, ...) because only a job in the caller can have an
exact name.

## Why the deploy can be shared

PyPI trusted publishing cannot run in a reusable workflow, because PyPI matches the workflow file. The
`deploy-pages` documentation describes no such match for Pages, only the branch or ref claim, so the deploy
can be shared. The reusable-workflow route ([site-publish](Workflow-site-publish)) rests on these points:

- `actions/deploy-pages` needs `pages: write` and `id-token: write` on the job and, by default, the
  `github-pages` environment ([deploy-pages README](https://github.com/actions/deploy-pages#security-considerations)).
  The OIDC token it sends carries the claim of the branch or ref running the workflow, which for a
  called workflow is the caller's ([OIDC with reusable workflows](https://docs.github.com/actions/how-tos/secure-your-work/security-harden-deployments/oidc-with-reusable-workflows):
  "The `workflow`, `ref`, and other attributes describe the caller workflow, while `job_workflow_ref`
  refers to the called workflow").
- For a reusable workflow outside the caller's organization, `id-token: write` must be set explicitly at
  the calling job ([OIDC reference](https://docs.github.com/actions/reference/security/oidc#reusable-workflows)),
  and a called workflow's permissions can only equal or narrow the caller's. That is why the example grants
  both Pages permissions on the calling job.
- A job of a reusable workflow may set `environment`; the environment belongs to the caller's repository
  ([reuse workflows](https://docs.github.com/actions/how-tos/reuse-automations/reuse-workflows)).

GitHub documents each part, but no page states the combination (a Pages deploy from a composite action
of another organization). A composite action runs in the caller's job, so the job's permissions,
environment and OIDC claims are the caller's own; only a real deployment proves it.
