# Action: to-zip

`Kings-Platform/KingsActions/actions/to-zip@v2`

Compresses a file into a `.zip` next to it, keeping the name. Used before attaching an executable
to a release: browsers block downloading a low-reputation `.exe`, but not the same file in a `.zip`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `path` | Yes | | Path of the file to compress |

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
