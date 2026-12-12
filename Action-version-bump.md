# Action: version-bump

`Kings-Platform/KingsActions/actions/version-bump@v2`

Computes the next version from the latest published release (drafts and pre-releases excluded)
plus the bump type. Tags are the source of truth: no file is read or written, so re-running gives
the same result. No release yet = base `0.0.0`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `bump` | Yes | | `major`, `minor` or `patch` |
| `tag-prefix` | No | `''` | Prefix of the release tags (e.g. `v`) |
| `tag-suffix` | No | `''` | Suffix of the release tags (e.g. `-ab` gives `1.2.0-ab`). Only tags with this suffix count, so each suffix is its own version sequence (see [Versioning](Versioning#suffix-tags)) |
| `sha` | No | `''` | Commit being released; when it already has a version tag, that version is reused. Empty = always compute a new one |

## Outputs

| Name | Description |
|---|---|
| `version` | Next version (`x.y.z`) |
| `reused` | `'true'` when the commit already had a version tag and no new version was computed |

## Permissions

`contents: read`, `GH_TOKEN` in the step's environment, and a checkout with the `origin` remote
when `sha` is set.

## Usage

```yaml
- uses: actions/checkout@v7
- id: version
  uses: Kings-Platform/KingsActions/actions/version-bump@v2
  with:
    bump: minor
    tag-prefix: v
    sha: ${{ github.sha }}
  env:
    GH_TOKEN: ${{ github.token }}
```

This is what this repo's own release uses (see [Maintenance](Maintenance)). Tag order: number first,
then the suffix (`1.2.0-wd`).
