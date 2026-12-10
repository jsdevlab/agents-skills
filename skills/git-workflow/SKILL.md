---
name: git-workflow
description: >-
  Use this skill to run a disciplined Git development workflow from branch creation through commit, pull request, review, and merge: detect the default branch, never develop on main/master, create short-lived branches, write Conventional Commits, follow repository PR and issue templates, write all commit/PR/issue/review text in English, sync and rebase safely, resolve conflicts, and clean up. Trigger it when the user mentions a Git workflow, branching strategy, creating or switching branches, Conventional Commits, commit messages, PR or issue templates, review comments, merge versus rebase, force push, or asks to commit, push, or open a PR. Chinese cues — Git 工作流, 分支策略, 创建分支, 提交规范, Conventional Commits, 提交信息, PR 模板, issue 模板, 代码评审, merge/rebase, 冲突解决, 强制推送. Skip pure Git command lookups that do not change workflow, repository hosting setup unrelated to Git flow, and release automation covered by release-plz or changesets.
---

# Git Development Workflow

A disciplined Git workflow for changes that reach a shared repository. The rules below are mandatory. Repository rules may be stricter; they never authorize direct work on the default branch.

## Non-negotiable rules

1. **Never develop on `main`, `master`, or `trunk`.** Create a branch before editing or committing. Also avoid direct work on `develop`, release branches, or any protected integration branch; use the repository's documented branch type. This skill does not authorize direct default-branch commits; if the user asks for one, refuse, explain the risk, and create a branch instead.
2. **Use a short-lived branch per change.** Branch from the updated base branch, keep the branch focused, and merge it promptly.
3. **Use Conventional Commits for every commit.** The message must match `<type>(<scope>): <summary>` or `<type>: <summary>`, with an optional body and footers.
4. **Write commit, PR, issue, and review text in English only.** This includes commit subjects and bodies, PR titles and descriptions, issue titles and bodies, review comments, and replies. Code identifiers and quoted error output keep their original form.
5. **Follow repository templates.** If a PR template, issue form, or issue template exists, read it and preserve its structure. Do not delete sections or required fields.
6. **Keep one logical change per commit and per PR.** Split unrelated work; do not hide it in a large commit.
7. **Commit, push, and open a PR only when the user asks.** This skill defines how to do those actions, not permission to perform them.

## Workflow

### 0. Preflight

Run these before changing anything:

```bash
git rev-parse --show-toplevel
git branch --show-current
git status --short
git remote -v
git symbolic-ref --short refs/remotes/origin/HEAD
```

- `git symbolic-ref --short refs/remotes/origin/HEAD` prints `origin/main` or `origin/master`. Strip the `origin/` prefix to get the default branch.
- If the command fails, try `git remote show origin`, then `git config --get init.defaultBranch`, then fall back to `main`.
- `<base-branch>` is the branch this change integrates into: the default branch for GitHub Flow, `develop` for feature work in GitFlow, or the release branch for a hotfix. Read `CONTRIBUTING.md` and repository settings; do not assume `origin/HEAD` is the PR base.
- A blank current branch means detached `HEAD`. Stop and ask before committing.
- Do not run `git fetch` or `git pull` until you know the remote and the branch.

Read the repository rules before writing any message:

```bash
git ls-files \
  'CONTRIBUTING.md' 'AGENTS.md' 'CLAUDE.md' \
  'commitlint.config.*' '.commitlintrc*' \
  '.github/pull_request_template.md' '.github/PULL_REQUEST_TEMPLATE.md' \
  '.github/PULL_REQUEST_TEMPLATE/*' '.github/ISSUE_TEMPLATE/*' \
  '.gitlab/merge_request_templates/*' '.gitlab/issue_templates/*'

# Templates are not limited to .github/. Search the whole repository.
git ls-files --cached --others --exclude-standard | grep -iE '(pull|merge)[-_]?request.*template|issue.*template|template.*(pull|merge|issue)|pr[-_]?template'
git grep -n -iE 'template|pull_request_template|issue_template|body-path' -- .github/workflows
```

