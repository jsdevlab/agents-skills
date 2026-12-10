---
name: gh
description: >-
  Use this skill whenever a repository has a GitHub remote and the task touches GitHub: prefer the GitHub CLI (`gh`) over raw `git` or the web UI for cloning, forking, syncing, pull requests, issues, reviews, comments, releases, Actions, discussions, search, and API calls, while keeping local Git for branches, commits, rebases, and conflicts. Covers `gh auth`, `--json`/`--jq`, pagination, `-R`, templates, English-only PR/issue text, `gh api` fallback, GitHub Enterprise, and troubleshooting. Trigger it when the user mentions `gh`, GitHub CLI, GitHub PRs or issues, reviews, checks, Actions, releases, forks, GitHub API, or asks to clone, push, open a PR, comment, or merge on GitHub. Chinese cues — GitHub CLI, gh 命令, PR, issue, 代码评审, 合并 PR, GitHub Actions, Release, Fork, GitHub API. Skip non-GitHub remotes, pure local Git work with no GitHub interaction, and release automation covered by release-plz or changesets.
---

# GitHub CLI (`gh`)

`gh` is the primary interface for GitHub. It is not a replacement for local Git: use `git` for branches, commits, rebases, conflicts, and local history, and use `gh` for everything that happens on GitHub.

## Prefer `gh` over `git` when the remote is GitHub

Detect the host first:

```bash
git remote get-url origin
git remote -v
```

If the URL host is `github.com` or a GitHub Enterprise host, use `gh` for GitHub-side work:

| Task | Prefer | Instead of |
| --- | --- | --- |
| Clone a repository | `gh repo clone OWNER/REPO` | `git clone https://github.com/...` |
| Fork and clone | `gh repo fork OWNER/REPO --clone` | Manual fork, remote add, fetch |
| Sync a fork | `gh repo sync` | Fetch, merge, push by hand |
| Check out a PR | `gh pr checkout 123` | `git fetch origin pull/123/head` |
| Create a PR | `gh pr create` | Push, then open the web UI |
| Inspect a PR | `gh pr view 123 --json ...` | Web UI or API by hand |
| Read a PR diff | `gh pr diff 123` | Fetching the branch only to diff |
| Watch checks | `gh pr checks 123 --watch` | Refreshing the web UI |
| Review a PR | `gh pr review 123 --approve/--comment/--request-changes` | Web UI |
| Comment on a PR | `gh pr comment 123 --body-file ...` | Web UI |
| Merge a PR | `gh pr merge 123 --squash/--merge/--rebase` | Local merge plus push, when protections apply |
| Create or edit an issue | `gh issue create` / `gh issue edit` | Web UI |
| Comment on an issue | `gh issue comment 123` | Web UI |
| Create a release | `gh release create v1.2.0` | Tag plus web upload |
| Inspect Actions | `gh run list` / `gh run view` / `gh run watch` | Web UI |
| Read a remote file | `gh repo read-file path` | Clone only to read one file |
| Call an uncovered API | `gh api ...` | `curl` with a copied token |

Local Git still owns:

- `git status`, `git diff`, `git add`, `git commit`
- `git switch`, `git branch`, `git rebase`, `git merge` for local branches
- `git stash`, `git log`, `git restore`, conflict resolution
- `git tag` when the tag is created locally before publishing

`gh pr merge` merges on GitHub. After it succeeds, update the local base branch with `git switch <base> && git pull --ff-only`.

## Preflight

```bash
git remote get-url origin
gh --version
gh auth status
gh repo view --json nameWithOwner,url,defaultBranchRef,isFork,parent
```

- `gh repo view` fails outside a GitHub repository; fall back to `git` and the host's tooling.
- If multiple remotes or a fork make repository inference ambiguous, run `gh repo set-default OWNER/REPO` or pass `-R OWNER/REPO`.
- For GitHub Enterprise, authenticate with `gh auth login --hostname HOST` and pass `--repo HOST/OWNER/REPO` when needed.

