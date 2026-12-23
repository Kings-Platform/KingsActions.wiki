# Action: gitflow-sync-merge

`Kings-Platform/KingsActions/actions/gitflow-sync-merge@v2`

Merges, with a merge commit and no human, the PR that carries a source branch back into a target branch (default `main` into `develop`),
opened by [gitflow-sync-open](Action-gitflow-sync-open). The safety rule: it merges only when the PR carries nothing that is not already on the source, so a PR where someone resolved a conflict stays for a person.

All must hold:

- the PR is open and not a draft;
- its base is `target`;
- the author is in `allowed-authors` (compared ignoring case);
- the head repository is the base repository (no fork);
- it has at least one commit;
- every commit of the PR is already on the source: `compare source...<head sha>` has `ahead_by` 0. The head SHA is used, not the branch name, because the branch can move.

Every refusal is a notice with the reason (all reasons found are listed) and the step exits 0. A field that cannot be read (a missing author, a deleted fork, an unreadable compare) is an **error** and nothing is merged: the action fails closed.

The merge is `gh pr merge <n> --merge --admin --match-head-commit <sha>`. `--admin` is what makes `gh` apply the GitHub App's ruleset bypass (without it the merge is refused as "base branch policy prohibits"); the head pin refuses a push that landed meanwhile.

Meant to be the **last job of the PR pipeline**, after the job that is the required check (`needs: [result]`): the run itself proves the checks are green, so the action reads none. The App must be a bypass actor of the target branch ruleset and needs `Pull requests` and `Contents` write; the job token only `pull-requests: read`. The action names no organization or bot.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `pr-number` | Yes | | Number of the PR |
| `allowed-authors` | Yes | | Comma-separated logins whose PRs may be merged |
| `github-token` | Yes | | GitHub App token that reads the PR and merges it |
| `source` | No | `main` | Branch whose commits the PR carries back |
| `target` | No | `develop` | Branch the PR must target |
| `repository` | No | current repo | Repository of the PR |

## Usage

```yaml
  sync-merge:
    needs: [result]
    if: ${{ success() && github.event_name == 'pull_request' && github.base_ref == 'develop' }}
    runs-on: ubuntu-latest
    permissions:
      pull-requests: read
    steps:
      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.BOT_CLIENT_ID }}
          private-key: ${{ secrets.BOT_PRIVATE_KEY }}
          permission-pull-requests: write
          permission-contents: write

      - uses: Kings-Platform/KingsActions/actions/gitflow-sync-merge@v2
        with:
          pr-number: ${{ github.event.pull_request.number }}
          allowed-authors: my-bot[bot]
          github-token: ${{ steps.app.outputs.token }}
```
