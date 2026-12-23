# Action: zizmor

`Kings-Platform/KingsActions/actions/zizmor@v2`

Installs a pinned [zizmor](https://docs.zizmor.sh) and audits workflows and composite actions for
security issues, offline. Findings go to the job log and to GitHub annotations; the step fails on
findings at or above the minimum severity. Wrapped by [workflow-audit](Workflow-workflow-audit).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Path to audit, relative to the caller's checkout |
| `min-severity` | No | `'high'` | Lowest severity that fails: `informational`, `low`, `medium` or `high` |
| `config` | No | `''` | zizmor config path. Empty = the caller's `zizmor.yml` or `.github/zizmor.yml`, else the bundled default |
| `version` | No | `'1.33.1'` | zizmor version to install |

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- uses: Kings-Platform/KingsActions/actions/zizmor@v2
  with:
    min-severity: low
```

## Notes

- The bundled default policy ([Standards → Pinning policy](Standards#pinning-policy)): `actions/*`
  and `Kings-Platform/*` may use a moving tag, everything else must be pinned by commit SHA; the
  `self-repository` rule is disabled.
- This repo runs it at `min-severity: low` in the [`Verify` job](Maintenance#ci-gates) of `pipeline.yml`.
