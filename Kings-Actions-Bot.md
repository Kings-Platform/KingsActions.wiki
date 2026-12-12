# Writing as the Kings Actions Bot

Every workflow here that writes to the repo (pushes a commit, creates a tag or a release, opens a PR)
does it with a token minted from the **Kings Actions Bot** GitHub App by
[git/bot-token](Action-git#bot-token). Source of truth:
[README](https://github.com/Kings-Platform/KingsActions#writing-as-the-kings-actions-bot).

## Why not `GITHUB_TOKEN`

- Branches such as `main`, `develop` and `epic/**` are protected by rulesets that require status
  checks, and only the bot App may bypass them. A push with the default token is rejected.
- A push or a PR made with `GITHUB_TOKEN` never starts other workflows, so the required checks of a
  bot commit would stay pending forever. An App token starts them.

## What the caller sets up

| Piece | Where | Notes |
|---|---|---|
| `KINGS_ACTIONS_BOT_CLIENT_ID` | Organization **variable** | Variables resolve from the caller, nothing to pass |
| `actions-bot-private-key` | Optional **secret** of the reusable workflow | A reusable workflow does not see the caller's secrets, so the caller passes it |

```yaml
jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/plugin-release.yml@v2
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

The secret is optional on `app-distribution`, `app-snapshot`, `code-standardize`,
`plugin-release`, `pr-release`, `publish-release` and `python-module-release`.

## Fallback

Without the key, [git/bot-token](Action-git#bot-token) returns `github.token`: existing callers keep
working, but they hit the rulesets and their commits do not start checks. Consequences without the
key: `pr-release` needs the repo setting **Allow GitHub Actions to create and approve pull requests**,
and a commit by `code-standardize` never triggers workflows.

## Scope of the token

The token is minted only in the jobs that write, with the narrowest permissions they need
(`contents`, and `pull-requests` when a PR is opened), and is revoked when the job ends.
