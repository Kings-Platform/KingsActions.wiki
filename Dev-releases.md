# Dev releases

A dev release is a build of a branch that is published to be tried, without being a release: no
release type, no PR title rule, no major tag. Source of truth:
[README](https://github.com/Kings-Platform/KingsActions#pre-release-versions).

#### Index

- [The version](#the-version)
- [The next version and `bump`](#the-next-version-and-bump)
- [Where each form is used](#where-each-form-is-used)
- [Flows](#flows)
- [Dev releases never reach PyPI](#dev-releases-never-reach-pypi)
- [hatch-vcs: ignore pre-release tags](#hatch-vcs-ignore-pre-release-tags)

## The version

`X.Y.Z-dev.N`, a SemVer pre-release.

| Part | Meaning |
|---|---|
| `X.Y.Z` | The **next** version, never the current one (see below) |
| `N` | `GITHUB_RUN_NUMBER`: it only grows per workflow, so the highest `N` is the latest build |

Why this format: npm, SPM, Cargo and Go read it as is, and PEP 440 normalizes it to `X.Y.Z.devN`
(what pip and PyPI show). It always sorts after the last release and before the next one:
`1.2.3` < `1.2.4-dev.5` < `1.2.4`. The old `X.Y.Z.N-SNAPSHOT` tag is gone.

[check-version](Action-check-version), [version-bump](Action-version-bump) and the release workflows
only recognize `x.y.z` tags, so a dev tag is never mistaken for a release and never moves the
version of the next real release.

## The next version and `bump`

The base is the latest release (`0.0.0` when there is none) and `bump` decides how far the next
version is from it:

| `bump` | Latest release `1.2.3` gives |
|---|---|
| `patch` (default) | `1.2.4-dev.N` |
| `minor` | `1.3.0-dev.N` |
| `major` | `2.0.0-dev.N` |

Use `bump: major` for a dev release of a branch that will become a major (an epic), so its builds
already sort as `2.0.0-dev.N`. The input exists on [dev-version](Action-dev-version),
[app-dev-release](Workflow-app-dev-release) and
[python-module-dev-release](Workflow-python-module-dev-release).

## Where each form is used

| Form | Example | Used by |
|---|---|---|
| `tag` (SemVer) | `1.2.4-dev.17` | The git tag and the GitHub pre-release; npm, SPM, Cargo, Go |
| `python` (PEP 440) | `1.2.4.dev17` | The package version the Python build must carry |
| `numeric` | `1.2.4.17` | Places that accept numbers only: the Windows file version, the Apple `CFBundleVersion` |

[dev-version](Action-dev-version) builds all three in one step.

## Flows

| Flow | For | Page |
|---|---|---|
| `app-dev-release` (alias `app-snapshot`) | A Windows `.exe` built with Nuitka, published as a pre-release with the zip | [app-dev-release](Workflow-app-dev-release) |
| `python-module-dev-release` | A Python package built from the dev tag, attached to a pre-release | [python-module-dev-release](Workflow-python-module-dev-release) |
| `dev-version` (alias `snapshot-version`) | The version step both flows share | [dev-version](Action-dev-version) |

The word *snapshot* now only means the [UI snapshot tests](UI-snapshot-tests). The old names keep
working as aliases until the next major.

## Skipping CI

A dev release can be made without running the CI first, for a build that has to reach QA before its
tests are ready: `skip-ci: true` on [python-module-dev-release](Workflow-python-module-dev-release)
and on [app-dev-release](Workflow-app-dev-release) (where the CI itself is opt-in with `ci: true`).
The pre-release notes then **start with a warning** that CI was skipped and who started the run, so
whoever installs it knows. Without `skip-ci`, a failed or cancelled CI never builds. Official versions
have no such option.

## Dev releases never reach PyPI

The PyPI index stays with real releases. A consumer installs a dev release from the GitHub
pre-release, either the attached wheel or the tag:

```bash
pip install "<package> @ https://github.com/<owner>/<repo>/releases/download/1.2.4-dev.17/<package>-1.2.4.dev17-py3-none-any.whl"
pip install "<package> @ git+https://github.com/<owner>/<repo>@1.2.4-dev.17"
```

The caller of `python-module-dev-release` does not need a `deploy` job.

## hatch-vcs: ignore pre-release tags

A Python module whose version comes from git tags (hatch-vcs, setuptools-scm) must make the version
**ignore pre-release tags**. Otherwise, after the first dev release the tag `1.2.4-dev.17` is the
nearest tag and every later build of any branch fails with
`choosing custom numbers for the .devX distance is not supported`. The fix is to give `git describe`
the pattern of the release tags and exclude everything with a suffix:

```toml
# pyproject.toml
[tool.hatch.version]
source = "vcs"

[tool.hatch.version.raw-options]
git_describe_command = ["git", "describe", "--dirty", "--tags", "--long", "--match", "[0-9]*.[0-9]*.[0-9]*", "--exclude", "*-*"]
```

- With a tag prefix, put it in `--match` (`"v[0-9]*.[0-9]*.[0-9]*"`) and use `"--exclude", "v*-*"`.
- Tested with hatchling 1.33.0, hatch-vcs 0.5.0 and setuptools-scm 10.3.4 (`scm.git.describe_command`
  is accepted there too, with the same effect).
- Because the dev tag is ignored, the dev-release build itself is pinned with
  `SETUPTOOLS_SCM_PRETEND_VERSION=<X.Y.Z.devN>`, so the wheel still carries exactly the dev version
  and the check that compares the built files with it passes.
- A static `version` in `pyproject.toml` fails that check: the version must come from the tag.
