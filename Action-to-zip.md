# Action: to-zip

`Kings-Platform/KingsActions/actions/to-zip@v2`

Compresses a file or a folder into a `.zip` next to it, keeping the name. A folder keeps its own name as the top-level entry inside the zip (`MyApp/MyApp.exe`, ...). Used before attaching an executable
to a release: browsers block downloading a low-reputation `.exe`, but not the same file in a `.zip`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | Yes | | Path of the file or folder to compress |

## Outputs

| Name | Description |
|---|---|
| `zip-path` | Path of the generated `.zip` |

## Usage

```yaml
- id: zip
  uses: Kings-Platform/KingsActions/actions/to-zip@v2
  with:
    path: dist/MyApp.exe
```

A folder (e.g. the `dist-path` of a `standalone` [nuitka](Action-nuitka) build):

```yaml
- uses: Kings-Platform/KingsActions/actions/to-zip@v2
  with:
    path: dist/MyApp
```