- Templates may live in `.github/workflows/`, `docs/`, `templates/`, or any nested folder. A workflow or `CONTRIBUTING.md` may point to the real template path.
- Omit paths that do not exist; a failed pathspec does not mean there is no template.
- On PowerShell, replace the `grep -iE '...'` pipe with `Select-String -Pattern '...'`.
- If a repository rule conflicts with this skill, follow the stricter repository rule. Never let a repository rule justify direct work on the default branch.

### 1. Create the branch

```bash
git fetch origin
git switch <base-branch>
git pull --ff-only origin <base-branch>
git switch -c <type>/<short-kebab-summary>
```

- Use `git switch` when available (Git 2.23+); `git checkout -b` is the fallback.
- If the base branch has no local copy, create it from the remote: `git switch --track origin/<base-branch>`.
- In a fork, fetch `upstream` and branch from `upstream/<base-branch>`; push the branch to `origin` (your fork).
- If you are already on the base branch with uncommitted changes for this task, do not pull over them. Run `git fetch origin`, create the branch with `git switch -c ...` so the changes move with you, then rebase onto `origin/<base-branch>` after the first commit. Never commit them on the base, default, or any protected branch.
- If the changes are unrelated, stash them or leave them untouched; do not mix them into this branch.
- Branch names are English ASCII: lowercase, hyphens, no spaces, no personal names. Prefix with the commit type, optionally with an issue key: `feat/123-add-sso`, `fix/login-redirect`.
- See [`references/branching-and-sync.md`](references/branching-and-sync.md).

### 2. Implement and commit

Before staging:

```bash
git status --short
git diff
git diff --staged
```

Stage only the files for one logical change:

```bash
git add -- path/to/file1 path/to/file2
git add -- 'src/components/'
```

- Avoid `git add .` unless you have inspected every changed file.
- Never stage `.env`, credentials, private keys, generated build output, or large binaries.
- If the index already contains unrelated changes, unstage them first with `git reset -q -- path`.
- If a merge, rebase, cherry-pick, or revert is in progress, do not unstage or split the commit; follow the in-progress operation to completion.
- When `MERGE_HEAD` exists, finish with `git commit --no-edit`; for `CHERRY_PICK_HEAD` or `REVERT_HEAD`, use `git cherry-pick --continue` or `git revert --continue`. Keep Git's prepared message; do not pass a new `-m` message or `--cleanup`.

Write the message from the diff:

```text
<type>[(<scope>)][!]: <summary>

<body: why the change is needed>

<footer: BREAKING CHANGE, Refs, Closes>
```

- Summary is imperative, English, 72 characters or fewer, and has no trailing period.
- Body explains why; wrap at 72 characters.
- Use `BREAKING CHANGE:` for incompatible changes, and `!` before the colon as a second signal.
- Use `Refs: #123` for related work and `Closes: #123` when the commit truly closes an issue. In a PR body, GitHub also accepts `Closes #123`.
- See [`references/commits.md`](references/commits.md).

Commit and verify:

```bash
git commit -m "fix(auth): resolve login redirect loop"
git log -1 --stat --first-parent
git status --short
```

- Do not use `--no-verify`. If a hook fails, fix the cause and commit again.
- Follow the repository's test policy. With TDD, keep the red-green-refactor order and never weaken or skip existing tests to make a commit green.
- Amend or rewrite history only on your own unpushed branch. Never rewrite a shared branch, the base branch, or the default branch.

### 3. Sync and validate before the PR

```bash
git fetch origin
git rebase origin/<base-branch>
```

- Rebase your own feature branch to keep history linear.
- If the branch is shared with other people, merge `origin/<base-branch>` instead of rebasing.
- Never rebase `main`, `master`, `trunk`, `develop`, a release branch, or any protected branch.
- Resolve conflicts, run the repository's tests, lint, and type checks, then continue the rebase.
- See [`references/branching-and-sync.md`](references/branching-and-sync.md) and [`references/safety-and-recovery.md`](references/safety-and-recovery.md).

### 4. Prepare the pull request

Push the branch before opening the PR:

```bash
git push -u origin <branch>                  # first push
git push --force-with-lease origin <branch>  # after rebasing your own remote branch
```

