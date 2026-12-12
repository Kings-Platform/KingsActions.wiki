# Action: snapshot-version

`Kings-Platform/KingsActions/actions/snapshot-version@v2`

**Old name of [dev-version](Action-dev-version)**: identical inputs and outputs, runs the same
script. Kept until the next major; new callers use `dev-version`.

It no longer builds the `x.y.z.<run>-SNAPSHOT` tag: that format was replaced by the SemVer
pre-release `X.Y.Z-dev.N` (see [Dev releases](Dev-releases)). The word *snapshot* now only means the
[UI snapshot tests](UI-snapshot-tests).

## Usage

```yaml
- id: dev
  uses: Kings-Platform/KingsActions/actions/snapshot-version@v2
```
