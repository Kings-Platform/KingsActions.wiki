# Python modules

Two reusable workflows cover a Python package released to GitHub (and PyPI) by tag. Nothing in them
is specific to one project; Qt is optional (`qt: true`). Source of truth:
[README](https://github.com/Kings-Platform/KingsActions#python-modules).

| Workflow | Role |
|---|---|
| [python-module-ci](Workflow-python-module-ci) | Matrix of Python versions and runners: `python-check`, optional ruff, `python-unit-test`, optional package-build smoke test |
| [python-module-release](Workflow-python-module-release) | `ci` → `release`: tag, GitHub Release, package built from that tag, files attached and uploaded as the `python-dist` artifact |

Both follow the [Delivery graph](Delivery-graph), and `release` writes as the
[Kings Actions Bot](Kings-Actions-Bot).

## Version from git (hatch-vcs)

The version comes from the tag, so the build needs the full history: the checkout has
`fetch-depth: 0` and [python-package-build](Actions-python#python-package-build) fails early on a
shallow checkout when the backend reads the version from git (hatch-vcs, setuptools-scm). The
release builds the package **from the new tag** and fails when the built files do not carry the
release version.

**First release.** A repo with no tag yet has no version to read. A check build (the `ci` smoke
test) now finishes with a warning and the `0.1.dev` fallback instead of failing; the release build
tags first, so it never lands there. No manual `0.0.0` tag is needed.

## PyPI: the caller owns `deploy`

PyPI trusted publishing does not work from a reusable workflow, so the publish step lives in the
**caller's** `deploy` job: it downloads the `python-dist` artifact and runs
`pypa/gh-action-pypi-publish` (pinned by SHA, with `skip-existing: true` so a re-run does not fail).
The trusted publisher on PyPI is registered with the **caller's** owner, repository, workflow file
and `environment` name. The full job and the field table are in the
[README](https://github.com/Kings-Platform/KingsActions#release).
