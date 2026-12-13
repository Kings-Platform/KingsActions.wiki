# Action: app-ci-inputs

`Kings-Platform/KingsActions/actions/app-ci-inputs@v2`

Fails early, before any build, when the app's CI is switched on but is missing what
[pyqt-app-ci](Workflow-pyqt-app-ci) requires: the runner label and the package name. Does nothing
while the CI is off. Used by [app-dev-release](Workflow-app-dev-release) and
[app-distribution](Workflow-app-distribution), whose `runs-on` and `package` inputs are optional
because a caller that does not opt in to the CI needs neither.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `ci` | Yes | | `true` when the CI will run |
| `runs-on` | No | `''` | Runner label of the CI |
| `package` | No | `''` | Importable name of the app package |

The error names what is missing: `ci needs the runs-on input and the package input`.

## Usage

```yaml
- uses: Kings-Platform/KingsActions/actions/app-ci-inputs@v2
  with:
    ci: ${{ inputs.ci }}
    runs-on: ${{ inputs.runs-on }}
    package: ${{ inputs.package }}
```
