# Action: openapi-compatibility

`Kings-Platform/KingsActions/actions/openapi-compatibility@v2`

Fails when an OpenAPI description has breaking changes against its latest release tag, with a pinned,
checksum-verified [oasdiff](https://github.com/oasdiff/oasdiff). Both versions are bundled first with a
pinned [Redocly CLI](https://redocly.com/docs/cli/), so a `$ref` to another file works. To lint the
description, see [openapi-lint](Action-openapi-lint).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `spec` | No | `openapi.yaml` | Path of the OpenAPI file, relative to the caller's checkout |
| `base` | No | `''` | Git ref to compare against. Empty = the latest `X.Y.Z` tag (pre-release and suffixed tags are ignored) |
| `allow-breaking` | No | `'false'` | `'true'` reports the breaking changes without failing |
| `version` | No | `'1.46.0'` | oasdiff version |
| `redocly-version` | No | `'2.97.0'` | `@redocly/cli` version that bundles the specs |

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0               # the comparison needs the release tag
    persist-credentials: false
- uses: Kings-Platform/KingsActions/actions/openapi-compatibility@v2
  with:
    spec: openapi.yaml
```

## Notes

- Skips with a notice when there is no release tag yet, or when the spec did not exist at it.
- The findings are annotations, and the job summary has the full report.
