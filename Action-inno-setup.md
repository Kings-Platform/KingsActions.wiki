# Action: inno-setup

`Kings-Platform/KingsActions/actions/inno-setup@v2`

Packages a Nuitka standalone folder (see [nuitka](Action-nuitka), `mode: standalone`) into a per-user
Windows installer with Inno Setup 6. Needs a Windows runner; installs Inno Setup (Chocolatey) when
`ISCC.exe` is missing.

The installer needs no admin rights: it installs under `%LOCALAPPDATA%\Programs\<app-name>`, creates a
Start menu shortcut (and an optional desktop one) and registers an uninstaller in Apps & features.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `dist-path` | Yes | | Folder to package (the `dist-path` output of [nuitka](Action-nuitka)) |
| `app-name` | Yes | | Application name: installer title, install folder and shortcut name. Must not contain `\ / : * ? " < > \|` |
| `version` | Yes | | Application version |
| `publisher` | Yes | | Publisher shown in Apps & features |
| `app-id` | Yes | | Stable GUID (`A1B2C3D4-0000-4000-8000-000000000000`). Keep it identical in every release: it is what makes a new installer upgrade the installed app in place |
| `exe-name` | No | `<app-name>.exe` | Main executable inside the folder |
| `icon` | No | `''` | `.ico` of the installer |
| `output-dir` | No | `'dist/installer'` | Folder where the installer is written |
| `desktop-icon` | No | `'true'` | `true` offers a desktop shortcut (a task the user can untick); `false` creates only the Start menu one |
| `inno-version` | No | `''` | Inno Setup version to install when missing (e.g. `6.4.3`). Empty = latest |

## Outputs

| Name | Description |
|---|---|
| `installer-path` | Path of the installer, `<output-dir>/<app-name>-<version>-setup.exe` |

## Upgrades and the mutex

- Same `app-id` on every release: Inno Setup finds the previous install and updates it in place.
- `CloseApplications=yes` and `AppMutex=<app-name>Mutex`: **the app must create a named mutex called
  `<app-name>Mutex` at startup**. The installer uses it to detect the running app and close it before
  replacing files; without it the update can fail on locked files.
- `[Run]` relaunches the app after a **silent** install (`/SILENT`, `/VERYSILENT`), which is how an
  in-app updater restarts it. An interactive install shows the usual "Launch" checkbox on the last page.
- Compression: `lzma2`, solid.

## Usage

```yaml
- id: nuitka
  uses: Kings-Platform/KingsActions/actions/nuitka@v2
  with:
    mode: standalone
- id: installer
  uses: Kings-Platform/KingsActions/actions/inno-setup@v2
  with:
    dist-path: ${{ steps.nuitka.outputs.dist-path }}
    app-name: My App
    version: 1.2.3
    publisher: Acme
    app-id: A1B2C3D4-0000-4000-8000-000000000000
    icon: assets/icon.ico
    desktop-icon: 'false'
```
