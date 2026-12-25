# Action: site-build

`Kings-Platform/KingsActions/actions/site-build@v2`

Builds a static site in a job that already has the project checked out. Behind
[site-build](Workflow-site-build) and [site-publish](Action-site-publish).

Steps, in order: Python, Qt libraries (`qt`), [wiki-wait](Action-wiki-wait) (`wiki-wait`),
[wiki-checkout](Action-wiki-checkout) (`wiki`), install and build command, a check that `site-dir` has
files and no HTML page is empty, the normal artifact (`upload`) and the Pages artifact (`pages-artifact`).

When `pip install` finds the package but not the version (`Could not find a version that satisfies the
requirement ... (from versions: ...)`: one published minutes ago can be missing from the index PyPI still
serves), it tries again after 30, 60, 90 and 120 s. These waits add up to less than the 600 s PyPI's CDN may
keep the old index. Any other pip failure fails at once, `from versions: none` included (a typo, an
unreachable index or a brand-new package).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `command` | Yes | | Shell command, run from `working-directory`; its exit code is the verdict |
| `site-dir` | Yes | | Output folder, relative to `working-directory` |
| `python-version` | No | `3.13` | |
| `working-directory` | No | `.` | |
| `install` | No | `.` | `pip install` arguments (split like a shell). Empty = skip |
| `qt` | No | `false` | |
| `env` | No | | Extra environment, one `KEY=value` per line |
| `wiki` | No | `false` | Clone the wiki |
| `wiki-env` | No | `DOCS_WIKI` | |
| `wiki-wait` | No | `false` | |
| `wiki-wait-timeout` | No | `600` | |
| `sha` | No | `${{ github.sha }}` | Commit used to find the merged PR for `wiki-wait` |
| `upload` | No | `true` | |
| `artifact-name` | No | `site` | |
| `retention-days` | No | `3` | |
| `pages-artifact` | No | `false` | |
| `token` | No | `${{ github.token }}` | Reads the wiki and the pull requests |

Outputs: `path` (absolute path of the site), `size` (bytes) and `pages-artifact-name` (empty when `pages-artifact` is off).
