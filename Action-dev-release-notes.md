# Action: dev-release-notes

`Kings-Platform/KingsActions/actions/dev-release-notes@v2`

Writes the release notes of a [dev build](Dev-releases): the title line, the branch, the commit and the
run link. When CI was skipped on purpose (`ci-skipped: 'true'`), the notes **start with a warning**
that says so and who started the run, so whoever installs the build knows its checks never ran. The
actor is written in backticks: a bare `@name` would notify that account. Pass the output to
[release-publish](Action-git#release-publish).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `title` | Yes | | First line of the notes, e.g. `Dev build, not a release.` |
| `ci-skipped` | No | `false` | `true` when the CI that should have run was skipped on purpose |
| `installer-test-skipped` | No | `false` | `true` when the installer test that should have run was skipped on purpose: a second warning opens the notes |
| `actor` | No | `github.actor` | Who started the run |
| `branch` | No | `github.ref_name` | Branch the build came from |
| `commit` | No | `github.sha` | Commit the build came from |
| `run-url` | No | the run's URL | Link to the run |

## Outputs

| Name | Description |
|---|---|
| `notes` | The release notes (Markdown), a multi-line output |

## Usage

```yaml
- id: notes
  uses: Kings-Platform/KingsActions/actions/dev-release-notes@v2
  with:
    title: Dev build, not a release.
    ci-skipped: ${{ inputs.skip-ci }}
- uses: Kings-Platform/KingsActions/actions/git/release-publish@v2
  with:
    version: 1.2.4-dev.17
    prerelease: 'true'
    notes: ${{ steps.notes.outputs.notes }}
  env:
    GH_TOKEN: ${{ github.token }}
```
