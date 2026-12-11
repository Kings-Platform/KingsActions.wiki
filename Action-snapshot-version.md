# Action: snapshot-version

`Kings-Platform/KingsActions/actions/snapshot-version@v2`

Builds a snapshot tag from the `pyproject.toml` version and the run number, e.g.
`5.2.0.17-SNAPSHOT`. With four numbers and the suffix, [check-version](Action-check-version) (which
only recognizes `x.y.z`) never mistakes it for a release.

## Inputs

None.

## Outputs

| Name | Description |
|---|---|
| `version` | Version from `pyproject.toml` (`x.y.z`) |
| `tag` | Snapshot tag (`x.y.z.<run_number>-SNAPSHOT`) |

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- id: snapshot
  uses: Kings-Platform/KingsActions/actions/snapshot-version@v2
```
