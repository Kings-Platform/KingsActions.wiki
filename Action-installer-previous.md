# Action: installer-previous

`Kings-Platform/KingsActions/actions/installer-previous@v2`

Finds the latest published release that ships an installer (a `.zip` asset next to `latest.json`),
checks the zip against the sha256 in its manifest and unpacks the installer `.exe`, for the update step
of [installer-test](Action-installer-test). With no such release it succeeds with `found: false` and a
notice. Needs `gh` (on GitHub-hosted runners) and `contents: read`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `github-token` | No | `github.token` | Token that reads the releases |
| `repository` | No | the current repository | Repository whose releases are searched |
| `prereleases` | No | `false` | `true` also considers pre-releases (dev versions) |
| `exclude-tag` | No | `''` | Tag never chosen |
| `output-dir` | No | `previous-installer` | Where the installer is saved |

## Outputs

| Name | Description |
|---|---|
| `found` | `true` when an installer was downloaded |
| `setup-path` | Path of the installer, empty when none |
| `version` | Version from the release manifest, empty when none |
