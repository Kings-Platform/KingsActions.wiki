# Action: gitleaks

`Kings-Platform/KingsActions/actions/gitleaks@v2`

Scans for committed secrets with a pinned [gitleaks](https://github.com/gitleaks/gitleaks) (Linux
x64 and arm64), whose SHA-256 is checked before it is extracted. Each finding is a GitHub error
annotation (file, line, commit, rule), always redacted; the step fails on any finding, and also when
the scan could not run or is incomplete.

| Event | What is scanned |
|---|---|
| `pull_request` | Every commit of the PR, and none of the base. The action fetches the history itself, so a depth-1 checkout is enough |
| Any other | The history present in the checkout |

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `github-token` | No | `${{ github.token }}` | Token that fetches the history of the pull request (`contents: read`) |

The gitleaks version is not an input: it is pinned in the action together with its hashes.

## Usage

```yaml
permissions:
  contents: read

steps:
  - uses: actions/checkout@v7
    with:
      persist-credentials: false
  - uses: Kings-Platform/KingsActions/actions/gitleaks@v2
```

## Notes

- A secret added and removed inside the same PR still fails: it was already public. Revoke it and
  issue a new one.
- Fake value: add `gitleaks:allow` in a comment on its line. When an earlier commit of the PR
  already has the line, add the fingerprint shown in the annotation to `.gitleaksignore`.
- The repo's own `.gitleaks.toml` and `.gitleaksignore` apply. A custom `.gitleaks.toml` needs
  `[extend] useDefault = true`, or the default rules are dropped.
- Not scanned: paths gitleaks skips by default (images, for example) and UTF-16 text, files that start with a NUL byte.
- `pull_request_target` is not treated as a pull request: the history of the checkout is scanned.
- Files marked `-diff` or `binary`, or holding a NUL, are scanned too (`git log --text`).
- Lines typed while resolving a merge conflict are scanned too (`git log --remerge-diff`).
