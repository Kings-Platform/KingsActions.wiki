# Action: graphify-update

`Kings-Platform/KingsActions/actions/graphify-update@v2`

Updates the project's knowledge graph with graphify (`graphifyy==0.9.105`), forcing the rebuild
when the update is refused. Python must be set up beforehand.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | No | `'.'` | Path to update the graph for |

## Outputs

| Name | Description |
|---|---|
| `changed` | `'true'` when graphify changed any file |
| `count` | Number of changed files |
| `forced` | `'true'` when the force fallback was needed |

## Usage

```yaml
- uses: actions/setup-python@v7
  with:
    python-version: '3.13'
- id: graphify
  uses: Kings-Platform/KingsActions/actions/graphify-update@v2
```

Runs with `GRAPHIFY_NO_BACKUP=1`. Meant for a code-standardization job of the caller's organization.
