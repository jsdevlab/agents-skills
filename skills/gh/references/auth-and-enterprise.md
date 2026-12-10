# Authentication, tokens, and GitHub Enterprise

`gh` can use stored keyring credentials, an environment token, or a token read from stdin. Authenticate before any mutating action, and never expose the token.

## Contents

- [Check auth](#check-auth)
- [Log in](#log-in)
- [Scopes](#scopes)
- [Token sources and precedence](#token-sources-and-precedence)
- [Git credential helper](#git-credential-helper)
- [GitHub Enterprise](#github-enterprise)
- [CI and automation](#ci-and-automation)
- [Security rules](#security-rules)

## Check auth

```bash
gh auth status
gh auth status --json hosts
```

- The human output shows the active host, account, Git protocol, token source, and scopes.
- `--json hosts` reports refreshable tokens, `tokenExpiresAt`, and `refresh_expired`.
- If `refresh_expired` appears, the refresh token was rejected. Ask the user to run `gh auth login` or `gh auth refresh`; retrying will not fix it.
- `GH_TOKEN` or `GITHUB_TOKEN` is used as-is and is not refreshed; `gh auth status` shows which source is active.

## Log in

```bash
gh auth login
gh auth login --hostname ghe.example.com
gh auth login --git-protocol ssh --web
gh auth login --with-token < token.txt
gh auth refresh -s repo,workflow,read:org
```

- `gh auth login` is interactive unless flags supply everything; in an agent workflow, ask the user to run it or use `--with-token` with a token they provide securely.
- `--with-token` reads a token from standard input. Do not put the token in a command-line argument or shell history.
- `gh auth refresh -s ...` adds scopes to the current account.
- `gh auth logout --hostname HOST` removes stored credentials.
- Do not automate `gh auth login` with a token pasted into chat or logs.

## Scopes

| Scope | Use for |
| --- | --- |
| `repo` | Private repositories, issues, PRs, reviews, releases |
| `workflow` | Updating GitHub Actions workflow files |
| `read:org` | Reading organization membership and teams |
| `project` | Adding issues/PRs to projects |
| `gist` | Creating or editing gists |
| `notifications` | Reading notifications |
| `admin:public_key` | Managing SSH keys; rarely needed by an agent |

Prefer least privilege. Request the smallest set that supports the task. `gh auth refresh -s repo,workflow` is safer than granting `admin:*`.

## Token sources and precedence

- Stored credentials in the OS keyring.
- `GH_TOKEN` for github.com or the active host.
- `GITHUB_TOKEN` as a fallback for github.com.
- `GH_ENTERPRISE_TOKEN` for GitHub Enterprise hosts.
- `--with-token` when logging in.

Rules:

- Do not print `gh auth token`; it may be a rotating token and it leaks into logs.
- Prefer `gh api` over raw HTTP so `gh` handles refresh.
- Do not cache a token in a file, environment dump, or commit.
- If a token is exposed, revoke it immediately and re-authenticate.

## Git credential helper

```bash
gh auth setup-git
gh auth setup-git --hostname ghe.example.com
```

- Configures Git to use `gh` as the credential helper for HTTPS.
- Use it when `git push`/`git fetch` needs the same credentials as `gh`.
- It does not replace SSH keys; if the repository uses SSH, configure SSH separately.
- Do not change the helper if the repository uses a different credential manager.

## GitHub Enterprise

```bash
gh auth login --hostname ghe.example.com
gh auth status --hostname ghe.example.com
gh repo view HOST/OWNER/REPO --json nameWithOwner,defaultBranchRef
gh api --hostname ghe.example.com repos/OWNER/REPO
```

- Use `--hostname` for login/status and `HOST/OWNER/REPO` for `-R`.
- `GH_HOST` sets the default host for commands.
- GHES versions lag github.com: issue types/sub-issues, discussions, issue artifacts, event streaming, attachments, and `repo read-file` may be unavailable or version-gated.
- Check `gh --version` and the GHES version before relying on preview commands.
- For a GHE.com tenant, the host is `*.ghe.com`; expiring tokens may be supported.

## CI and automation

```bash
gh auth status
gh pr view 123 --json state
GH_TOKEN="$TOKEN" gh pr comment 123 --body-file comment.md
```

- Provide `GH_TOKEN` with the minimum scopes and set it as a secret.
- Do not run `gh auth login` interactively in CI.
- Do not echo the token or pass it as a command-line argument.
- Pin the `gh` version or install it explicitly in CI; a preview command may change.
- Use `gh api` for endpoints not covered by typed commands; it uses the same auth.

## Security rules

- Never print, log, commit, or paste a token.
- Never put a token in a URL, query string, or issue/PR body.
- Never use `--admin` or an over-scoped token to bypass protections.
- Redact secrets and customer data from logs, screenshots, and attachments.
- Revoke a leaked token immediately; deleting the message is not enough.
- Ask the user before changing auth, scopes, hosts, or the Git credential helper.
