# Workflow: self-update

`Kings-Platform/KingsActions/.github/workflows/self-update.yml@v2`

Last job of a PR pipeline: merges a PR of the Kings Agent that only touches `.github/` and asks for no
release, once the required check passed in the same run. Any other PR is left alone, silently. The other
Actions runs of the commit and the other jobs of its run must pass too, required or not: a red one, or one still
unfinished after 5 minutes, leaves the PR open with a warning. The merge
is made by the [Kings Actions Bot](Kings-Actions-Bot), through the
[ci-self-update](Action-ci-self-update) action, which has the full rules.

[plugin-pipeline](Workflow-plugin-pipeline) and [scripts-pipeline](Workflow-scripts-pipeline) already end
with this job: pass them the secret `actions-bot-private-key` to turn it on. A pipeline of the
repository's own calls this workflow. With another bot or other authors, use the
[action](Action-ci-self-update).

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `workflows-only` | No | `false` (boolean) | Accepts only `.github/workflows/`, for a repository that keeps code elsewhere in `.github/` |

## Secrets

Optional `actions-bot-private-key`: the bot that merges. Without it, or without the organization variable
`KINGS_ACTIONS_BOT_CLIENT_ID`, nothing is merged.

## Caller permissions

None (`permissions: {}`): everything is done with the bot token.

## Usage

```yaml
# last job of the PR pipeline
  self-update:
    name: Self-update
    needs: [result]   # the job that is the required check
    if: ${{ !cancelled() && needs.result.result == 'success' && github.event_name == 'pull_request' }}
    permissions: {}
    uses: Kings-Platform/KingsActions/.github/workflows/self-update.yml@v2
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Notes

- Never a required check: the pipeline's `Result` stays the only one.
- The bot must be a bypass actor of the branch ruleset (`pull_request` mode).
