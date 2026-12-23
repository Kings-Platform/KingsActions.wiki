# Workflow: installer-check

`Kings-Platform/KingsActions/.github/workflows/installer-check.yml@v2`

Builds the installer exactly as [app-distribution](Workflow-app-distribution) does (standalone Nuitka,
[inno-setup](Action-inno-setup)) and runs [installer-test](Action-installer-test) on it, with nothing
published and no secret. For a pull request pipeline, next to the tests. It restores the Nuitka cache
that the release builds saved on the base branch.

## Inputs

`app-id` (required), `version` (default `0.0.0`, what the test installer carries), `timeout` (minutes,
default 60), `installer-artifact` (default `''`, see [below](#keeping-the-tested-installer)), the build inputs of the release workflows (`build-args`, `plugins`, `console-mode`,
`include-data-dir`, `include-package-data`, `extra-args`) and the `installer-test-*` inputs of
[app-distribution](Workflow-app-distribution). Copy the build inputs from the release caller.

## Outputs

| Name | Description |
|---|---|
| `installer-name` | File name of the tested setup `.exe` |
| `installer-sha256` | Its sha256, in lowercase hex |

## Caller permissions

`contents: read`.

## Usage

A Nuitka build is slow, so run it on the release pull request only, and let `Result` count it as
skipped elsewhere:

```yaml
jobs:
  verify:
    # ...
  tests:
    needs: verify
    # ...
  installer:
    needs: verify
    if: ${{ startsWith(github.head_ref, 'release/') && github.base_ref == 'main' }}
    permissions:
      contents: read
    uses: Kings-Platform/KingsActions/.github/workflows/installer-check.yml@v2
    with:
      app-id: A1B2C3D4-0000-4000-8000-000000000000
      plugins: pyqt6
  result:
    needs: [verify, tests, installer]
    if: ${{ always() }}
    runs-on: ubuntu-latest
    steps:
      - uses: Kings-Platform/KingsActions/actions/jobs-result@v2
        with:
          needs: ${{ toJSON(needs) }}
          allow-skipped: installer
```

`allow-skipped: installer` is safe because `verify`, the only ancestor of `installer`, is also a `needs`
of `Result`: if it fails, `Result` goes red through it. A job that needs `installer` would be skipped with it by
the implicit `success()`; one that should run anyway needs `!cancelled()` in its `if`. A failed or cancelled `installer` still fails
`Result`.

## Keeping the tested installer

To hand the tested installer to a later job (a regression that installs and drives the app, for instance), set
`installer-artifact` to the artifact name. The `.exe` is uploaded after the test passed, and the workflow
outputs `installer-name` and `installer-sha256` (lowercase hex) so the next job can check it downloaded the
file that was tested. Empty (the default) keeps nothing and the outputs stay filled anyway.

```yaml
  installer:
    uses: Kings-Platform/KingsActions/.github/workflows/installer-check.yml@v2
    with:
      app-id: A1B2C3D4-0000-4000-8000-000000000000
      installer-artifact: installer
  regression:
    needs: installer
    runs-on: windows-latest
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: installer
      - run: python check.py "${{ needs.installer.outputs.installer-name }}" "${{ needs.installer.outputs.installer-sha256 }}"
```
