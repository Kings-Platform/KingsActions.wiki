# Python modules

Three reusable workflows cover a Python package released to GitHub (and PyPI) by tag. Nothing in them
is specific to one project; Qt is optional (`qt: true`).

| Workflow | Role |
|---|---|
| [python-module-ci](Workflow-python-module-ci) | Matrix of Python versions and runners: `python-check`, optional ruff, `python-unit-test`, optional package-build smoke test |
| [python-module-release](Workflow-python-module-release) | `ci` → `release`: tag, GitHub Release, package built from that tag, files attached and uploaded as the `python-dist` artifact |
| [python-module-dev-release](Workflow-python-module-dev-release) | `ci` → `dev-release` on a manual run: tag `X.Y.Z-dev.N`, GitHub pre-release, package built from that tag. Never published to PyPI |

A PyQt desktop app (not a library) uses [pyqt-app-ci](Workflow-pyqt-app-ci) instead of `python-module-ci`.

The release workflows follow the [Delivery graph](Delivery-graph), and `release` writes as the
[Kings Actions Bot](Kings-Actions-Bot).

## Dev dependency guard

[dev-dependency-check](Workflow-dev-dependency-check) keeps a pre-release pin (`==1.2.0-dev.3`,
`>=2.0.0.dev1`) in `pyproject.toml` out of the branches that ship. Call it on every PR: it fails only
when the PR base is `main` or `release/*` (`base-refs`), so a feature branch can still depend on a
[dev build](Dev-releases). `patterns` replaces the default `-dev` / `.devN` regexes, `extra-patterns`
adds to them. The action behind it is [dev-dependency-check](Action-dev-dependency-check).

## Version from git (hatch-vcs)

The version comes from the tag, so the build needs the full history: the checkout has
`fetch-depth: 0` and [python-package-build](Actions-python#python-package-build) fails early on a
shallow checkout when the backend reads the version from git (hatch-vcs, setuptools-scm). The
release builds the package **from the new tag** and fails when the built files do not carry the
release version.

**First release.** A repo with no tag yet has no version to read. A check build (the `ci` smoke
test) finishes with a warning and the `0.1.dev` fallback instead of failing; the release build
tags first, so it never lands there. No manual `0.0.0` tag is needed.

## Dev builds

`python-module-dev-release` publishes a build of any branch as `X.Y.Z-dev.N` (PEP 440 `X.Y.Z.devN`)
on a GitHub pre-release. A hatch-vcs module must make its version ignore pre-release tags, or every
build after the first dev release fails: the `pyproject.toml` setting, the `bump` input and the
install commands are in [Dev releases](Dev-releases). Dev releases are not published to PyPI.

## PyPI: the caller owns `deploy`

PyPI trusted publishing does not work from a reusable workflow
([PyPI troubleshooting](https://docs.pypi.org/trusted-publishers/troubleshooting/): "Reusable workflows cannot
currently be used as the workflow in a Trusted Publisher";
[pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish#trusted-publishing): "Trusted
publishing cannot be used from within a reusable workflow at this time"), so the publish step lives in the
**caller's** `deploy` job: it downloads the `python-dist` artifact and runs
`pypa/gh-action-pypi-publish` (pinned by SHA, with `skip-existing: true` so a re-run does not fail).

```yaml
# <consumer>/.github/workflows/release.yml
on:
  push:
    branches: [main]

permissions: {}

jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/python-module-release.yml@v2
    permissions:
      contents: write
      pull-requests: read
    # with:
    #   tag-prefix: v          # default: tags without prefix (1.0.0)
    #   working-directory: .
    #   release-type: minor    # manual run only
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}

  deploy:
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: ubuntu-latest
    environment:                 # TestPyPI: another environment and repository-url below
      name: pypi
      url: https://pypi.org/project/<package>/${{ needs.release.outputs.version }}
    concurrency:
      group: pypi-deploy
      cancel-in-progress: false
      queue: max                 # consecutive merges publish in order
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: python-dist
          path: dist
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086  # v1.14.3
        with:
          skip-existing: true     # a re-run must not fail on a version already on PyPI
          # repository-url: https://test.pypi.org/legacy/
```

Pin the pypa action by its commit SHA like any third-party action and keep it up to date.

PyPI trusted publisher (project settings, Publishing, GitHub), the values are the **caller's**:

| Field | Value |
|---|---|
| Owner | the owner of the consumer repository |
| Repository name | the consumer repository |
| Workflow name | the caller file that contains the `deploy` job, e.g. `release.yml` |
| Environment name | `pypi` (the `environment:` of the job; create it in the repo settings, optionally with required reviewers) |

For a new project, create it as a *pending publisher* on PyPI, so the first release creates the project. Name and
protect the environment as in [Environments](Delivery-graph#environments).
