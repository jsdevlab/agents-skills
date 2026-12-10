# Pull request workflow with `gh`

Use `gh` for the GitHub side of a PR and `git` for the local branch. Follow the `git-workflow` skill for branch-first development, Conventional Commits, templates, English-only text, and merge safety.

## Contents

- [Before creating the PR](#before-creating-the-pr)
- [Find and fill the template](#find-and-fill-the-template)
- [Create the PR](#create-the-pr)
- [Inspect and review](#inspect-and-review)
- [Respond to review](#respond-to-review)
- [Merge](#merge)
- [After merge](#after-merge)
- [Forks and stacked PRs](#forks-and-stacked-prs)
- [Common failures](#common-failures)

## Before creating the PR

1. Create a branch and commit with `git`, following Conventional Commits.
2. Rebase or merge the base branch safely.
3. Push the branch before calling `gh pr create`:

```bash
git push -u origin <branch>
```

- In non-TTY contexts, `gh pr create` does not prompt to choose a remote or create a fork. Push first.
- If the branch was rebased after being pushed, use `git push --force-with-lease origin <branch>` only for your own branch and only with approval.

## Find and fill the template

Search the whole repository, not only `.github/`:

```bash
git ls-files --cached --others --exclude-standard | grep -iE '(pull|merge)[-_]?request.*template|issue.*template|template.*(pull|merge|issue)|pr[-_]?template'
git ls-files --cached --others --exclude-standard -- '.github/workflows/*'
git grep -n -iE 'template|pull_request_template|body-path' -- .github/workflows
```

On PowerShell, replace the `grep` pipe with `Select-String -Pattern '...'`.

- Read the selected template in full.
- Preserve headings, checklists, comments, and required fields.
- Fill every field in English. Use `N/A` with a reason for sections that do not apply.
- Do not delete sections to make the PR shorter.
- Check a box only when the work was done.
- Link issues with `Closes #123` only when the PR should close them.

`gh pr create` has `-T/--template`, but prefer reading the template and passing `--body-file`:

```bash
gh pr create --base <base> --head <branch> \
  --title "feat(auth): add SSO login" \
  --body-file pr-body.md --draft
```

- `--template` is useful for canonical templates, but it may not resolve a template stored in `.github/workflows/` or a nested folder.
- `--body-file` preserves your filled template exactly, including checkboxes and comments.
- Do not use `--fill` when a template must be followed; it derives text from commits and can skip required sections.

## Create the PR

```bash
gh pr create \
  --base <base-branch> \
  --head <branch> \
  --title "feat(auth): add SSO login" \
  --body-file pr-body.md \
  --draft
```

- `--base` is the target branch: the default branch for GitHub Flow, `develop` for a GitFlow feature, or the release branch for a hotfix.
- For a fork, use `--head OWNER:BRANCH`.
- Use `--draft` until CI is green and the description is complete.
- Add `--reviewer`, `--assignee`, `--label`, `--milestone`, or `--project` when the repository expects them.
- If the PR should close an issue, include `Closes #123` in the body.
- `gh pr create --dry-run` previews without creating; it may still push git changes.
- `gh pr create --web` opens the browser; do not use it in a non-interactive agent workflow.

## Inspect and review

```bash
gh pr view 123 --json number,title,body,state,isDraft,mergeable,mergeStateStatus,reviewDecision,statusCheckRollup,headRefName,baseRefName,headRefOid,url
gh pr diff 123
gh pr checks 123
gh pr checks 123 --watch --required
gh pr status
```

- `gh pr checks` exits 8 while checks are pending. Treat it as "not ready", not success.
- `gh pr checks --required` limits to required checks.
- `gh pr view --json comments` returns issue-level comments; review-thread comments require `gh api repos/{owner}/{repo}/pulls/123/comments`.
- `gh pr diff` is read-only; `gh pr checkout` switches branches or creates a worktree.

## Respond to review

```bash
gh pr comment 123 --body-file reply.md
gh pr review 123 --comment --body-file review.md
gh pr review 123 --request-changes --body-file changes.md
gh pr review 123 --approve --body-file approval.md
```

- All review comments and replies are English.
- Be specific: what changed, where, and how it was verified.
- Push the fix before resolving a thread.
- Do not approve your own PR when the repository requires an independent reviewer.
- Do not edit or resolve someone else's comment without permission.

## Merge

```bash
gh pr merge 123 --squash --delete-branch
gh pr merge 123 --merge --delete-branch
gh pr merge 123 --rebase --delete-branch
gh pr merge 123 --auto
```

- Use the repository's merge strategy: merge commit, squash, or rebase.
- `--auto` enables auto-merge; with a merge queue, it adds the PR to the queue when checks pass.
- With a required merge queue, pass `--auto` without a strategy. For non-queue auto-merge, add the repository's `--squash`/`--merge`/`--rebase`.
- Do not merge with red CI, missing approvals, or unresolved blocking comments.
- Do not use `--admin` to bypass protections unless the user explicitly authorizes it and the repository allows it.
- `--delete-branch` deletes the remote branch and the local branch after merge; confirm this is the repository convention.
- If the repository uses a merge queue, do not merge directly around it.

## After merge

```bash
git switch <base-branch>
git pull --ff-only origin <base-branch>
git branch -d <branch>
git fetch --prune
```

- Confirm the base branch CI is green.
- Confirm the linked issue closed or was updated.
- Delete the local branch only after confirming the merge.
- If a merged PR must be undone, use `git revert` in a new PR; do not rewrite the base branch.

## Forks and stacked PRs

- Fork: push the branch to your fork, then `gh pr create --head OWNER:BRANCH --base <upstream-base>`.
- Stacked PRs: set `--base` to the parent branch, and state the dependency order in the body.
- After the parent merges, retarget the child PR with `gh pr edit <number> --base <new-base>`.
- Do not open a PR from a branch that still contains unrelated work.

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| `must provide --title and --body when not running interactively` | Missing flags in a non-TTY context | Pass `--title` and `--body-file` |
| `no commits between ...` | Wrong `--base` or `--head`, or branch not pushed | Check the branch and base; push with `git push -u origin <branch>` |
| `pull request already exists` | A PR is already open for the branch | `gh pr view <number>` and update it |
| `could not resolve to a PullRequest` | Wrong repository or number | Pass `-R OWNER/REPO`; verify the number |
| Checks pending, exit 8 | CI still running | `gh pr checks <number> --watch` |
| Merge rejected | Protection, missing review, failing check, or queue | Inspect `gh pr view --json reviewDecision,statusCheckRollup,mergeStateStatus`; do not use `--admin` |
| `not mergeable` | Conflict with the base branch | Sync the branch with `git`, resolve, push, and wait for checks |
| `Resource not accessible by integration` | Token scopes or app permissions | Check `gh auth status`; refresh scopes or ask the user |
