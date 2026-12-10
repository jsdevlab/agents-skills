# Conventional Commits, staging, and English-only messages

Every commit in a shared repository must be readable on its own and must follow Conventional Commits 1.0.0. This reference covers the grammar, staging discipline, splitting, English-only rules, and the checks to run before committing.

## Contents

- [Message grammar](#message-grammar)
- [Types and scopes](#types-and-scopes)
- [Subject, body, and footers](#subject-body-and-footers)
- [Breaking changes](#breaking-changes)
- [Revert commits](#revert-commits)
- [Staging one logical change](#staging-one-logical-change)
- [In-progress operations](#in-progress-operations)
- [Splitting a mixed working tree](#splitting-a-mixed-working-tree)
- [English-only policy](#english-only-policy)
- [Commitlint and templates](#commitlint-and-templates)
- [Checks before and after committing](#checks-before-and-after-committing)

## Message grammar

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- The type is required and lowercase.
- The scope is optional and goes in parentheses: `fix(api): ...`.
- The summary follows the colon and one space.
- A `!` before the colon marks a breaking change: `feat(api)!: ...`.
- The body and footers are separated from the summary and from each other by one blank line.

## Types and scopes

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

- Use the repository's type list when it documents one.
- Scope names should be stable and meaningful: a package, module, service, or area. Avoid temporary scopes such as `misc` or `stuff`.
- Do not invent a type to avoid a breaking-change footer.

## Subject, body, and footers

### Subject

- Imperative mood: `add`, `fix`, `remove`, `rename`, not `added`, `fixes`, `removing`.
- English only.
- At most 72 characters for the whole first line when the repository has no stricter limit.
- No trailing period.
- Lowercase the first word unless it is a proper noun or identifier: `fix(api): handle GitHub OAuth callback`.
- One sentence; put details in the body.

### Body

- Explain why the change is needed, what behavior changes, and any trade-off.
- Use English paragraphs, wrapped at 72 characters.
- Do not narrate every edited file; the diff already shows that.
- Reference issue context and prior attempts when useful.

### Footers

Write each footer as a Git trailer: `Token: value` or `Token #value`.

```text
Refs: #456
Closes: #123
Reviewed-by: Alice <alice@example.com>
BREAKING CHANGE: Clients must use the v2 endpoint.
```

- `Token: value` is the form Git recognizes as a trailer.
- GitHub also recognizes `Closes #123` in a PR body.
- Use `Refs:` for related work and `Closes:` only when the commit or PR should close the issue.
- Do not put multiple unrelated tokens on one line.

## Breaking changes

A breaking change uses both signals:

```text
feat(api)!: remove the v1 endpoints

The v1 endpoints are no longer served. Clients must migrate to v2.

BREAKING CHANGE: Replace `/v1/*` calls with `/v2/*` and update the response schema.
```

Rules:

- Put `!` before the colon.
- Use the uppercase token `BREAKING CHANGE:` or `BREAKING-CHANGE:`.
- Explain the migration path in the footer, not only in the body.
- A breaking change may be `feat` or `fix` depending on intent; the `!` and footer carry the compatibility signal.

## Revert commits

Use `git revert` for a commit that is already public. The generated subject starts with `revert:`; keep it and explain why in the body.

```text
revert: revert "feat(auth): add SSO login"

This reverts commit 1a2b3c4d because the identity provider rejects the
callback in production.

Refs: #321
```

Do not use `git reset` to remove a public commit; it rewrites shared history.

## Staging one logical change

```bash
git status --short
git diff
git diff --staged
git add -- path/to/file1 path/to/file2
git diff --staged --name-only
```

- Stage explicit paths, not the whole working tree.
- Avoid `git commit -a`; it stages every tracked change without review.
- If the index already contains unrelated files, unstage them:

```bash
git reset -q -- path/to/unrelated1 path/to/unrelated2
```

- Do not use `git add -p` or `git add -i` in an agent workflow; they wait for interactive input.
- Quote globs so the shell does not expand them before Git sees them:

```bash
git add -- '*.test.*'
git add -- 'src/components/'
```

- Check for secrets before committing:

```bash
git diff --staged --name-only
git diff --staged
```

Stop if the staged set contains `.env`, `credentials.json`, private keys, tokens, or generated build output.

## In-progress operations

Check for an operation before changing the index:

```bash
git rev-parse -q --verify --symbolic-full-name MERGE_HEAD
git rev-parse -q --verify --symbolic-full-name CHERRY_PICK_HEAD
git rev-parse -q --verify --symbolic-full-name REVERT_HEAD
git diff --name-only --diff-filter=U --no-relative
git status --long
```

- A `rev-parse` command prints a ref name when its operation is in progress and exits 1 when it is not.
- `git diff --diff-filter=U` lists unmerged files, including conflicts from `git stash pop`.
- If an operation is in progress, do not unstage files and do not split the commit. The index holds the state of the operation; unstaging can drop the other side or remove a conflict entry.
- For `MERGE_HEAD`, finish with `git commit --no-edit`. For `CHERRY_PICK_HEAD` or `REVERT_HEAD`, use `git cherry-pick --continue` or `git revert --continue`; both keep the prepared message. Do not pass a new `-m` message or `--cleanup`.
- If `git status --long` reports a rebase, am session, cherry-pick, or revert in progress, stop and ask before continuing.
- For an unmerged file, resolve the markers, run `git diff --check -- path` and the relevant tests, stage only that file, and run `git rebase --continue`, `git merge --continue`, or `git cherry-pick --continue`.
- Do not use `git add --resolved` or bulk-stage unmerged files unless the repository and Git version explicitly support it; a blind stage can accept unresolved markers.

## Splitting a mixed working tree

When one working tree contains several unrelated changes:

1. List the files and group them by intent.
2. Unstage everything.
3. Stage and commit one group at a time.
4. Run the relevant tests after each commit when feasible.

```bash
git reset -q
git add -- src/api/handler.ts src/api/handler.test.ts
git commit -m "fix(api): handle null user response"
git add -- README.md
git commit -m "docs(readme): document the null-response behavior"
git add -- package.json package-lock.json
git commit -m "build(deps): bump the HTTP client"
```

- Do not split by file count alone; split by behavior and intent.
- A commit that cannot be described without "and" usually contains more than one change.
- Keep test changes with the behavior they cover unless the repository requires separate test commits.

## English-only policy

All commit-related text is English:

- Commit subject and body.
- Footer values.
- PR titles and descriptions.
- Issue titles and bodies.
- Review comments and replies.
- Comments in PR/issue threads.
- Release notes and changelog entries generated from commits.

Examples:

```text
# BAD: non-English subject
fix(auth): 修复登录跳转

# GOOD
fix(auth): resolve login redirect loop
```

```text
# BAD: mixed-language body
This change 修复了 redirect loop，并补充 tests。

# GOOD
This change resolves the redirect loop by preserving the original
return path in the session cookie. It also adds a regression test.
```

- Translate prose; keep code identifiers, paths, and quoted errors unchanged.
- If the user speaks Chinese, explain the workflow in Chinese in the conversation, but write the Git artifact in English.
- Do not put Chinese in a commit trailer, PR checklist, or review reply.

## Commitlint and templates

If the repository has commitlint, follow it:

```bash
git ls-files 'commitlint.config.*' '.commitlintrc*' 'package.json'
```

A typical `commitlint.config.js`:

```js
export default {
  extends: ["@commitlint/config-conventional"],
  rules: {
    "header-max-length": [2, "always", 72],
    "subject-case": [2, "always", ["sentence-case", "lower-case"]],
  },
};
```

- Run `npx commitlint --from <base> --to HEAD` when the repository provides it.
- If a `.gitmessage` template exists, read it before writing the message.
- Repository rules win over defaults, but the message remains English and Conventional Commits-shaped.

## Checks before and after committing

Before:

```bash
git status --short
git diff --staged --name-only
git diff --staged
```

After:

```bash
git log -1 --stat --first-parent
git status --short
```

- Confirm the commit contains only the intended files.
- Confirm the summary is English, imperative, and at most 72 characters.
- Confirm the body and footers are separated by blank lines.
- Confirm no secret or generated file slipped into the commit.
- If a hook fails, fix the cause and run the same commit again. Do not use `--no-verify`.
