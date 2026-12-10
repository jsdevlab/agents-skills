# Self-review, review responses, merge, and release

A branch is not ready because it compiles. It is ready when the diff is reviewable, CI is green, the template is complete, and the merge strategy is safe.

## Contents

- [Self-review before requesting review](#self-review-before-requesting-review)
- [Review responses](#review-responses)
- [Review checklist for authors](#review-checklist-for-authors)
- [Review checklist for reviewers](#review-checklist-for-reviewers)
- [Merge strategies](#merge-strategies)
- [Force push rules](#force-push-rules)
- [Branch cleanup](#branch-cleanup)
- [Tags and releases](#tags-and-releases)
- [Hotfixes](#hotfixes)
- [After merge](#after-merge)

## Self-review before requesting review

```bash
git fetch origin
git diff origin/<base-branch>...HEAD
git log --oneline origin/<base-branch>..HEAD
```

`<base-branch>` is the PR target: the default branch for GitHub Flow, `develop` for a GitFlow feature, or the release branch for a hotfix.

- Read the full diff as a reviewer would.
- Remove debug logs, commented-out code, temporary files, and unrelated formatting.
- Confirm each commit is coherent and each message is English Conventional Commits.
- Confirm tests cover the behavior, not only the implementation.
- Confirm the PR description matches the final diff.
- Split the PR if it is too large to review in one sitting.

## Review responses

- Reply in English, even when the user speaks another language.
- Address the point directly: what changed, where, and how it was verified.
- Push a new commit for each review round, or use fixup commits plus autosquash when the branch is yours and not shared.
- Re-run the relevant tests after every change.
- Resolve a thread only after the fix is visible in the PR.
- If you disagree, explain the trade-off with evidence; do not silently ignore the comment.
- Do not force push in the middle of a review unless the repository expects it; new commits are easier to review.
- If you rewrite history, tell the reviewers and use `--force-with-lease`.

## Review checklist for authors

- [ ] The PR solves one problem and has a clear title.
- [ ] The description follows the repository template.
- [ ] Breaking changes are called out with migration steps.
- [ ] Tests cover the new behavior and the failure path.
- [ ] Lint, type checks, and the relevant test suites pass.
- [ ] No secrets, generated files, or unrelated changes are included.
- [ ] Documentation and changelog are updated when the repository requires it.
- [ ] The diff is small enough to review.
- [ ] Commit messages are English Conventional Commits.
- [ ] The branch is synced with the default branch.

## Review checklist for reviewers

- [ ] The change solves the stated problem.
- [ ] Edge cases and failure paths are handled.
- [ ] The code is readable and consistent with the repository.
- [ ] Tests are meaningful and would fail without the change.
- [ ] Security, privacy, and data-handling concerns are addressed.
- [ ] The PR follows the template and links the right issue.
- [ ] The commit history is understandable.
- [ ] CI is green.

Review comments are English. Be specific and actionable; avoid personal remarks.

## Merge strategies

Use the repository's configured strategy:

| Strategy | History | Use when |
| --- | --- | --- |
| Merge commit | Preserves branch commits and adds a merge commit | The repository values exact history or the branch is shared |
| Squash merge | One commit per PR on the target branch | The branch has many small/WIP commits or the repository requires linear history |
| Rebase merge | Replays each commit linearly | Commits are already clean and the repository requires linear history |

Rules:

- Do not merge with red CI, missing approvals, or unresolved blocking comments.
- Do not merge your own PR when the repository requires another reviewer.
- Do not use a merge strategy the repository forbids.
- Do not rewrite the default branch to make the merge work.
- If the merge queue is enabled, add the PR to the queue instead of merging directly.
- After a squash merge, the branch commits are not on the target branch; do not reuse the branch.

## Force push rules

- Never force push `main`, `master`, `trunk`, `develop`, a release branch, or any protected branch.
- Force push only your own feature branch.
- Use `--force-with-lease`, never plain `--force`.
- Ask for explicit approval before force pushing a branch that others may have fetched.
- After a force push, tell reviewers what changed and link the new commit range.
- If the repository disables force pushes entirely, use merge commits or a new branch instead.

## Branch cleanup

```bash
git switch <default-branch>
git pull --ff-only origin <default-branch>
git branch -d <branch>
git push origin --delete <branch>
git fetch --prune
```

- Delete after the PR is merged.
- `git branch -d` refuses unmerged work; investigate before using `-D`.
- Do not delete release or protected branches.
- Prune remote-tracking references regularly.

## Tags and releases

Only create tags or releases when the user asks and the repository uses them.

```bash
git tag -a v1.2.0 -m "Release v1.2.0"
git push origin v1.2.0
```

- Use semantic versioning when the repository follows it: `MAJOR.MINOR.PATCH`.
- Annotated tags are the default for releases.
- Do not move or delete a published tag; publish a new patch release instead.
- Generate release notes from Conventional Commits or the repository's release tool.
- For Rust release PRs and changelogs, use the `release-plz` skill. For npm package versioning and publishing, use the `changesets` skill.

## Hotfixes

```bash
git fetch origin
git switch -c hotfix/<short-summary> origin/<default-branch>
```

- Branch from the default branch or the release branch the repository uses for hotfixes.
- Keep the fix minimal; do not include refactors.
- Add a regression test.
- Open the PR with the same template and request urgent review.
- Merge through the normal protected-branch process; do not bypass checks.
- Backport to affected release branches when the repository requires it.
- Tag a patch release after merge.

## After merge

- Confirm the base branch CI is green.
- Confirm the issue is closed or updated.
- Delete the branch locally and remotely.
- Update the changelog or release notes when the repository requires it.
- Monitor the deployment or canary when the change is risky.
- If a regression appears, revert with `git revert` and open a follow-up PR; do not rewrite public history.
