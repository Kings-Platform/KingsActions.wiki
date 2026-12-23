# Action: actionlint

`Kings-Platform/KingsActions/actions/actionlint@v2`

Downloads [actionlint](https://github.com/rhysd/actionlint) at a pinned version and lints the
workflows of the repository. Expects a checkout. The installer is fetched by the commit of its
`v1.7.12` tag, not by the tag: a tag can be moved, a SHA cannot.

This is what the [`Verify` job](Maintenance#ci-gates) of this repo runs. It exists as an action so that
the install and run script lives next to `action.yml` (see [Standards](Standards#workflow-conventions))
instead of inline in the YAML.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `version` | No | `1.7.12` | actionlint version to install |

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- uses: Kings-Platform/KingsActions/actions/actionlint@v2
```

Pair it with [workflow-audit](Workflow-workflow-audit) (zizmor) for the security side.
