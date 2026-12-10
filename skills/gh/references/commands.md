# `gh` command map

Use this as a quick index. Run `gh <command> <subcommand> --help` for the installed version before relying on a flag; preview commands change.

## Contents

- [Auth and configuration](#auth-and-configuration)
- [Repository](#repository)
- [Pull requests](#pull-requests)
- [Issues](#issues)
- [Releases](#releases)
- [Actions](#actions)
- [Search](#search)
- [API](#api)
- [Other commands](#other-commands)

## Auth and configuration

```bash
gh auth status
gh auth status --json hosts
gh auth login
gh auth login --hostname ghe.example.com
gh auth setup-git
gh auth refresh -s repo,workflow,read:org
gh auth logout --hostname github.com
gh config list
gh config set editor "code --wait"
gh alias list
gh alias set prc 'pr create --fill'
gh extension list
```

- `gh auth status` is read-only and safe; `gh auth login` is interactive and needs the user.
- Do not print `gh auth token`; use `gh api` so `gh` refreshes the token.
- `gh auth setup-git` configures Git to use `gh` as the credential helper for HTTPS.
- For GHES, use `--hostname`; for multiple hosts, `gh auth status` shows each one.

## Repository

```bash
gh repo clone OWNER/REPO
gh repo clone OWNER/REPO -- --depth 1
gh repo fork OWNER/REPO --clone
gh repo fork OWNER/REPO --clone --remote
gh repo sync
gh repo sync OWNER/FORK --branch main
gh repo view --json nameWithOwner,description,defaultBranchRef,isFork,parent,url
gh repo view OWNER/REPO --json nameWithOwner,defaultBranchRef
gh repo set-default OWNER/REPO
gh repo edit --description "..." --add-topic skills
gh repo read-file README.md --ref main
gh repo read-dir src --ref main
```

- `gh repo sync` fast-forwards a fork from its parent. `--force` hard-resets; require explicit approval.
- `gh repo set-default` is the fix for ambiguous remotes or a fork with an `upstream`.
- `gh repo read-file`/`read-dir` are newer preview commands; they read over the API without cloning.
- `gh repo delete`, `gh repo archive`, and `gh repo edit` are mutating; require explicit permission.

## Pull requests

```bash
gh pr list --state open --limit 50
gh pr list --state open --limit 50 --json number,title,author,headRefName,baseRefName,isDraft,reviewDecision,statusCheckRollup
gh pr list --search "is:open review:required" --limit 50

gh pr view 123
gh pr view 123 --json number,title,body,state,isDraft,mergeable,mergeStateStatus,reviewDecision,statusCheckRollup,headRefName,baseRefName,headRefOid,url
gh pr view 123 --json comments
gh pr diff 123
gh pr checks 123
gh pr checks 123 --watch --required
gh pr status

gh pr checkout 123
gh pr checkout 123 --worktree ../pr-123

gh pr create --base main --head feat/123-add-sso \
  --title "feat(auth): add SSO login" \
  --body-file pr-body.md --draft

gh pr edit 123 --title "feat(auth): add SSO login" --body-file pr-body.md
gh pr comment 123 --body-file comment.md
gh pr review 123 --comment --body-file review.md
gh pr review 123 --approve --body-file approval.md
gh pr review 123 --request-changes --body-file changes.md

gh pr ready 123
gh pr merge 123 --squash --delete-branch
gh pr merge 123 --merge
gh pr merge 123 --rebase
gh pr merge 123 --auto
gh pr close 123
gh pr reopen 123
```

- `gh pr view` `comments` is an issue-level comment field; review-thread comments need `gh api repos/{owner}/{repo}/pulls/123/comments`.
- `gh pr checks` exits 8 while checks are pending. Do not treat that as success.
- `gh pr create --base` is the target branch; set it explicitly for GitFlow or release branches.
- `gh pr create --template` resolves a template; verify it is the right file. For non-canonical templates, read the file and use `--body-file`.
- `--fill` uses commit text and can omit template sections; do not use it when a template must be followed.
- `gh pr merge --admin` bypasses requirements; do not use without explicit authorization.
- `gh pr merge` without a strategy asks for one in a terminal; in non-TTY it may fail. Pass `--merge`, `--squash`, or `--rebase`.
- For a branch that requires a merge queue, pass `--auto` without a strategy; the queue chooses the merge. For non-queue auto-merge, add the repository's `--squash`/`--merge`/`--rebase`.

## Issues

```bash
gh issue list --state open --limit 50
gh issue list --state open --limit 50 --json number,title,labels,assignees,state,createdAt,updatedAt
gh issue list --search "is:open label:bug" --limit 50

gh issue view 123
gh issue view 123 --json number,title,body,state,labels,assignees,comments,createdAt,updatedAt
gh issue create --title "bug: login redirects to /" --body-file issue-body.md \
  --label bug --assignee "@me"
gh issue create --title "..." --body-file issue-body.md --type Bug --parent 100
gh issue create --title "..." --body-file issue-body.md --blocked-by 200,201

gh issue comment 123 --body-file comment.md
gh issue edit 123 --title "bug: login redirects to /" --body-file issue-body.md
gh issue close 123 --reason completed
gh issue close 123 --reason "not planned"
gh issue reopen 123
gh issue develop 123 --checkout
gh issue develop 123 --checkout --worktree ../issue-123
gh issue transfer 123 OTHER/REPO
```

- Issue templates may live outside `.github/`; read the actual template before composing the body.
- `gh issue create --template NAME` uses a canonical issue template; for a custom path, use `--body-file`.
- `--type`, `--parent`, and `--blocked-by`/-`--blocking` require a newer GHES or github.com; check the installed host version.
- `gh issue develop` creates a linked branch; use it instead of inventing a branch name when the repository uses linked branches.

## Releases

```bash
gh release list --limit 20
gh release view v1.2.0
gh release view v1.2.0 --json tagName,name,isDraft,isPrerelease,publishedAt,assets
gh release create v1.2.0 --generate-notes --title "v1.2.0"
gh release create v1.2.0 --draft --generate-notes
gh release upload v1.2.0 ./dist/app.zip
gh release download v1.2.0 --pattern '*.zip'
gh release delete v1.2.0
```

- `gh release create` can create the tag from the default branch if it does not exist; use `--target` or `--verify-tag` when the tag must be exact.
- Prefer annotated tags for releases; do not move or delete published tags.
- Release titles, notes, and changelog entries are English.
- `gh release delete` is destructive; require explicit approval.

## Actions

```bash
gh run list --limit 20
gh run list --workflow ci.yml --limit 20
gh run view <run-id>
gh run view <run-id> --log
gh run view <run-id> --json status,conclusion,headBranch,event,url
gh run watch <run-id>
gh run rerun <run-id>
gh run rerun <run-id> --failed
gh run cancel <run-id>
gh run download <run-id>
gh workflow list
gh workflow view ci.yml
gh workflow run ci.yml --ref main
```

- `gh run watch` waits for completion; it is useful after pushing a PR.
- `gh run rerun`, `gh run cancel`, and `gh workflow run` mutate CI; use only when the user asks.
- `gh run view --log` can be large; filter with `--job` or read the failing job.

## Search

```bash
gh search repos "topic:cli" --limit 50
gh search issues --repo OWNER/REPO is:open label:bug --limit 50
gh search prs --repo OWNER/REPO is:open review:required --limit 50
gh search code "function handleLogin" --repo OWNER/REPO
gh search commits --repo OWNER/REPO "fix auth"
gh search users monalisa
```

- `gh search` is cross-repository and uses GitHub's search index.
- Pass qualifiers as separate bare tokens; quote only multi-word free text.
- For a bot author, use `--app dependabot` or `--author "dependabot[bot]"`.
- `gh issue list --search` and `gh pr list --search` take one quoted query and are scoped to one repo.

## API

```bash
gh api repos/{owner}/{repo}
gh api repos/{owner}/{repo}/pulls/123/comments --paginate
gh api repos/{owner}/{repo}/pulls/123/comments --paginate --slurp --jq '.[] | .body'
gh api repos/{owner}/{repo}/issues --method GET -f state=open -f per_page=100
gh api repos/{owner}/{repo}/issues -F title="bug: ..." -F body=@issue-body.md
gh api graphql -f query='{ viewer { login } }'
gh api graphql -f query='query($owner:String!,$repo:String!){ repository(owner:$owner,name:$repo){ pullRequests { totalCount } } }' -F owner=OWNER -F repo=REPO
gh api rate_limit --jq '.rate'
```

- `{owner}`, `{repo}`, and `{branch}` are filled from the current repository (or `GH_REPO`).
- `-f/--raw-field` sends a string; `-F/--field` converts booleans, numbers, and null, and supports `@file` and `-`.
- `--input file` sends a raw JSON body; use it for complex payloads.
- `--paginate` follows pages; `--slurp` wraps all pages into one array.
- Prefer typed commands; use `gh api` when the data or endpoint is not exposed.

## Other commands

```bash
gh gist create file.txt --public
gh gist list --limit 20
gh discussion list --limit 20
gh issue artifact list 123
gh event listen --resource https://github.com/OWNER/REPO/pull/123 --event com.github.pull_request.review.submitted.v1
gh help exit-codes
gh help formatting
```

- `gh discussion`, `gh issue artifact`, `gh event`, `gh repo read-file`, and `gh repo read-dir` are preview or newer commands; check `gh --version` and `--help`.
- `gh event listen` is for waiting for PR reviews/CI/merge/close without polling; it is github.com-only in the preview.
- Do not use `gh gist create` for secrets or internal logs.
