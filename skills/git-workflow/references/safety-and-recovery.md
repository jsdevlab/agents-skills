# Safety, destructive commands, and recovery

Most Git disasters come from three habits: staging without looking, rewriting shared history, and using a destructive command to "clean up" before understanding the state. Check first, then act.

## Contents

- [Before any destructive command](#before-any-destructive-command)
- [Secrets and generated files](#secrets-and-generated-files)
- [Git configuration](#git-configuration)
- [Hooks and `--no-verify`](#hooks-and---no-verify)
- [Revert versus reset](#revert-versus-reset)
- [Amend and force push](#amend-and-force-push)
- [Recover lost commits with reflog](#recover-lost-commits-with-reflog)
- [Undo common mistakes](#undo-common-mistakes)
- [Detached HEAD](#detached-head)
- [Stash](#stash)
- [Large files and generated artifacts](#large-files-and-generated-artifacts)
- [Emergency stop](#emergency-stop)

## Before any destructive command

Run and read:

```bash
git status
git branch --show-current
git log --oneline --decorate -10
git stash list
```

Destructive commands include:

- `git reset --hard`
- `git clean -fd`
- `git checkout -- <path>`
- `git restore <path>` without `--staged`
- `git branch -D`
- `git push --force`
- `git rebase` on a shared branch
- `git filter-repo` or history rewriting

Do not run them without explicit user approval and a recovery plan. If there is uncommitted work, stash or commit it to a temporary branch first.

## Secrets and generated files

Never stage or commit:

- `.env`, `.env.*`, `*.env`
- `credentials.json`, `secrets.yaml`, service-account keys
- Private keys: `*.pem`, `*.key`, `id_rsa`, `id_ed25519`
- Access tokens, API keys, cookies
- Database dumps with production data
- Build output: `dist/`, `build/`, `target/`, `coverage/`, `node_modules/`
- Large binaries and archives
- IDE state: `.idea/`, `.vscode/` (unless the repository intentionally tracks it)

Checks:

```bash
git diff --staged --name-only
git diff --staged
git ls-files --others --exclude-standard
```

- If a secret is staged, unstage it before committing: `git restore --staged <path>`.
- If a secret was committed, rotate it immediately; removing the commit is not enough because it may be cached or cloned.
- Use `.gitignore` for generated files; do not commit "just this once".
- Use a secrets scanner when the repository provides one.

## Git configuration

- Do not change Git configuration (`user.name`, `user.email`, `commit.template`, `core.hooksPath`, aliases, or global defaults) unless the user explicitly asks.
- Do not disable hooks or signing through configuration to make a commit succeed.
- Repository-specific settings belong in the repository's documented setup, not in a hidden local change.
- If a configuration value blocks the workflow, report it and ask before changing it.
- If commit signing is required and fails, stop and ask the user to fix the signing setup; never bypass it with `--no-gpg-sign` or by disabling `commit.gpgsign`.

## Hooks and `--no-verify`

- Do not use `git commit --no-verify` or `git push --no-verify` unless the user explicitly tells you to.
- If a hook fails, read the output, fix the cause, stage the fix, and run the same command again.
- Do not amend the previous commit to hide a hook failure; that changes history and may skip the check.
- Hooks may live in `.git/hooks`, `.husky/`, `lefthook.yml`, or the Git configuration. Inspect them before bypassing.
- If a hook is broken and blocks all work, report it and ask before disabling it.

## Revert versus reset

| Situation | Use | Why |
| --- | --- | --- |
| The commit is already pushed or shared | `git revert <sha>` | Creates a new commit; does not rewrite history |
| The commit is local and unpushed | `git reset --soft HEAD~1` or `git reset --mixed HEAD~1` | Removes the commit while keeping changes |
| The commit is local, unpushed, and the changes should be discarded | `git reset --hard HEAD~1` | Destructive; require explicit approval |
| A file change should be discarded | `git restore <path>` | Destructive for that file; confirm first |
| A file should be unstaged only | `git restore --staged <path>` | Keeps the working-tree change |

Never use `git reset` on a public branch. Use `git revert` and open a follow-up PR.

## Amend and force push

Amend only when:

- The commit is yours.
- The branch is not shared.
- The commit has not been reviewed as the final version.

```bash
git add -- path/to/forgotten-file
git commit --amend --no-edit
```

After amending a pushed branch:

```bash
git push --force-with-lease origin <branch>
```

- Use `--force-with-lease`, not `--force`.
- Never force push the default or a protected branch.
- Ask before force pushing a branch that others may have fetched.
- If the repository disables force pushes, create a new branch and a new PR instead.

## Recover lost commits with reflog

`git reflog` records where `HEAD` and branches pointed. It is the first tool after an accidental reset, rebase, or branch deletion.

```bash
git reflog --date=iso
git show <sha>
git switch -c recovery/<description> <sha>
```

- Find the commit before the mistake.
- Create a recovery branch from it; do not reset the default branch.
- Inspect the recovered commit and tests before merging it.
- Reflog entries expire; recover promptly.

## Undo common mistakes

### Wrong commit message, not pushed

```bash
git commit --amend -m "fix(auth): resolve login redirect loop"
```

### Wrong files in the last commit, not pushed

```bash
git restore --staged path/to/unrelated
git commit --amend --no-edit
```

### Committed to the wrong branch, not pushed

```bash
git switch <correct-branch>
git cherry-pick <sha>
git switch <wrong-branch>
git reset --hard HEAD~1
```

The `reset --hard` is destructive; confirm there are no other changes on the wrong branch.

### Committed a secret

1. Stop and rotate the secret.
2. Remove it from the working tree and stage the removal.
3. If the commit is local and unpushed, amend or reset.
4. If the commit is pushed, use `git revert` and rotate the secret; history rewriting may still be required by the security team.
5. Follow the repository's incident process.

### Deleted a branch

```bash
git reflog
git switch -c <branch> <sha>
```

### Bad merge or rebase

```bash
git merge --abort
git rebase --abort
git cherry-pick --abort
```

If the operation already completed, use `git reflog` to find the pre-operation commit.

## Detached HEAD

`git branch --show-current` is empty in detached `HEAD`. Commits made there are not on a branch and can be lost.

- To keep the work: `git switch -c <type>/<name>`.
- To discard it: `git switch <branch>` after confirming there is nothing to keep.
- Never commit a release or a fix in detached `HEAD` and leave it there.

## Stash

```bash
git stash push -m "wip: auth redirect investigation"
git stash list
git stash show -p stash@{0}
git stash pop
git stash drop stash@{0}
```

- Stash is temporary storage, not a backup. Do not leave work in the stash for days.
- `git stash pop` can conflict; resolve it like any other conflict.
- `git stash drop` is destructive; confirm the stash is no longer needed.

## Large files and generated artifacts

- Use Git LFS only when the repository already uses it or the user asks.
- Do not commit build output, vendored dependencies, or generated lockfiles that the repository ignores.
- If a large file was committed, removing it from the latest commit is not enough; the object remains in history. Use the repository's approved history-rewrite process and coordinate with the team.

## Emergency stop

If you are unsure:

1. Stop running commands.
2. Run `git status`, `git branch --show-current`, and `git log --oneline -5`.
3. Do not reset, clean, force push, or rebase.
4. Report the state and ask for guidance.

A pause is cheap; a force push to the default branch is not.