## Core rules

1. **Use `gh` only for GitHub.** A GitLab, Bitbucket, or local-only repository is not a `gh` target.
2. **Pass every required flag up front.** In non-TTY contexts `gh` does not prompt; it fails fast. Always pass `--title`, `--body`/`--body-file`, `--base`, and `--head` for PR creation.
3. **Use structured output.** Add `--json field1,field2` and `--jq` or `--template`. Run `--json` with no fields to list available fields. Do not parse human-formatted columns.
4. **Respect result caps.** `gh pr list`, `gh issue list`, and `gh search` default to 30 results. Pass `-L N` when more may exist; use `gh api --paginate` for raw API.
5. **Target the right repository.** `-R OWNER/REPO` overrides inference. Use `HOST/OWNER/REPO` for GHES.
6. **Authenticate first.** `gh auth status` before assuming access; `gh auth setup-git` when Git HTTPS operations need the same credentials.
7. **Respect protections.** Do not use `gh pr merge --admin` to bypass required reviews, checks, or a merge queue without explicit authorization.
8. **Follow repository templates and language rules.** Read PR/issue templates from their actual paths, fill them, and write PR/issue/review text in English. Use the `git-workflow` skill for branch, commit, template, and English-only rules.
9. **Use `gh api` only when typed commands cannot do it.** Prefer `gh pr`, `gh issue`, `gh repo`, `gh release`, and `gh run` over hand-built REST calls.
10. **Do not mutate someone else's GitHub object without permission.** Read-only inspection is fine; commenting, editing, closing, or merging requires the user's request.

