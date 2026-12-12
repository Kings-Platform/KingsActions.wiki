# Action: assets-check

`Kings-Platform/KingsActions/actions/assets-check@v2`

Checks the tracked files of the asset folders of a repository (icons, fonts, images). Read-only: it
runs from any job after a checkout and uses the runner's `python3` (standard library only, nothing
to set up). Every problem is an `::error` annotation with file and line, and the step fails when
there is at least one.

| Check | Rule |
|---|---|
| SVG | Well-formed XML with an `<svg>` root; no `<script>`, no event handler attribute (`onclick`...), no entity declaration, no `xml-stylesheet`, no external reference (an `href`, a CSS `url(...)` or `@import` that is not a fragment or an embedded raster image) |
| File name | Fully matches `name-pattern` (lowercase kebab-case by default). Dot-files and `LICENSE*`, `OFL*` and `README*` files, such as a font's `OFL.txt`, are always allowed |
| Size | Not above `max-size-mb` |
| Conflict markers | No `<<<<<<<` / `>>>>>>>` (and `=======` between them) in any tracked text file of the folders |

Only tracked files are checked (`git ls-files`).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `root` | No | `.` | Folder of the checkout that holds the asset folders (e.g. `resources`). Files directly in it are not checked |
| `folders` | No | `auto` | Top-level folders of `root` to check, one per line. `auto` or empty = every top-level folder with tracked files except dot-folders, `docs` and `tests`. A listed folder with no tracked file is an error |
| `name-pattern` | No | `^[a-z0-9]+(-[a-z0-9]+)*\.[a-z0-9]+$` | Regex a file name (without its folder) must fully match |
| `max-size-mb` | No | `5` | Largest file size allowed, in MB |
| `conflict-markers` | No | `'true'` | `'false'` turns the conflict marker check off |

## Usage

```yaml
- uses: actions/checkout@v7
  with:
    persist-credentials: false
- uses: Kings-Platform/KingsActions/actions/assets-check@v2
  with:
    root: resources
```

## Notes

- With no asset folder found it only warns.
- SVGs are checked because an SVG can carry script or pull remote content when opened in a browser.
