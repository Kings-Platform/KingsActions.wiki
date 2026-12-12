# Action: releases-file

`Kings-Platform/KingsActions/actions/releases-file@v2`

Keeps a `RELEASES.md` table with the current release of each component of a multi-component repo
(one row per component). Creates the file when missing. Writes the file only: commit it together
with the run's other bot changes. Used by [plugin-release](Workflow-plugin-release); see
[Versioning](Versioning#releasesmd).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `name` | Yes | | Component name (the row key) |
| `version` | Yes | | Released tag as shown in the table (e.g. `1.2.0-ab`) |
| `url` | No | release page | Link of the release |
| `date` | No | today (UTC) | Release date, `YYYY-MM-DD` |
| `path` | No | `RELEASES.md` | File to update |

## Usage

```yaml
- uses: Kings-Platform/KingsActions/actions/releases-file@v2
  with:
    name: kings-core
    version: 1.2.0-core
```
