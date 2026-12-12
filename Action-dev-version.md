# Action: dev-version

`Kings-Platform/KingsActions/actions/dev-version@v2`

Builds the version of a [dev release](Dev-releases): `X.Y.Z-dev.N`, where `X.Y.Z` is the base bumped
by `bump` and `N` is the run number. Also gives the PEP 440 and the all-numeric forms. It
reads tags or `pyproject.toml` and writes nothing. With no release at all the base is `0.0.0`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `source` | No | `auto` | Where the base comes from: `pyproject` (the static `project.version`), `tags` (the highest `x.y.z` tag; pre-release and suffixed tags are ignored) or `auto` (pyproject when it has a static version, the tags otherwise) |
| `bump` | No | `patch` | `patch`, `minor` or `major`: how the next version is derived from the base (`1.2.3` gives `1.2.4`, `1.3.0`, `2.0.0`) |
| `tag-prefix` | No | `''` | Prefix of the release tags read by `source: tags` (e.g. `v`). Needs the tags fetched (`fetch-depth: 0`); with none locally it asks the remote |

## Outputs

| Name | Example | Description |
|---|---|---|
| `version` | `1.2.3` | The base: the latest release |
| `next` | `1.2.4` | The base bumped |
| `tag` | `1.2.4-dev.17` | SemVer pre-release, without prefix |
| `python` | `1.2.4.dev17` | The same pre-release in PEP 440 |
| `numeric` | `1.2.4.17` | All-numeric form |

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- id: dev
  uses: Kings-Platform/KingsActions/actions/dev-version@v2
  with:
    bump: minor
```

## Notes

- `snapshot-version` is the old name: [identical inputs and outputs, same script](Action-snapshot-version),
  removed at the next major.
- Overview of the format and the `bump` rule: [Dev releases](Dev-releases).
