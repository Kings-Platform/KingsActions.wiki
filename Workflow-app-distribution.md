# Workflow: app-distribution

`Kings-Platform/KingsActions/.github/workflows/app-distribution.yml@v2`

Checks the branch and the version, builds the Windows `.exe` with Nuitka, zips it and publishes the
release `<tag-prefix><version>` with the zip as an asset. Nothing runs past the check when the
`pyproject.toml` version did not change.

The entry module (the `pyproject.toml` project name) must expose `__app_name__`, `__version__`,
`__icon_win__`, `__company__`, `__description__` and `__copyright__`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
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
| `test-tag-pattern` | No | `{major}.{minor}-Test` | Test tag deleted after publishing; empty = none |

## Secrets

Optional `actions-bot-private-key`: the release is published as the bot (see [Kings Actions Bot](Kings-Actions-Bot)).

Optional `release-signing-key`: Ed25519 private key that signs `latest.json`. Required when `installer` is `true` (the first job fails early otherwise).

## Jobs

| Job | Runner | Permissions | Steps |
|---|---|---|---|
| `validation` | ubuntu | `contents: read` | installer inputs check (only with `installer`), [branch-check](Action-git#branch-check) (`main`), [check-version](Action-check-version) |
| `app-distribution` (if changed) | windows | `contents: read`, `actions: write` | [app-build](Action-app-build) (`mode: standalone` with `installer`), [inno-setup](Action-inno-setup) (with `installer`), upload artifact `exe` (the installer with `installer`) |
| `release-publish` (if changed) | ubuntu | `contents: write`, `pull-requests: read` | (with `installer`: rename the installer to `<app-name> <version>.exe`), [to-zip](Action-to-zip), [release-manifest](Action-release-manifest) (with `installer`, channel `stable`), [release-publish](Action-git#release-publish) (`target: github.sha`), [tag-delete](Action-git#tag-delete) |

## Caller permissions

`contents: write`, `pull-requests: read`, `actions: write`.

## Usage

```yaml
on:
  push:
    branches: [main]
    paths: ['pyproject.toml']

permissions:
  contents: write
  pull-requests: read
  actions: write

jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/app-distribution.yml@v2
    with:
      tag-prefix: v
      plugins: pyqt6
      include-data-dir: '{entry}/assets={entry}/assets'
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Notes

- With `installer: true` the release holds `<app-name>.<version>.zip` (the installer zipped) and `latest.json`; `releases/latest/download/latest.json` is the stable manifest URL. See [release-manifest](Action-release-manifest).

- Runs only from `main`: `branch-check` is called with its default.
- The version comes from `pyproject.toml` here (unlike the [PR-title flow](Versioning), which uses tags). Not yet on the [Delivery graph](Delivery-graph) standard.
