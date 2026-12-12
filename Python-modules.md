# Python modules

Three reusable workflows cover a Python package released to GitHub (and PyPI) by tag. Nothing in them
is specific to one project; Qt is optional (`qt: true`). Source of truth:
[README](https://github.com/Kings-Platform/KingsActions#python-modules).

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

PyPI trusted publishing does not work from a reusable workflow, so the publish step lives in the
**caller's** `deploy` job: it downloads the `python-dist` artifact and runs
`pypa/gh-action-pypi-publish` (pinned by SHA, with `skip-existing: true` so a re-run does not fail).
The trusted publisher on PyPI is registered with the **caller's** owner, repository, workflow file
and `environment` name. The full job and the field table are in the
[README](https://github.com/Kings-Platform/KingsActions#release).