Examples use bash line continuations (`\`). In PowerShell, put the command on one line or use a backtick instead; quote values such as `"@me"` and endpoints containing `{owner}`.

## Auth

```bash
gh auth status
gh auth login
gh auth setup-git
gh auth refresh -s repo,workflow,read:org
```

- `gh auth status --json hosts` reports refreshable tokens and `refresh_expired`.
- If `refresh_expired` appears, ask the user to run `gh auth login` or `gh auth refresh`; do not retry blindly.
- `GH_TOKEN` and `GITHUB_TOKEN` are used as-is and are not refreshed. Check `gh auth status` to see which source is active.
- Never print, log, commit, or paste `gh auth token` output. Prefer `gh api` so `gh` handles token refresh.
- SSO organizations may require `gh auth refresh -s ...` after authorizing the token.
- See [`references/auth-and-enterprise.md`](references/auth-and-enterprise.md).

## Repository operations

```bash
gh repo clone OWNER/REPO
gh repo fork OWNER/REPO --clone
gh repo sync
gh repo view --json nameWithOwner,defaultBranchRef,isFork,parent
gh repo set-default OWNER/REPO
gh repo read-file path/to/file --ref main
gh repo read-dir src --ref main
```

- `gh repo sync` updates a fork from its parent with a fast-forward; `--force` hard-resets and requires explicit approval.
- `gh repo read-file`/`read-dir` are newer preview commands; check `gh help repo read-file` on the installed version.
- See [`references/commands.md`](references/commands.md).

## Pull requests

```bash
gh pr list --state open --limit 50 --json number,title,author,headRefName,baseRefName,isDraft
gh pr view 123 --json number,title,state,isDraft,mergeable,reviewDecision,statusCheckRollup,headRefName,baseRefName,url
gh pr diff 123
gh pr checkout 123
gh pr checks 123 --watch
gh pr create --base main --head feat/123-add-sso \
  --title "feat(auth): add SSO login" \
  --body-file pr-body.md --draft
gh pr comment 123 --body-file review-reply.md
gh pr review 123 --request-changes --body-file review.md
gh pr merge 123 --squash --delete-branch
```

- Read the PR template before creating. `--template` exists, but prefer `--body-file` after reading the actual template, especially when it lives outside the canonical `.github/` paths.
- Do not use `--fill` when a template must be followed; `--fill` uses commit text and can skip required sections.
- `--base` is the target branch. It is not always `main`: GitFlow features target `develop`; hotfixes target the release branch.
- For a fork, pass `--head OWNER:BRANCH`.
- `--draft` until CI is green and the description is complete.
- `gh pr checks` exits 8 while checks are pending; use `--watch` or `--required`.
- `gh pr merge` supports `--merge`, `--squash`, `--rebase`, `--auto`, and `--delete-branch`. Use the repository's strategy.
- Do not use `--admin` unless the user explicitly authorizes bypassing protections.
- See [`references/pr-workflow.md`](references/pr-workflow.md).

## Issues

```bash
gh issue list --state open --limit 50 --json number,title,labels,assignees,state
gh issue view 123 --json number,title,body,state,labels,assignees,comments
gh issue create --title "bug: login redirects to /" --body-file issue-body.md \
  --label bug --assignee "@me"
gh issue comment 123 --body-file reply.md
gh issue close 123 --reason completed
gh issue develop 123 --checkout
```

- Discover issue templates anywhere in the repository, including `.github/workflows/` and nested folders; fill required fields.
- `gh issue create --template NAME` works for canonical issue templates; for non-canonical templates, read the file and use `--body-file`.
- `--attach` uploads images and videos; append `#alt text` to an image path.
- `gh issue develop --checkout` creates a linked branch and switches to it.
- See [`references/issues-and-content.md`](references/issues-and-content.md).

## Releases and Actions

```bash
gh release list --limit 20
gh release create v1.2.0 --generate-notes --title "v1.2.0"
gh release upload v1.2.0 ./dist/app.zip
gh run list --limit 20
gh run view <run-id> --log
gh run watch <run-id>
gh workflow run deploy.yml --ref main
```

- Create a release only when the user asks and the repository uses releases.
- Prefer annotated tags for releases; do not move or delete a published tag.
- Release notes and changelog entries are English.
- See [`references/commands.md`](references/commands.md).

## Output, search, and API

```bash
gh pr view 123 --json title,state,mergeable --jq '.state'
gh pr list --json number,title --jq '.[] | "\(.number) \(.title)"'
gh search prs --repo OWNER/REPO --author monalisa --label bug --limit 50
gh api repos/{owner}/{repo}/pulls/123/comments --paginate --jq '.[].body'
gh api graphql -f query='{ repository(owner:"OWNER", name:"REPO") { pullRequests { totalCount } } }'
gh api rate_limit --jq '.rate'
```

- `gh search` takes each qualifier as its own bare token; `gh pr list --search` takes one quoted query string.
- Use `--paginate` for raw API; `--slurp` wraps pages in one array.
- `-f/--raw-field` sends strings; `-F/--field` performs type conversion and supports `@file` and `-`.
- Use `gh api` for review-thread comments, GraphQL totals, and endpoints not exposed by typed commands.
- See [`references/output-and-api.md`](references/output-and-api.md).

## Templates and language

- Read PR and issue templates from the repository, including `.github/workflows/`, `docs/`, and nested template folders; do not assume canonical paths.
- Preserve headings, checklists, required fields, labels, and template comments.
- Fill every field in English; use `N/A` with a reason for inapplicable sections; check a box only when the work is done.
- PR titles use Conventional Commits in English.
- PR bodies, issue bodies, comments, reviews, and replies are English.
- Do not write Chinese in a PR or issue thread, even when the conversation with the user is Chinese.
- See the `git-workflow` skill for the full branch/commit/template workflow.

## Safety

- Do not use `--admin` to bypass protections without explicit authorization.
- Do not force push a default or protected branch through `gh` or `git`.
- Do not print or paste tokens, secrets, private keys, or customer data.
- Do not use `gh api` to perform destructive actions that the typed commands guard against.
- Do not close, merge, edit, or comment on someone else's PR/issue without permission.
- Do not use `gh` to bypass repository rules by editing files directly through the API.
- For destructive operations, ask for confirmation and state the target repository, number, and action.

## Troubleshooting

- `must provide --title and --body when not running interactively`: pass `--title` and `--body-file`.
- `gh pr create` cannot push or prompts for a remote: push the branch first with `git push -u origin <branch>`, then rerun.
- `401`: run `gh auth status`; re-authenticate.
- `403`: missing scope, SSO authorization, rate limit, or protected branch. Check `gh auth status` and `gh api rate_limit`; refresh scopes with `gh auth refresh -s ...`.
- `404`: wrong repository or host, private repository, or no access. Pass `-R HOST/OWNER/REPO`.
- Multiple remotes or fork ambiguity: `gh repo set-default OWNER/REPO`.
- Checks pending: `gh pr checks --watch` (exit 8 while pending).
- Merge queue: use `gh pr merge --auto`; do not use `--admin` to bypass it.
- GHES feature unavailable: check the installed GHES version and `gh` version; preview commands may not be supported.
- `gh: command not found`: install `gh`; do not fall back to `curl` with a copied token.
- See [`references/troubleshooting.md`](references/troubleshooting.md).

## Anti-patterns

- **Using `git` for GitHub objects.** Use `gh pr`, `gh issue`, `gh release`, `gh run`, `gh api`.
- **Using `curl` with a copied token.** Use `gh api`.
- **Parsing human-formatted output.** Use `--json` and `--jq`.
- **Forgetting `-L` or `--paginate`.** Results are silently capped.
- **Relying on interactive prompts.** Pass all required flags.
- **Using `--fill` over a template.** Fill the template in English.
- **Using `--admin` to force a merge.** Respect protections.
- **Printing `gh auth token`.** It can rotate and leak.
- **Assuming `main` is the PR base.** Use the repository's base branch.
- **Assuming templates are under `.github/`.** Search the whole repository.

## Checklist

- [ ] The remote host is GitHub, and `gh auth status` is healthy.
- [ ] The target repository is explicit or correctly inferred; `-R` is used when ambiguous.
- [ ] Read-only inspection used `--json`/`--jq` when parsing.
- [ ] Lists use `-L`; raw API uses `--paginate` when needed.
- [ ] Required flags were passed; no interactive prompt is required.
- [ ] PR/issue templates were found and preserved.
- [ ] PR title and all GitHub text are English Conventional Commits/English prose.
- [ ] `--admin`, force push, and destructive API calls were not used without explicit authorization.
- [ ] Checks and approvals were respected before merge.
- [ ] Local Git was used for branch, commit, rebase, and conflict resolution.

## Reference map

| Task | Read |
| --- | --- |
| Command map for repo, PR, issue, release, Actions, search, API | [`references/commands.md`](references/commands.md) |
| End-to-end PR workflow, templates, checks, review, merge | [`references/pr-workflow.md`](references/pr-workflow.md) |
| Issues, comments, attachments, discussions, issue artifacts | [`references/issues-and-content.md`](references/issues-and-content.md) |
| `--json`/`--jq`/`--template`, pagination, search, `gh api`, GraphQL | [`references/output-and-api.md`](references/output-and-api.md) |
| Auth, scopes, tokens, GHES, enterprise hosts | [`references/auth-and-enterprise.md`](references/auth-and-enterprise.md) |
| Errors, exit codes, prompts, rate limits, wrong-repo cases | [`references/troubleshooting.md`](references/troubleshooting.md) |

## Official links

- GitHub CLI manual: <https://cli.github.com/manual/>
- `gh` repository: <https://github.com/cli/cli>
- GitHub REST API: <https://docs.github.com/en/rest>
- GitHub GraphQL API: <https://docs.github.com/en/graphql>
