# Action: jobs-result

`Kings-Platform/KingsActions/actions/jobs-result@v2`

Final gate of a job graph. Green only when every needed job succeeded: `failure`, `cancelled` and
`skipped` all fail it, so one `if: always()` job can be the only required check without a skipped job
slipping through as a pass. Writes a job summary table.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `needs` | Yes | | `toJSON(needs)` of the calling job |
| `allow-skipped` | No | `''` | Job ids that may be skipped, comma or newline separated |

## Usage

```yaml
result:
  needs: [verify, tests]
  if: ${{ always() }}
  runs-on: ubuntu-latest
  steps:
    - uses: Kings-Platform/KingsActions/actions/jobs-result@v2
      with:
        needs: ${{ toJSON(needs) }}
        allow-skipped: deploy
```

An empty `needs` is an error: a gate that checks nothing would pass by accident.
