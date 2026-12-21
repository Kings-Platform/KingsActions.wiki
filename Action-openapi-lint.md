# Action: openapi-lint

`Kings-Platform/KingsActions/actions/openapi-lint@v2`

Lints an OpenAPI description with a pinned [Redocly CLI](https://redocly.com/docs/cli/), with GitHub
annotations. The rules are the caller's `redocly.yaml`; without one, Redocly's recommended ruleset applies.
Runs through `npx`, so the caller needs Node on the runner (every GitHub-hosted runner has it) and no
`package.json`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `spec` | No | `openapi.yaml` | Path of the OpenAPI file, relative to the caller's checkout |
| `version` | No | `'2.97.0'` | `@redocly/cli` version to run |

A missing `spec` fails the step with an error, without running the lint.

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- uses: Kings-Platform/KingsActions/actions/openapi-lint@v2
  with:
    spec: openapi.yaml
```
