# `gh` troubleshooting

Most `gh` failures in an agent session come from a non-TTY prompt, a missing required flag, wrong repository targeting, or an auth/scope problem. Diagnose before retrying.

## Contents

- [Non-interactive failures](#non-interactive-failures)
- [PR creation failures](#pr-creation-failures)
- [Auth and permission errors](#auth-and-permission-errors)
- [Wrong repository or host](#wrong-repository-or-host)
- [Checks and merge failures](#checks-and-merge-failures)
- [Rate limits](#rate-limits)
- [Preview or version errors](#preview-or-version-errors)
- [Exit codes](#exit-codes)

## Non-interactive failures

Symptoms:

- `must provide --title and --body when not running interactively`
- A command hangs or exits immediately asking for input
- `could not prompt: ...`

Fix:

- Pass `--title` and `--body`/`--body-file`.
- Pass `--base` and `--head` for PR creation.
- Do not use `--web` or `--editor`.
- Do not rely on `gh` to choose a remote; push with `git push -u origin <branch>` first.
- For issue creation, pass `--body-file` and `--title`.
- For review, pass `--approve`, `--comment`, or `--request-changes`; otherwise `gh` may prompt.

`gh` already disables the pager and color in non-TTY contexts. There is no `--no-pager` flag; do not set `GH_PAGER`.

## PR creation failures

### `no commits between ...`

- Wrong `--base` or `--head`.
- Branch not pushed to the remote.
- PR already merged or branch identical to the base.

Check:

```bash
git log --oneline origin/<base>..HEAD
git status --short --branch
git push -u origin <branch>
gh pr create --base <base> --head <branch> --title "..." --body-file pr-body.md
```

### `pull request already exists`

```bash
gh pr view --json number,url,state,headRefName
gh pr edit <number> --body-file pr-body.md
```

Do not open a duplicate PR.

### `must be on a branch`

Detached `HEAD` has no branch to associate with the PR. Create or switch to a branch first.

### `could not resolve to a PullRequest`

- Wrong number or repository.
- The PR belongs to a fork or another host.
- Pass `-R OWNER/REPO` or the full URL.

## Auth and permission errors

### `401 Unauthorized` / `authentication failed`

```bash
gh auth status
gh auth login
```

If the token is expired or `refresh_expired`, ask the user to re-authenticate.

### `403 Forbidden` / `Resource not accessible`

Possible causes:

- Missing scope (`repo`, `workflow`, `read:org`, `project`).
- SSO organization not authorized.
- GitHub App installation lacks permission.
- Rate limit.
- Protected branch or required review.

Check:

```bash
gh auth status
gh api rate_limit --jq '.rate'
gh pr view 123 --json reviewDecision,statusCheckRollup,mergeStateStatus
```

Fix scopes with `gh auth refresh -s repo,workflow,read:org` (user approval required). Do not use `--admin` to bypass protections.

### `404 Not Found`

- Wrong repository name or host.
- Private repository without access.
- The resource was deleted or renamed.
- Try `-R HOST/OWNER/REPO`; verify the number/URL.

## Wrong repository or host

- `gh` infers the repo from git remotes. A fork with `origin` and `upstream` may infer the wrong one.
- Run `gh repo set-default OWNER/REPO`, or pass `-R`.
- For GHES, pass `HOST/OWNER/REPO`.
- `GH_REPO=OWNER/REPO` sets the default for one process.

```bash
git remote -v
gh repo view --json nameWithOwner,url
gh repo set-default OWNER/REPO
```

## Checks and merge failures

### Checks pending

`gh pr checks` exits 8 while checks are pending.

```bash
gh pr checks 123 --watch
gh pr checks 123 --watch --required
```

### Merge rejected

Check:

```bash
gh pr view 123 --json mergeable,mergeStateStatus,reviewDecision,statusCheckRollup
```

- `BLOCKED`: missing review, failing required check, or unresolved conversation.
- `BEHIND`: base branch advanced; sync the branch.
- `DIRTY`: merge conflict; resolve locally and push.
- Merge queue enabled: use `gh pr merge 123 --auto`; do not bypass with `--admin`.
- Protected branch: respect the rules; do not force.

### `not mergeable`

Sync with the base branch:

```bash
git fetch origin
git rebase origin/<base>
# or merge if the branch is shared
git push --force-with-lease origin <branch>
gh pr checks 123 --watch
```

Only force push your own branch, never the base/protected branch.

## Rate limits

```bash
gh api rate_limit --jq '.rate'
gh api rate_limit --jq '.resources.graphql'
```

- Wait for the reset time; do not retry in a tight loop.
- Use `--paginate` carefully; large pages consume rate limit.
- Prefer targeted `--json` queries over repeated full scans.
- If a GitHub App token is rate-limited, use a user token or reduce calls.

## Preview or version errors

- `unknown command` or `unknown flag`: the installed `gh` is older than the command. Check `gh --version` and `gh <command> --help`.
- Preview commands (`gh discussion`, `gh issue artifact`, `gh event`, `gh repo read-file`, `gh repo read-dir`) may be absent or version-gated.
- GHES may not support a preview feature; fall back to the REST/GraphQL API or the web UI if the user approves.
- Do not invent flags; run `--help` for the installed version.

## Exit codes

- `0`: success.
- `1`: general error.
- `2`: command canceled or interrupted.
- `4`: authentication required.
- `8`: pending checks (`gh pr checks`); not a failure, but not ready.
- `gh help exit-codes` lists the full set for the installed version.

When an error is ambiguous, capture the exact command, the repository, and the error text; do not retry with more privileges.
