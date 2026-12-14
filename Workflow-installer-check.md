# Workflow: installer-check

`Kings-Platform/KingsActions/.github/workflows/installer-check.yml@v2`

Builds the installer exactly as [app-distribution](Workflow-app-distribution) does (standalone Nuitka,
[inno-setup](Action-inno-setup)) and runs [installer-test](Action-installer-test) on it, with nothing
published and no secret. For a pull request pipeline, next to the tests. It restores the Nuitka cache
that the release builds saved on the base branch.

## Inputs

`app-id` (required), `version` (default `0.0.0`, what the test installer carries), `timeout` (minutes,
default 60), the build inputs of the release workflows (`build-args`, `plugins`, `console-mode`,
`include-data-dir`, `include-package-data`, `extra-args`) and the `installer-test-*` inputs of
[app-distribution](Workflow-app-distribution). Copy the build inputs from the release caller.

## Caller permissions

`contents: read`.

## Usage

A Nuitka build is slow, so run it on the release pull request only, and let `Result` count it as
skipped elsewhere:

```yaml
jobs:
  verify: ...
  tests:
    needs: verify
    ...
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
of `Result`: if it fails, `Result` goes red through it. A failed or cancelled `installer` still fails
`Result`.
