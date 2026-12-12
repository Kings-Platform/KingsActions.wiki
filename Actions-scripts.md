# Actions: script checks

The actions behind [scripts-ci](Workflow-scripts-ci), each usable on its own. Inputs are listed in
each `action.yml`; the common ones are in the
[README table](https://github.com/Kings-Platform/KingsActions#script-repositories).

#### Index

- [shell-lint](#shell-lint)
- [text-guard](#text-guard)
- [shell-unit-test](#shell-unit-test)
- [node-unit-test](#node-unit-test)

## shell-lint

`Kings-Platform/KingsActions/actions/shell-lint@v2`

Lints the shell scripts of a repo (found by `.sh`/`.bash` extension or a `sh`/`bash`/`dash`/`ksh`
shebang): `bash -n` (on macOS also `/bin/bash` 3.2), shellcheck (installed when missing), forbidden
regexes (comments ignored), a required shebang, and merge conflict markers in every tracked text
file. Presets: `bash32-portable` forbids `declare -A`, `mapfile`, `readarray`, `${x,,}`, `${x^^}`,
`local -n` and `&>>`; `forbid-echo-e` forbids `echo -e`.

## text-guard

`Kings-Platform/KingsActions/actions/text-guard@v2`

Fails when a private name appears in a tracked text file, case-insensitive. The names come from a
secret, are masked and never printed: the log shows only file and line. Empty `private-names` skips.

## shell-unit-test

`Kings-Platform/KingsActions/actions/shell-unit-test@v2`

Installs bats-core, bats-support, bats-assert and bats-file at pinned tags (`BATS_LIB_PATH`
exported) and runs a folder of `.bats` tests. Writes a TAP file and a pass/fail summary with the
failing tests. Outputs `passed`, `failed` and `tap-file`.

> [!NOTE]
> `bats-run` is the old name: identical inputs and outputs, same script, **removed at the next
> major**. New callers use `shell-unit-test`.

## node-unit-test

`Kings-Platform/KingsActions/actions/node-unit-test@v2`

Sets up Node, runs `npm ci` where a lockfile exists, `node --check` on given folders and
`node --test` on a tests folder. Each part is skipped when its input is empty.

> [!NOTE]
> `node-test` is the old name, same inputs, **removed at the next major**.
