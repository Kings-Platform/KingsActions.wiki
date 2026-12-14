# Workflow: app-dev-release

`Kings-Platform/KingsActions/.github/workflows/app-dev-release.yml@v2`

Builds the Windows `.exe` and publishes it as a **pre-release** tagged `<tag-prefix>X.Y.Z-dev.<run>`
on the triggering commit, to validate a branch without releasing. The notes say "Validation dev
release, not a release" with branch, commit and run link (written by [dev-release-notes](Action-dev-release-notes)); a notice annotation links the pre-release.
Version format and the `bump` rule: [Dev releases](Dev-releases).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `bump` | No | `patch` | `patch`, `minor` or `major`: how the next version is derived from the base. A dev release of a branch that will become a major (an epic) uses `major` |
| `tag-prefix` | No | `''` | Prefix of the tag and release name (e.g. `v`) |
| `build-args` | No | `''` | Argument passed to the repo build script (e.g. a `pyproject.toml` extras group) |
| `plugins` | No | `''` | Space-separated Nuitka plugins (e.g. `pyqt6`) |
| `console-mode` | No | `disable` | `--windows-console-mode`: `disable`, `attach`, `force` or `hide` |
| `include-data-dir` | No | `''` | Space-separated `<source>=<target>` dirs; `{entry}` = entry module name |
| `include-package-data` | No | `''` | Space-separated packages whose data files to embed (e.g. `tzdata`) |
| `extra-args` | No | `''` | Extra Nuitka arguments, POSIX shell-quoted on every OS (quote values with spaces, forward slashes in paths) |
| `clear-cache` | No | `false` (boolean) | Clears the Nuitka cache before building |
| `installer` | No | `false` (boolean) | `true` ships an installer instead of the bare `.exe`: see [Installer and signed manifest](Action-release-manifest#installer-in-the-app-workflows). Needs `app-id` and the secret `release-signing-key` |
| `app-id` | No | `''` | Stable GUID of the app for the installer (same in every release). Required when `installer` is `true` |
| `installer-test-update` | No | `true` (boolean) | Tests an update over the latest published release that ships an installer; skipped with a notice when there is none |
| `installer-test-seconds` | No | `15` | Seconds the installed app must stay alive with its window |
| `installer-test-window-title` | No | `''` | Regular expression the main window title must match |
| `installer-test-allow-dialog` | No | `''` | Regular expression of dialog titles expected at startup |
| `installer-test-error-title` | No | `''` | Regular expression of titles and dialog texts that mean an error (empty = built-in list) |
| `installer-test-user-data-dir` | No | `''` | The app's user data folder outside the install folder, `%VAR%` allowed (empty = `%APPDATA%\<app-name>`) |
| `installer-test-app-log` | No | `''` | Path of a log file the app writes, copied into the test report |
| `skip-installer-test` | No | `false` (boolean) | With `installer`: skips the installer test and publishes anyway. The notes then open with a warning that the installer was not tested and who started the run. `skip-ci` does not skip it |
| `ci` | No | `false` (boolean) | Runs [pyqt-app-ci](Workflow-pyqt-app-ci) before the build. Off by default, so callers that do not opt in behave as before. See [CI before the build](#ci-before-the-build) |
| `skip-ci` | No | `false` (boolean) | With `ci`: skips it and builds anyway. The notes then open with a warning that CI was skipped and who started the run |
| `runs-on` | When `ci` is `true` | `''` | CI: runner label, pinned by the caller (e.g. `windows-2025`) |
| `package` | When `ci` is `true` | `''` | CI: importable name of the app package (e.g. `my_app`) |
| `timeout` | No | `15` | CI: job timeout in minutes |
| `python-version` | No | `''` | CI: Python version. Empty = the one in `.python-version`, else 3.13 |
| `install` | No | `.` | CI: `pip install -e` target; use `.[test]` when the project has a test extra |
| `import-exclude` | No | `''` | CI: module globs the import check skips, one per line |
| `smoke-tests` | No | `tests/smoke` | CI: smoke test folder, run on the real Qt platform |
| `smoke-timeout` | No | `300` | CI: seconds before the smoke tests are killed and fail |
| `tests` | No | `tests` | CI: unit test folder (the smoke folder is left out) |
| `ruff` | No | `true` | CI: run `ruff check` on the package |
| `ruff-version` | No | `0.17.7` | CI: pinned ruff version |

## Secrets

Optional `actions-bot-private-key`: the pre-release is created as the bot (see [Kings Actions Bot](Kings-Actions-Bot)).

Optional `release-signing-key`: Ed25519 private key that signs `latest.json`. Required when `installer` is `true` (the first job fails early otherwise).

## Jobs

| Job | Runner | Permissions | Steps |
|---|---|---|---|
| `dev-version` | ubuntu | `contents: read` | installer inputs check (only with `installer`), [app-ci-inputs](Action-app-ci-inputs) (only matters with `ci`), [dev-version](Action-dev-version) (`source: auto`, `bump`) |
| `ci` (with `ci` and no `skip-ci`) | the `runs-on` input | `contents: read` | [pyqt-app-ci](Workflow-pyqt-app-ci) |
| `app-build` | windows | `contents: read`, `actions: write` | [app-build](Action-app-build) (`mode: standalone` with `installer`), [inno-setup](Action-inno-setup) (with `installer`), upload artifact `exe` |
| `installer-test` (with `installer`, unless `skip-installer-test`) | windows | `contents: read` | download artifact `exe`, [installer-previous](Action-installer-previous) (pre-releases included), [installer-test](Action-installer-test) |
| `release-publish` | ubuntu | `contents: write` | (with `installer`: rename the installer), [to-zip](Action-to-zip), [release-manifest](Action-release-manifest) (with `installer`, channel `dev`), [dev-release-notes](Action-dev-release-notes), [release-publish](Action-git#release-publish) (`prerelease: 'true'`, `target: github.sha`), [actions-notice](Action-git#actions-notice) |

With `installer: true` the pre-release also carries a `dev` channel `latest.json`. It is an asset of the pre-release only: GitHub's `latest` release ignores pre-releases, so the stable manifest URL is unaffected.

## CI before the build

With `ci: true` the graph is `dev-version` → `ci` → `app-build` → `installer-test` → `release-publish`. A failed or
cancelled CI never builds. `skip-ci: true` skips the CI job and builds anyway; the pre-release notes
then start with a warning that CI was skipped and who started the run (`github.actor`). `skip-ci` does
nothing while `ci` is off: there was no CI to skip, so there is no warning either.

`app-build`, `installer-test` and `release-publish` have an `if` with `!cancelled()` and the results of their
ancestors: without a status function, GitHub skips a job whose ancestor was skipped.

## Caller permissions

`contents: write`, `actions: write`.

## Usage

```yaml
on:
  workflow_dispatch:
    inputs:
      skip-ci:
        description: Build the dev release without running the CI first
        type: boolean
        default: false

permissions:
  contents: write
  actions: write

jobs:
  dev-release:
    uses: Kings-Platform/KingsActions/.github/workflows/app-dev-release.yml@v2
    with:
      plugins: pyqt6
      # bump: major     # an epic that will become a major: 2.0.0-dev.N
      ci: true
      skip-ci: ${{ inputs.skip-ci }}
      runs-on: windows-2025
      package: my_app
      install: .[test]
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Notes

- No branch check: any branch can publish a dev release.
- The base version comes from the static `pyproject.toml` version when there is one, else from the
  release tags (`source: auto`).
- The tag is never read as a release by [check-version](Action-check-version).
- Partly on the [Delivery graph](Delivery-graph) standard: `ci` is a box, but the build and the release are still separate jobs.
- [app-snapshot](Workflow-app-snapshot) is the old name of this workflow.