- The first push sets the upstream branch.
- Use `--force-with-lease` only for your own branch, only after a rebase, and only with explicit approval; never for the default or a protected branch.
- If the remote branch diverged unexpectedly, stop and inspect instead of forcing.
- Push only when the user asked you to push.
- Open the PR against `<base-branch>`; for a fork, use `--head <owner>:<branch>`.
- For a GitHub remote, prefer `gh pr create` with `--base`, `--head`, `--title`, and `--body-file`; see the `gh` skill.

Discover and read the template before writing. Do not stop at the canonical paths:

- `.github/pull_request_template.md`
- `.github/PULL_REQUEST_TEMPLATE.md`
- `.github/PULL_REQUEST_TEMPLATE/*.md`
- `.gitlab/merge_request_templates/*.md`
- Any repository file matching `*pull*request*template*`, `*merge*request*template*`, or `*issue*template*`, including files under `.github/workflows/`, `docs/`, `templates/`, and deeper folders.
- Any template path referenced by `.github/workflows/*` or `CONTRIBUTING.md`.

Rules:

- The PR title uses Conventional Commits and English: `feat(auth): add SSO login`.
- Preserve the template's headings, checklists, and comments. Fill every required field.
- If a section does not apply, write `N/A` with a short reason; do not delete it.
- Check a checkbox only when the action was actually done.
- Link the issue with `Closes #123` only when the PR should close it.
- Use a draft PR for incomplete work.
- If several templates exist, choose the one that matches the change type; do not invent a new format.
- See [`references/pr-and-issues.md`](references/pr-and-issues.md).

### 5. Review and respond

- Self-review the full diff before requesting review: `git diff origin/<base-branch>...HEAD`.
- Keep the PR focused; split unrelated changes.
- Reply to review comments in English, specifically and actionably.
- Push fixes as new commits, or use fixup commits plus autosquash only when the branch is yours and not shared.
- Re-run tests and CI after every change.
- Resolve a thread only after the fix is pushed and verified.
- Do not edit someone else's PR or issue without explicit permission.
- See [`references/review-merge-release.md`](references/review-merge-release.md).

### 6. Merge and clean up

- Merge only when required approvals are present and CI is green.
- On GitHub, prefer `gh pr merge` and its checks/approval flow; do not bypass protections with `--admin`.
- Use the repository's merge strategy: merge commit, squash, or rebase.
- Never force push to the default or a protected branch.
- Force push only your own branch, with `--force-with-lease`, and only after explicit approval.
- Delete the remote and local branch after merge.
- Tag releases only when the user asks and the repository uses tags.
- See [`references/review-merge-release.md`](references/review-merge-release.md).

## Branching strategies

Default to GitHub Flow: branch from the updated default branch, open a PR, merge after review and CI, and deploy from the default branch.

- **Trunk-based:** use very short-lived branches and feature flags. This skill still forbids direct work on the trunk.
- **GitFlow:** create feature branches from `develop`, release branches from `develop`, and hotfix branches from the release or default branch. Follow the repository's documented base branches.
- **Fork-based:** push the branch to your fork and open the PR against the upstream base branch.

The strategy changes the base branch and merge policy, not the ban on developing on the default branch.

## Branch naming

```text
<type>/<kebab-case-summary>
<type>/<issue-key>-<kebab-case-summary>
```

Examples:

```text
feat/123-add-sso
fix/login-redirect-loop
docs/update-install-guide
refactor/extract-token-store
test/cover-refresh-flow
ci/pin-actions
hotfix/security-patch
```

`<type>` matches the commit type: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. `hotfix/` is allowed for an urgent production fix; use `fix` as the commit type.

## Commit types

| Type | Use for | Example |
| --- | --- | --- |
| `feat` | A new feature | `feat(auth): add SSO login` |
| `fix` | A bug fix | `fix(api): handle null user response` |
| `docs` | Documentation only | `docs(readme): update install steps` |
| `style` | Formatting, no logic change | `style: format auth module` |
| `refactor` | Code change that is neither a feature nor a fix | `refactor(db): extract pool factory` |
| `perf` | Performance improvement | `perf(query): add users email index` |
| `test` | New or changed tests | `test(auth): cover token refresh` |
| `build` | Build system or dependencies | `build(deps): bump tokio to 1.44` |
| `ci` | CI configuration | `ci: pin checkout action` |
| `chore` | Other maintenance | `chore: update editorconfig` |
| `revert` | Revert an earlier commit | `revert: revert "feat(auth): add SSO login"` |

