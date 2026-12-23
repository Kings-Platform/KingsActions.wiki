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
| `mutex-wait-seconds` | No | `'15'` | Seconds a silent install waits for the running app to release its mutex before going on |
| `relaunch-args` | No | `'--relaunched'` | Arguments the silent install passes when it relaunches the app. Empty = none |
| `inno-version` | No | `''` | Inno Setup version to install when missing (e.g. `6.4.3`). Empty = latest |

## Outputs

| Name | Description |
|---|---|
| `installer-path` | Path of the installer, `<output-dir>/<app-name>-<version>-setup.exe` |
| `installer-name` | File name of the installer |
| `installer-sha256` | sha256 of the installer, in lowercase hex |

## Upgrades and the mutex

- Same `app-id` on every release: Inno Setup finds the previous install and updates it in place.
- `CloseApplications=yes` and `AppMutex=<app-name>Mutex` cover **interactive** installs: Setup detects
  the running app and asks the user to close it.
- A **silent** install (`/VERYSILENT /SUPPRESSMSGBOXES`) launched by the running app does not wait on
  `AppMutex`: it aborts ("Defaulting to Cancel for suppressed message box", `EAbort`). The generated
  script therefore has a `[Code]` `InitializeSetup` that polls `CheckForMutexes('<app-name>Mutex')` for
  up to `mutex-wait-seconds` before continuing.
- `[Run]` relaunches the app after a **silent** install with `Parameters: "<relaunch-args>"`, which is
  how an in-app updater restarts it. An interactive install shows the usual "Launch" checkbox on the
  last page.
- Compression: `lzma2`, solid.

## What the app must do

1. **Create the mutex at startup:** `CreateMutexW(None, False, "<app-name>Mutex")`, held for the life
   of the process. Without it Setup cannot tell the app is running.
2. **Launch the installer** with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS /LOG=<file>`
   through `CreateProcess` (not ShellExecute), with `DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP`. Try
   `CREATE_BREAKAWAY_FROM_JOB` first and repeat without it on `OSError`: some job objects deny it.
3. **Remove `Zone.Identifier`** before launching (`os.remove(path + ":Zone.Identifier")`, ignoring
   `FileNotFoundError`), then quit right away. Setup waits for the mutex to go away, installs and
   relaunches the app with `relaunch-args`.

```python
flags = DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP
cmd = [setup, "/VERYSILENT", "/SUPPRESSMSGBOXES", "/NORESTART", "/CLOSEAPPLICATIONS", f"/LOG={log}"]
try:
    subprocess.Popen(cmd, creationflags=flags | CREATE_BREAKAWAY_FROM_JOB, close_fds=True)
except OSError:
    subprocess.Popen(cmd, creationflags=flags, close_fds=True)
QApplication.quit()
```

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
