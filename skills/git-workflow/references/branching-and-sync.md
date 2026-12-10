# Branching, syncing, and conflict resolution

The default branch is always deployable and protected. All work happens on a short-lived branch, even in a trunk-based team. This reference covers branching strategies, default-branch detection, branch creation, sync strategy, protected branches, and conflict resolution.

## Contents

- [Branching strategies](#branching-strategies)
- [Detect the default branch](#detect-the-default-branch)
- [Create a branch from the updated default](#create-a-branch-from-the-updated-default)
- [Handle a dirty working tree](#handle-a-dirty-working-tree)
- [Branch naming](#branch-naming)
- [Sync an existing branch](#sync-an-existing-branch)
- [Rebase or merge](#rebase-or-merge)
- [Protected branches](#protected-branches)
- [Resolve conflicts](#resolve-conflicts)
- [Fork and upstream workflow](#fork-and-upstream-workflow)
- [Clean up branches](#clean-up-branches)

## Branching strategies

| Strategy | Base branch | Release model | Notes |
| --- | --- | --- | --- |
| GitHub Flow | `main` | Continuous | Default for most repositories; short-lived branches and PRs |
| Trunk-based | `main`/`trunk` | Multiple per day | Very short-lived branches and feature flags; no direct trunk work in this skill |
| GitFlow | `develop`; hotfixes from a release branch | Scheduled | Feature, release, and hotfix branches; follow the repository's documented bases |

Rules:

- Read `CONTRIBUTING.md` and the repository settings before choosing a base branch.
- In GitFlow, features branch from `develop`, release branches from `develop`, and hotfixes from the affected release or default branch.
- In a fork-based repository, push to your fork and open the PR against the upstream default branch.
- The strategy changes the base branch and merge policy, not the ban on developing on the default branch.

In the commands below, `<default-branch>` means the repository's integration branch. For a GitFlow feature, substitute `develop`; for a hotfix, substitute the affected release or default branch.

## Detect the default branch

```bash
git symbolic-ref --short refs/remotes/origin/HEAD
```

- Output `origin/main` or `origin/master`; strip the `origin/` prefix.
- If the command fails, the remote HEAD is not configured locally:

```bash
git remote show origin
git config --get init.defaultBranch
```

- `git remote show origin` prints `HEAD branch: main` but contacts the remote.
- `init.defaultBranch` is only the local default for new repositories; use it as a fallback, not as proof.
- If no remote exists, use the current branch only after confirming it is not a protected integration branch. A local-only repository still must not develop on `main`/`master`.

## Create a branch from the updated default

```bash
git fetch origin
git switch <default-branch>
git pull --ff-only origin <default-branch>
git switch -c <type>/<short-kebab-summary>
```

- `git pull --ff-only` refuses to create a merge commit on the default branch. If it fails, inspect the divergence; do not force it.
- Use `git switch` (Git 2.23+) or `git checkout -b` on older Git.
- Create the branch before the first edit. Do not edit on the default and move the changes later.

## Handle a dirty working tree

If `git status --short` shows changes before branch creation:

- **Changes belong to this task:** `git switch -c <branch>` carries them to the new branch. Commit there.
- **Changes belong to another task:** stash them (`git stash push -m "..."`) or leave them untouched. Do not mix them into this branch.
- **Changes include secrets or generated files:** remove them from the working tree or add them to `.gitignore`; never carry them into a commit.
- **Changes are unknown:** inspect `git diff` and ask before proceeding.

Do not run `git pull` over uncommitted changes on the default branch. Either create the task branch first and rebase after the first commit, or stash the changes, update the default branch, create the branch, and pop the stash.

Never use `git checkout .`, `git reset --hard`, or `git clean -fd` to make the tree clean unless the user explicitly approves losing the changes.

## Branch naming

```text
<type>/<kebab-case-summary>
<type>/<issue-key>-<kebab-case-summary>
```

| Prefix | Use for |
| --- | --- |
| `feat/` | A new feature |
| `fix/` | A bug fix |
| `docs/` | Documentation |
| `style/` | Formatting only |
| `refactor/` | Restructuring without behavior change |
| `perf/` | Performance work |
| `test/` | Test-only work |
| `build/` | Build system or dependencies |
| `ci/` | CI configuration |
| `chore/` | Maintenance |
| `hotfix/` | Urgent production fix; use `fix` as the commit type |

Rules:

- English ASCII, lowercase, hyphens, no spaces.
- Keep the branch name short; it is a label, not a description.
- Include the issue key when the repository uses one: `feat/123-add-sso`.
- Do not use personal names, dates, or `wip` as the branch name.

## Sync an existing branch

Before opening or updating a PR:

```bash
git fetch origin
git log --oneline --decorate --graph --max-count=20 --all
```

Then choose:

- **Your own branch, not shared:** rebase onto the updated default.
- **Shared branch:** merge the default branch into it.
- **Protected or default branch:** never rebase or force push; update it with the repository's merge process.

## Rebase or merge

### Rebase your own branch

```bash
git switch <branch>
git fetch origin
git rebase origin/<default-branch>
```

- Rebase rewrites your commits onto the latest default.
- Use it only when you are the only contributor to the branch and it has not been used as a base by others.
- After a rebase, push with `--force-with-lease`, never plain `--force`, and only after approval if the branch is remote.
- Run tests after the rebase; a clean rebase does not prove correct behavior.

### Merge a shared branch

```bash
git switch <branch>
git fetch origin
git merge origin/<default-branch>
```

- Merge preserves the existing commits and is safe for shared branches.
- Resolve conflicts, stage the resolutions, and complete the merge commit.
- Do not create a merge commit on the default branch from a feature branch by hand; the hosting service performs the merge.

### Never

- Rebase `main`, `master`, `trunk`, or any protected branch.
- Rebase a branch other people have based work on.
- Force push to a protected branch.
- Rewrite history to hide a mistake that is already public; use `git revert`.

## Protected branches

Protected branches typically include `main`, `master`, `trunk`, `develop`, and release branches. They may require:

- Pull requests and approvals.
- Green CI.
- Signed commits.
- Linear history (rebase or squash merges).
- No force pushes and no deletions.

Check the repository settings or `CONTRIBUTING.md`; do not assume. If a push is rejected, do not bypass protection with force. Create a branch and open a PR.

## Resolve conflicts

Start by identifying the state:

```bash
git status
git diff --name-only --diff-filter=U --no-relative
```

Resolve each file:

1. Open the file and find `<<<<<<<`, `=======`, `>>>>>>>`.
2. Choose the correct content, or combine both sides.
3. Remove every conflict marker.
4. Run `git diff --check -- path/to/file` and confirm there is no leftover conflict marker warning.
5. Run the relevant tests.
6. Stage the file: `git add -- path/to/file`.
7. Continue: `git rebase --continue` or `git merge --continue`.

### `--ours` and `--theirs`

The meaning changes with the operation:

- **Merge:** `--ours` is the branch you are on (the target), `--theirs` is the branch being merged in.
- **Rebase:** `--ours` is the upstream/default branch you are rebasing onto, `--theirs` is your commit being replayed.

Do not run `git checkout --ours .` or `git checkout --theirs .` on a whole tree. Inspect each file; a bulk choice silently drops the other side.

### Abort if needed

```bash
git rebase --abort
git merge --abort
git cherry-pick --abort
```

Aborting restores the pre-operation state. Use it when the conflict is too large or you picked the wrong strategy, then ask for guidance.

## Fork and upstream workflow

```bash
git remote add upstream https://github.com/original/repo.git
git fetch upstream
git switch <default-branch>
git merge --ff-only upstream/<default-branch>
git push origin <default-branch>
```

- Keep `origin` as your fork and `upstream` as the canonical repository.
- Never open a PR from `upstream`; push the branch to your fork and open the PR from there.
- Sync your fork's default branch with `--ff-only`; do not rebase it.

## Clean up branches

After merge:

```bash
git switch <default-branch>
git pull --ff-only origin <default-branch>
git branch -d <branch>
git push origin --delete <branch>
git fetch --prune
```

- `git branch -d` refuses to delete an unmerged branch; that is a safety feature. Do not use `-D` until you confirm the work is merged or intentionally discarded.
- Delete remote branches only after the PR is merged.
- Do not delete protected or release branches.
