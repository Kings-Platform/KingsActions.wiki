# Workflow: python-module-release

`Kings-Platform/KingsActions/.github/workflows/python-module-release.yml@v2`

Delivery graph `ci` → `release` ([Delivery graph](Delivery-graph)); the caller adds `deploy`.

- `ci`: [python-module-ci](Workflow-python-module-ci), with the same inputs.
- `release`: reads the type first ([pr-title-check](Action-pr-title-check), `required: 'false'`; a
  manual run takes `release-type`). With `none` or no type it ends green with `released: 'false'`.
  Otherwise it computes the version ([version-bump](Action-version-bump)), tags the commit
  (`tag-prefix` empty gives `1.0.0`) and creates the GitHub Release with the PR body as notes, builds
  the package **from that tag**, fails when the built files do not carry the release version,
  attaches them to the release and uploads them as the artifact `python-dist`. A re-run reuses the
  tag and the release.

It does **not** publish to PyPI: see [Python modules](Python-modules).

## Inputs

All the [python-module-ci](Workflow-python-module-ci) inputs, plus:

| Name | Default | Description |
|---|---|---|
| `tag-prefix` | `''` | Prefix of the release tag (`v` gives `v1.0.0`) |
| `python-version` | `3.13` | Python of the build |
| `working-directory` | `.` | Folder of the Python project |
| `release-type` | `''` | `major`, `minor` or `patch` for a manual run; empty = read the head commit |

Optional secret `actions-bot-private-key` ([Kings Actions Bot](Kings-Actions-Bot)).

## Outputs

| Name | Description |
|---|---|
| `released` | `'true'` when a release was made (or reused) and the package was built |
| `version` | Released version (`x.y.z`) |
| `tag` | Release tag |

## Caller permissions

`permissions: {}` at the top of the caller and, on the `release` job, `contents: write` and
`pull-requests: read`. The `deploy` job the caller adds needs `id-token: write` for PyPI. The
complete caller (release plus `deploy` with the `pypi` environment, `concurrency` and the pinned
publish action) is in the [README](https://github.com/Kings-Platform/KingsActions#release).
