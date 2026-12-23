# Action: release-manifest

`Kings-Platform/KingsActions/actions/release-manifest@v2`

Writes `latest.json` next to a release asset: the manifest an app downloads to learn the newest
version, where to get it and how to check it. Signed with Ed25519.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `asset-path` | Yes | | The release asset (the zip): hashed for `sha256` and `size`. `latest.json` is written in the same folder |
| `version` | Yes | | Release version |
| `asset-url` | Yes | | Public download URL of the asset. `{file}` stands for the asset name as GitHub serves it (spaces become dots) |
| `channel` | No | `stable` | Update channel (`stable`, `dev`, ...) |
| `notes` | No | `''` | Notes shown by the app |
| `signing-key` | Yes | | Ed25519 private key: a PEM, or the base64 of the raw 32-byte seed. Pass it from a secret; it is never printed |

## Outputs

| Name | Description |
|---|---|
| `manifest-path` | Path of `latest.json` |

## The manifest

```json
{
  "version": "1.2.3",
  "channel": "stable",
  "url": "https://github.com/<owner>/<repo>/releases/download/v1.2.3/My.App.1.2.3.zip",
  "sha256": "<hex>",
  "size": 12345678,
  "published_at": "2026-01-02T03:04:05Z",
  "notes": "",
  "signature": "<base64>"
}
```

## Signature rule

`signature` is the base64 of the Ed25519 signature over the UTF-8 bytes of the canonical JSON of
**all the other fields**: the object without `signature`, keys sorted, no spaces
(`separators=(",", ":")`), non-ASCII characters written as is (`ensure_ascii=False`).

```python
fields = {k: v for k, v in manifest.items() if k != "signature"}
message = json.dumps(fields, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode("utf-8")
public_key.verify(base64.b64decode(manifest["signature"]), message)  # cryptography Ed25519PublicKey
```

The app embeds the public key; after verifying it compares the downloaded file with `sha256` and
`size`. The script has a `verify` helper (used by the tests) that does the same check.

## Why openssl

Ed25519 is not in the Python stdlib. `openssl pkeyutl -sign -rawin` (OpenSSL 3+) is on every
GitHub-hosted runner, so the step needs no `pip install`: no network and no extra dependency in the
step that holds the key. The key is written to a `0600` temp file, removed right after, and never
goes through the command line. A missing or invalid key fails with `::error title=release-manifest::`.

Generate a key pair: `openssl genpkey -algorithm ed25519 -out key.pem`, public key
`openssl pkey -in key.pem -pubout`.

## Installer in the app workflows

[app-distribution](Workflow-app-distribution), [app-dev-release](Workflow-app-dev-release) (and the
alias [app-snapshot](Workflow-app-snapshot)) take `installer: true` (default `false`, behaviour
unchanged). Then:

1. [app-build](Action-app-build) runs with `mode: standalone` and [inno-setup](Action-inno-setup)
   packages the folder (publisher = `__company__`, `app-id` = the workflow input);
2. [installer-test](Action-installer-test) tests that installer for real; a failure stops here and nothing is
   published;
3. the installer is renamed `<app-name> <version>.exe` and zipped with [to-zip](Action-to-zip);
4. this action writes `latest.json` (`stable` in `app-distribution`, `dev` in `app-dev-release`);
5. [release-publish](Action-git#release-publish) uploads the zip and `latest.json` together.

`app-id` and the secret `release-signing-key` are required with `installer`; the first job fails
before any build otherwise. The dev manifest is an asset of the pre-release only, so
`releases/latest/download/latest.json` keeps serving the stable one.

```yaml
jobs:
  release:
    uses: Kings-Platform/KingsActions/.github/workflows/app-distribution.yml@v2
    with:
      installer: true
      app-id: A1B2C3D4-0000-4000-8000-000000000000
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
      release-signing-key: ${{ secrets.RELEASE_SIGNING_KEY }}
```

The early check is the small action `installer-inputs`: it reads `app-id` and the signing key from
the environment and fails with `::error title=installer::` naming what is missing, without printing
the key.
