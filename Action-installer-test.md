# Action: installer-test

`Kings-Platform/KingsActions/actions/installer-test@v2`

Tests the **real** Windows installer built by [inno-setup](Action-inno-setup) before anything is
published. A green Nuitka build says nothing about whether the app starts: package data missing from
the `.exe`, a DLL that was not bundled or a wrong version in the installer all pass the build. Needs a Windows runner with an
interactive desktop (GitHub-hosted ones have it). [app-distribution](Workflow-app-distribution) and
[app-dev-release](Workflow-app-dev-release) run it between the build and the release;
[installer-check](Workflow-installer-check) runs it on a pull request.

## Steps

The first step that fails ends the run, the rest are marked skipped, the job names the step in an
`::error` and a table with each step's time goes to the job summary.

| Step | What it checks |
|---|---|
| `install` | Silent per-user install. The folder `%LOCALAPPDATA%\Programs\<app-name>`, the executable, the uninstall entry in HKCU with `DisplayVersion` equal to `version`, the Start menu shortcut, and nothing in HKLM or Program Files |
| `start` | The installed app stays alive `alive-seconds`, with a top-level window with a title, no error window, no hung window and no `Application Error` event for its executable; a screenshot is saved |
| `update` | Only with `previous-setup`. Installs the previous version, starts it, runs the new installer detached with `update-args` while it runs, closes the app as an updater does, and waits for the new `DisplayVersion` **and** the app running again; the relaunched app passes the same window checks |
| `uninstall` | Silent uninstall. Folder and uninstall entry gone, shortcut gone, and the user data outside the install folder untouched (a marker file and everything that was there) |

Timeouts: `step-timeout` for an install or uninstall, `update-timeout` for the update, `alive-seconds`
for the start. Processes are stopped and the app uninstalled at the end, whatever happened.

## Telling an error dialog from the app

A frozen executable that cannot find its files usually shows a message box and waits, so "alive" proves
nothing. Every visible window of the app is classified; a `WerFault.exe` window is always an error.

| Window | Verdict |
|---|---|
| Title matches `window-title` | Main window |
| Title matches `allow-dialog` | Expected, ignored |
| Native dialog (class `#32770`) | Error, with its text |
| Title or dialog text matches the error list (`error`, `fatal`, `exception`, `traceback`, `failed`, `cannot`, `unable`, `crash`, `stopped working`, `not responding`, `missing`, `not found`, `could not`; `error-title` replaces the list) | Error |
| Dialog-like window (owned, modal frame or no minimise and maximise box), such as a `QMessageBox` titled with the app name | Error: an unexpected dialog |
| Any other window with a title | Main window |

The test needs at least one main window and no error window. An app with a first-run dialog or an unusual
title sets `allow-dialog` or `window-title`.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `setup-path` | Yes | | The installer `.exe`; a glob that matches one file is accepted |
| `app-name` | Yes | | Name given to inno-setup |
| `version` | Yes | | Version the installer carries |
| `app-id` | Yes | | GUID given to inno-setup |
| `exe-name` | No | `<app-name>.exe` | Main executable |
| `previous-setup` | No | `''` | Installer of the previous version; empty skips the update step |
| `alive-seconds` | No | `15` | Seconds the app must stay alive with its window |
| `window-title`, `allow-dialog`, `error-title` | No | `''` | Regular expressions, see above |
| `user-data-dir` | No | `%APPDATA%\<app-name>` | User data folder, `%VAR%` allowed |
| `app-log` | No | `''` | A log the app writes, copied into the report |
| `update-args` | No | `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS` | The updater's silent flags |
| `update-exit-delay` | No | `2` | Seconds before the running app is closed |
| `update-timeout` | No | `120` | Seconds the update may take |
| `step-timeout` | No | `180` | Seconds an install or uninstall may take |
| `report-dir` | No | `installer-test-report` | Where logs and screenshots are written |
| `artifact-name` | No | `installer-test-report` | Name of the uploaded report artifact |

The report artifact is always uploaded: the Inno `/LOG` of each install, `events.xml`, the windows
seen, the app's stdout and stderr, screenshots and `installer-test.json`.

## Usage

```yaml
- uses: Kings-Platform/KingsActions/actions/installer-test@v2
  with:
    setup-path: ${{ steps.installer.outputs.installer-path }}
    app-name: My App
    version: 1.2.3
    app-id: A1B2C3D4-0000-4000-8000-000000000000
    previous-setup: ${{ steps.previous.outputs.setup-path }}
```

## In the app workflows

With `installer: true`, both release workflows test the very file they publish:

```text
validation  -> app-distribution (ci, build, installer, test) -> release-publish   (app-distribution)
dev-version -> ci -> build -> installer-test -> release-publish                   (app-dev-release)
```

[app-distribution](Workflow-app-distribution) runs the action as a step of its single Windows job, before the
file is uploaded; an official release has no way to skip it. [app-dev-release](Workflow-app-dev-release) runs it
as a job on the `exe` artifact, and `skip-installer-test` publishes without it, with a warning in the notes.
`skip-ci` does not skip this test: the two are independent.

The defaults need nothing from the app. The `installer-test-*` inputs tune it:

```yaml
# <consumer>/.github/workflows/release.yml: the defaults need nothing more
jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/app-distribution.yml@v2
    with:
      installer: true
      app-id: A1B2C3D4-0000-4000-8000-000000000000
      # Only when the defaults do not fit the app:
      installer-test-window-title: '^My App'
      installer-test-seconds: 20
      installer-test-app-log: '%APPDATA%\My App\app.log'
```

**The previous version.** [installer-previous](Action-installer-previous) finds it. `app-distribution` looks at
official releases only; `app-dev-release` also at pre-releases, since a tester updates from whatever was
published last. With none, the update test is skipped with a notice; `installer-test-update: false` turns it
off. The previous version must differ from the new one, or the update cannot be proven.

**What publishes.** `release-publish` of `app-dev-release` runs when the build passed and there is no
installer, the test was skipped on purpose or it passed. A failed, cancelled or skipped-by-accident test never
publishes: the jobs after a skipped `ci` test their ancestors with `!cancelled()`, because GitHub's implicit
`success()` would skip them.
