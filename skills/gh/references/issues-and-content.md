# Issues, comments, attachments, and discussions

Use `gh` for the GitHub-side issue lifecycle. Read the repository template before writing, and write every issue, comment, and review in English.

## Contents

- [Find issue templates](#find-issue-templates)
- [Create an issue](#create-an-issue)
- [Read and list issues](#read-and-list-issues)
- [Comment and close](#comment-and-close)
- [Attachments](#attachments)
- [Linked branches](#linked-branches)
- [Discussions](#discussions)
- [Issue artifacts](#issue-artifacts)
- [Language and privacy](#language-and-privacy)

## Find issue templates

Templates are not limited to `.github/ISSUE_TEMPLATE/`. Search the repository:

```bash
git ls-files --cached --others --exclude-standard | grep -iE 'issue.*template|template.*issue'
git ls-files --cached --others --exclude-standard -- '.github/workflows/*'
git grep -n -iE 'issue_template|bug_report|feature_request|template' -- .github/workflows CONTRIBUTING.md docs 2>/dev/null
```

On PowerShell, replace the `grep` pipe with `Select-String -Pattern '...'` and `2>/dev/null` with `2>$null`.

- Read the matching file completely.
- Preserve headings, required fields, checklists, labels, and template comments.
- Fill every required input in English.
- Use `N/A` with a reason when a field truly does not apply.
- Do not delete sections to make the issue shorter.

## Create an issue

```bash
gh issue create \
  --title "bug: login redirects to / after SSO" \
  --body-file issue-body.md \
  --label bug \
  --assignee "@me"
```

Useful flags:

- `--label bug --label "help wanted"` or `--label bug,help wanted`.
- `--assignee "@me"` or a login. Quote `@me` in PowerShell.
- `--milestone`, `--project`.
- `--type Bug` (issue types; newer GitHub/GHES).
- `--parent 100` to create a sub-issue.
- `--blocked-by 200,201` / `--blocking 300`.
- `--attach image.png` for screenshots.
- `--template "Bug Report"` for a canonical issue template; for a custom path, read the file and use `--body-file`.

Do not rely on the interactive editor. `gh` fails fast without a TTY when title or body is missing.

## Read and list issues

```bash
gh issue list --state open --limit 50
gh issue list --state open --limit 50 --json number,title,state,labels,assignees,createdAt,updatedAt
gh issue list --search "is:open label:bug" --limit 50
gh issue view 123
gh issue view 123 --json number,title,body,state,labels,assignees,comments,createdAt,updatedAt
```

- `-L/--limit` is required for completeness; the default is usually 30.
- Use `--json` + `--jq` for structured data.
- `gh issue view --json comments` includes issue-level comments.
- For cross-repository search, use `gh search issues` with bare qualifiers.

## Comment and close

```bash
gh issue comment 123 --body-file comment.md
gh issue edit 123 --title "bug: login redirects to /" --body-file issue-body.md
gh issue close 123 --reason completed
gh issue close 123 --reason "not planned"
gh issue reopen 123
```

- Comments are English and specific.
- Do not close an issue unless the fix is merged, the user asks, or the issue is explicitly not planned.
- Do not comment on someone else's issue without permission.
- Use `gh issue develop 123 --checkout` to create a linked branch when the repository uses that convention.

## Attachments

`--attach <path>` works on `gh issue create`, `gh issue edit`, `gh issue comment`, `gh pr create`, `gh pr edit`, `gh pr comment`, and issue artifacts.

```bash
gh issue comment 123 --body-file comment.md \
  --attach ./before.png --attach './after.png#The fixed redirect'
```

- Repeat `--attach` for multiple files; the limit is 50 per invocation.
- Supported: `png`, `jpg`, `jpeg`, `gif`, `webp`, `svg`, `mp4`, `mov`, `webm`.
- For an image, append `#alt text`; quote the value so `#` is not treated as a comment.
- If the body references an attached path, `gh` rewrites that Markdown reference to the uploaded URL.
- Attachments require write access; GitHub Enterprise Server is unsupported for some attachment flows.
- Do not attach secrets, customer data, or internal logs without redaction.

## Linked branches

```bash
gh issue develop 123 --checkout
gh issue develop 123 --checkout --worktree ../issue-123
gh issue develop 123 --list
```

- This creates a branch linked to the issue and checks it out.
- Use it when the repository uses linked branches; otherwise create a branch following `git-workflow`.
- `--worktree` requires `--checkout` and cannot be combined with `--list`.

## Discussions

`gh discussion` is a preview command set; check the installed version.

```bash
gh discussion list --limit 20
gh discussion view 12 --comments
gh discussion create --title "..." --body-file body.md --category "General"
gh discussion comment 12 --body-file reply.md
```

- `list` and `view` support `--json`, `--jq`, and `--template`.
- `create` requires a title, body, and category in non-interactive use.
- Comments and replies are English.
- Do not create discussions on someone else's repository without permission.

## Issue artifacts

`gh issue artifact` is a preview command set for Markdown documents, HTML documents, and links attached to an issue. It is not GitHub Actions artifacts; use `gh run download` for those.

```bash
gh issue artifact list 123
gh issue artifact view 123 1 --json name,number,type,body
gh issue artifact create 123 plan.md
gh issue artifact download 123 --dir artifacts/
```

- Check `gh issue artifact --help` for the installed version.
- Artifact URLs select their own repository and must point to the same issue in one command.
- `--json`/`--jq`/`--template` are available on `list` and `view` only.

## Language and privacy

- Issue titles, bodies, comments, and review replies are English.
- Translate the user's Chinese explanation into English for the GitHub artifact; keep code identifiers and quoted errors unchanged.
- Do not paste tokens, passwords, private keys, customer data, or unredacted logs.
- Do not include internal URLs or screenshots with sensitive information.
- Follow the repository's issue template; do not invent a new format.