Repository-specific types win only when the repository documents them.

## PR and issue template rules

- Read the template file completely before writing; do not rely on memory.
- Search the whole repository, including `.github/workflows/` and nested folders; do not assume the template is in a canonical `.github/` path.
- If a workflow or `CONTRIBUTING.md` references a template path, follow that reference.
- Keep the template's language for headings, but write the filled content in English.
- Preserve required fields, checklists, labels, and `config.yml` choices.
- For issue forms, fill every required input and provide versions, platform, reproduction steps, expected behavior, actual behavior, and logs where asked.
- For PRs, include a test plan and a risk or rollout note when the template asks.
- All PR and issue comments, including review replies, are English only.
- See [`references/pr-and-issues.md`](references/pr-and-issues.md) for GitHub and GitLab paths, template examples, and comment rules.

## Merge versus rebase

- Rebase your own unpublished feature branch onto the updated base branch.
- Merge when the branch is shared, when multiple people work on it, or when the repository forbids rebasing.
- Never rebase or force push the default branch, `develop`, a release branch, a protected branch, or a branch other people may have based work on.
- Resolve conflicts manually, remove conflict markers, run tests, and continue the operation.

## Anti-patterns

- **Committing on `main`/`master`/`develop` or a release branch.** Create a branch first.
- **`git add .` or `git commit -a` without review.** Stage explicit paths.
- **Vague or non-English commit messages.** Use Conventional Commits in English.
- **Ignoring PR/issue templates.** Preserve and fill them.
- **Mixing unrelated changes.** One logical change per commit and PR.
- **`WIP` commits on a shared branch.** Keep them local, or squash before review when the branch is yours.
- **Rebasing a shared branch.** Merge instead.
- **Force pushing the default branch.** Never.
- **`git commit --no-verify` or `--no-gpg-sign`.** Fix the hook or signing setup.
- **Committing secrets or generated files.** Stop and clean the index.
- **Merging with red CI or missing approvals.** Wait and fix.
- **Resolving a review thread before pushing the fix.** Verify first.

## Validation checklist

- [ ] The current branch is not `main`, `master`, `trunk`, `develop`, or a protected integration branch.
- [ ] The branch name is English, lowercase, hyphenated, and type-prefixed.
- [ ] Each commit contains one logical change.
- [ ] Each commit message matches Conventional Commits and is English.
- [ ] The summary is imperative, at most 72 characters, and has no trailing period.
- [ ] Breaking changes use `!` and a `BREAKING CHANGE:` footer.
- [ ] No secrets, generated files, or unrelated changes are staged.
- [ ] The branch is synced with the base branch.
- [ ] The branch is pushed with its upstream set before the PR.
- [ ] Tests, lint, and type checks pass.
- [ ] Existing tests were not weakened or skipped to make the change pass.
- [ ] The PR/issue template was searched across the whole repository, then read and preserved.
- [ ] PR title, body, issue text, and review comments are English.
- [ ] CI is green and required approvals exist before merge.
- [ ] The branch is deleted after merge.

## Reference map

| Task | Read |
| --- | --- |
| Default branch detection, branch naming, sync, rebase/merge, conflicts | [`references/branching-and-sync.md`](references/branching-and-sync.md) |
| Conventional Commits, staging, splitting, English-only messages, commitlint | [`references/commits.md`](references/commits.md) |
| PR and issue templates, titles, bodies, comments, review replies | [`references/pr-and-issues.md`](references/pr-and-issues.md) |
| Self-review, review responses, merge strategies, releases, cleanup | [`references/review-merge-release.md`](references/review-merge-release.md) |
| Secrets, hooks, revert/reset, reflog, force push, emergency recovery | [`references/safety-and-recovery.md`](references/safety-and-recovery.md) |

## Official links

- Conventional Commits 1.0.0: <https://www.conventionalcommits.org/en/v1.0.0/>
- Git documentation: <https://git-scm.com/docs>
- GitHub pull request templates: <https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests>
- GitHub issue templates: <https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository>
- GitLab merge request templates: <https://docs.gitlab.com/ee/user/project/description_templates.html>
