# Pull requests, issues, templates, and English-only comments

A PR or issue is a communication artifact, not an afterthought. Read the repository template first, preserve its structure, and write every field in English.

## Contents

- [Discover templates](#discover-templates)
- [PR title and body](#pr-title-and-body)
- [Default PR body when no template exists](#default-pr-body-when-no-template-exists)
- [Issue titles and bodies](#issue-titles-and-bodies)
- [Template compliance rules](#template-compliance-rules)
- [Comments and review replies](#comments-and-review-replies)
- [Linking issues](#linking-issues)
- [Draft PRs and stacked work](#draft-prs-and-stacked-work)
- [GitHub CLI](#github-cli)
- [Examples](#examples)

## Discover templates

Start with the canonical locations, but do not stop there. Repositories may store templates in `.github/workflows/`, `docs/`, `templates/`, or any nested folder, and a workflow or `CONTRIBUTING.md` may point to the real file.

GitHub auto-discovery:

```text
.github/pull_request_template.md
.github/PULL_REQUEST_TEMPLATE.md
.github/PULL_REQUEST_TEMPLATE/*.md
.github/ISSUE_TEMPLATE/*.yml
.github/ISSUE_TEMPLATE/*.yaml
.github/ISSUE_TEMPLATE/*.md
.github/ISSUE_TEMPLATE/config.yml
```

GitLab auto-discovery:

```text
.gitlab/merge_request_templates/*.md
.gitlab/issue_templates/*.md
```

Repository-wide search:

```bash
# Any filename that looks like a PR, MR, or issue template.
git ls-files --cached --others --exclude-standard | grep -iE '(pull|merge)[-_]?request.*template|issue.*template|template.*(pull|merge|issue)|pr[-_]?template'

# Everything under .github/workflows, including nested folders.
git ls-files --cached --others --exclude-standard -- '.github/workflows/*'

# Templates referenced by workflows or contributor docs.
git grep -n -iE 'template|pull_request_template|issue_template|body-path' -- .github/workflows
git grep -n -iE 'template|pull request|merge request|issue' -- CONTRIBUTING.md AGENTS.md CLAUDE.md docs 2>/dev/null
```

PowerShell equivalents:

```powershell
git ls-files --cached --others --exclude-standard | Select-String -Pattern '(pull|merge)[-_]?request.*template|issue.*template|template.*(pull|merge|issue)|pr[-_]?template'
git ls-files --cached --others --exclude-standard -- '.github/workflows/*'
git grep -n -iE 'template|pull_request_template|issue_template|body-path' -- .github/workflows
```

Omit paths that do not exist; a failed pathspec does not mean there is no template. On PowerShell, replace `2>/dev/null` with `2>$null`. Search the working tree with the agent's file search if the repository may keep an untracked template.

Other common sources:

```text
CONTRIBUTING.md
AGENTS.md
CLAUDE.md
docs/contributing/*
.github/workflows/*
templates/*
```

Read the selected template in full before writing. If several PR templates exist, choose the one that matches the change; GitHub also supports `?template=<file>` in the compare URL to preselect one. Do not merge templates or invent a new one.

If the search finds a template under `.github/workflows/` or a nested directory, treat it as authoritative when the repository's workflow or contributor docs reference it. Do not fall back to the canonical GitHub path just because it is the default.

## PR title and body

### Title

Use Conventional Commits, English, and the same type/scope as the main commit:

```text
feat(auth): add SSO login for enterprise users
fix(api): handle null user response
docs(readme): update the install section
```

- At most 72 characters when the repository has no stricter rule.
- Imperative mood, no trailing period.
- If the PR contains multiple commits, choose the type of the dominant change; do not use `misc` or `update`.

### Body

- Preserve every heading, checkbox, and comment from the template.
- Fill the fields with concrete facts: what changed, why, how it was tested, and the risk.
- Use English only.
- Keep the template's heading language if it is not English; translate only the content you add.
- Do not delete sections that do not apply; write `N/A` and a one-line reason.
- Check a box only when the action is complete.
- Include screenshots or recordings for UI changes when the template asks.
- Include migration or rollback notes for risky changes.

## Default PR body when no template exists

```markdown
## What

Describe the change in one or two sentences.

## Why

Explain the problem and the motivation. Link the issue.

## How

Summarize the key implementation decisions and trade-offs.

## Testing

- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual verification

## Risk and rollback

Describe the blast radius and how to revert the change.

## Related issues

Closes #123
```

Adapt the sections to the repository; do not add empty headings.

## Issue titles and bodies

- Title: concise, specific, English. Bug reports often use `bug: <symptom>` or the repository's requested prefix; feature requests use `feat: <capability>` only if the template asks for it.
- Body: follow the issue form fields exactly.
- Bug reports include:
  - Steps to reproduce.
  - Expected behavior.
  - Actual behavior.
  - Versions and platform.
  - Relevant logs, stack traces, or screenshots with secrets removed.
  - A minimal reproduction when possible.
- Feature requests include:
  - Problem and affected users.
  - Proposed behavior.
  - Alternatives considered.
  - Scope and non-goals.
- Do not paste credentials, tokens, private URLs, or customer data into an issue.

## Template compliance rules

1. Read the template file, not a remembered version of it.
2. Preserve headings, ordering, comments, checklists, and required fields.
3. Fill every required field. If a field truly does not apply, write `N/A` with a reason.
4. Do not delete sections to make the PR look shorter.
5. Do not check boxes for work that was not done.
6. Keep labels, assignees, and issue-form choices that the template or `config.yml` defines.
7. Use English for all added content, including comments and review replies.
8. If the template has a "Testing" or "Verification" section, include the exact commands run and their results.
9. If the template asks for a breaking-change note, include the migration path.
10. If the template asks for a linked issue, use the closing keyword only when the PR should close it.

## Comments and review replies

All PR and issue comments are English:

- Top-level comments.
- Inline review comments.
- Replies to reviewers.
- Thread resolutions and summaries.
- Commit comments.

A useful reply states:

- What was changed.
- Where it was changed (file or commit).
- How it was verified (test command or manual check).
- Any follow-up that remains.

Examples:

```text
Fixed in 3f2a1c9. The handler now returns 400 for a null body and the
regression test is in tests/api/handler.test.ts.

Verified with `npm test -- handler.test.ts`.
```

```text
I kept the retry at three attempts because the upstream documents a
transient 503 window. I added a test for the fourth attempt returning
the original error. See commit 8b7d2e1.
```

- Reply to the reviewer's point, not to the person.
- Do not resolve a thread until the fix is pushed and verified.
- Do not edit or resolve someone else's comment without permission.
- Do not use emoji-only replies.
- Do not write Chinese in the PR or issue thread, even if the conversation with the user is Chinese.

## Linking issues

- In a PR body, use `Closes #123`, `Fixes #123`, or `Resolves #123` when merging should close the issue.
- Use `Refs #123` or `Related to #123` when the issue should stay open.
- In a commit footer, use `Closes: #123` or `Refs: #123` (trailer form).
- Do not claim to close an issue that the PR only partially addresses.
- Link the issue in the body, not only in the title.

## Draft PRs and stacked work

- Open a draft PR when the branch is not ready for review; mark it ready only when CI is green and the description is complete.
- For stacked PRs, state the base branch and the dependency order in the body.
- Do not open a PR against the base branch from a branch that still contains unrelated work.
- If the PR grows beyond a reviewable size, split it and link the follow-up PRs.

## GitHub CLI

When the remote is GitHub, prefer `gh` over `git` or the web UI for PR and issue operations. It avoids hand-editing long bodies and preserves template formatting when you use a body file.

```bash
gh pr create --base <base-branch> --head <branch> \
  --title "feat(auth): add SSO login" \
  --body-file pr-body.md --draft

gh pr edit <number> --body-file pr-body.md
gh pr comment <number> --body-file review-reply.md
gh issue create --title "bug: login redirects to /" --body-file issue-body.md
```

- Write the title and body file in English.
- `--base` is the integration branch, not always `main`: use `develop` for a GitFlow feature.
- For a fork, pass the owner with the branch: `--head <owner>:<branch>`.
- Read the template before composing the body file.
- Use `--draft` until CI is green and the description is complete.
- Do not use `gh pr merge` when the repository requires a merge queue, approvals, or a specific merge strategy.
- Do not edit someone else's PR or issue without explicit permission.

## Examples

### PR body with a template

Template:

```markdown
## Summary

## Changes

## Testing

- [ ] Unit tests
- [ ] Integration tests

## Checklist

- [ ] I ran the linter
- [ ] I updated the docs
```

Filled:

```markdown
## Summary

Add SSO login for enterprise users through the OIDC provider.

## Changes

- Add the OIDC callback handler.
- Map provider groups to the `admin` and `member` roles.
- Document the new environment variables.

## Testing

- [x] Unit tests
- [x] Integration tests

## Checklist

- [x] I ran the linter
- [x] I updated the docs

Closes #123
```

### Issue body for a bug form

````markdown
### Describe the bug

Login redirects to `/` instead of the original page after SSO.

### Steps to reproduce

1. Open `/settings/profile` while signed out.
2. Sign in with the SSO provider.
3. Observe the redirect target.

### Expected behavior

The user returns to `/settings/profile`.

### Actual behavior

The user lands on `/`.

### Versions

- App: 2.4.1
- Browser: Firefox 141
- OS: macOS 15

### Logs

```text
redirect_uri=/ but return_to=/settings/profile
```
````

### Review reply

```text
Updated the error path in 7c1d2a4: invalid tokens now return 401 instead
of 500. Added `tests/auth/token.test.ts` and ran `npm test -- token.test.ts`.
```
