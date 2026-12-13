# Workflow: app-dev-release

`Kings-Platform/KingsActions/.github/workflows/app-dev-release.yml@v2`

Builds the Windows `.exe` and publishes it as a **pre-release** tagged `<tag-prefix>X.Y.Z-dev.<run>`
on the triggering commit, to validate a branch without releasing. The notes say "Validation dev
release, not a release" with branch, commit and run link; a notice annotation links the pre-release.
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

## Secrets

Optional `actions-bot-private-key`: the pre-release is created as the bot (see [Kings Actions Bot](Kings-Actions-Bot)).

Optional `release-signing-key`: Ed25519 private key that signs `latest.json`. Required when `installer` is `true` (the first job fails early otherwise).

## Jobs

| Job | Runner | Permissions | Steps |
|---|---|---|---|
| `dev-version` | ubuntu | `contents: read` | installer inputs check (only with `installer`), [dev-version](Action-dev-version) (`source: auto`, `bump`) |
| `app-build` | windows | `contents: read`, `actions: write` | [app-build](Action-app-build) (`mode: standalone` with `installer`), [inno-setup](Action-inno-setup) (with `installer`), upload artifact `exe` |
| `release-publish` | ubuntu | `contents: write` | (with `installer`: rename the installer), [to-zip](Action-to-zip), [release-manifest](Action-release-manifest) (with `installer`, channel `dev`), [release-publish](Action-git#release-publish) (`prerelease: 'true'`, `target: github.sha`), [actions-notice](Action-git#actions-notice) |

With `installer: true` the pre-release also carries a `dev` channel `latest.json`. It is an asset of the pre-release only: GitHub's `latest` release ignores pre-releases, so the stable manifest URL is unaffected.

## Caller permissions

`contents: write`, `actions: write`.

## Usage

```yaml
on:
  workflow_dispatch:

permissions:
  contents: write
  actions: write

jobs:
  dev-release:
    uses: Kings-Platform/KingsActions/.github/workflows/app-dev-release.yml@v2
    with:
      plugins: pyqt6
      # bump: major     # an epic that will become a major: 2.0.0-dev.N
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Notes

- No branch check: any branch can publish a dev release.
- The base version comes from the static `pyproject.toml` version when there is one, else from the
  release tags (`source: auto`).
- The tag is never read as a release by [check-version](Action-check-version).
- Not on the [Delivery graph](Delivery-graph) standard: it is the app flow.
- [app-snapshot](Workflow-app-snapshot) is the old name of this workflow.
