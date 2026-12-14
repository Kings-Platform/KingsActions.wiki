# Workflow: app-snapshot

`Kings-Platform/KingsActions/.github/workflows/app-snapshot.yml@v2`

**Old name of [app-dev-release](Workflow-app-dev-release)**: same inputs and secret, it only calls
it (including `installer`, `app-id`, `ci`, `skip-ci`, `skip-installer-test`, the `installer-test-*` inputs, the CI inputs and the secret `release-signing-key`). Kept until the next major; new callers use `app-dev-release`.

Its pre-release tag is no longer `x.y.z.<run>-SNAPSHOT`: it is `X.Y.Z-dev.<run>`, like the new
name (see [Dev releases](Dev-releases)). The word *snapshot* now only means the
[UI snapshot tests](UI-snapshot-tests).

## Caller permissions

`contents: write`, `actions: write`.

## Usage

```yaml
jobs:
  snapshot:
    uses: Kings-Platform/KingsActions/.github/workflows/app-snapshot.yml@v2
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```
