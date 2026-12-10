# Structured output, pagination, search, and `gh api`

Agents should consume `gh` output as data, not as human-formatted columns. Use `--json` and `--jq` first; fall back to `gh api` only when the typed commands do not expose what you need.

## Contents

- [JSON fields and filters](#json-fields-and-filters)
- [Result limits and pagination](#result-limits-and-pagination)
- [Repository targeting](#repository-targeting)
- [Search versus list](#search-versus-list)
- [gh api basics](#gh-api-basics)
- [GraphQL](#graphql)
- [Rate limits and errors](#rate-limits-and-errors)
- [Review-thread comments](#review-thread-comments)

## JSON fields and filters

```bash
gh pr view 123 --json title,state,mergeable
gh pr view 123 --json title,state --jq '.state'
gh pr list --json number,title --jq '.[] | "\(.number) \(.title)"'
gh issue list --json number,title --template '{{range .}}{{.number}} {{.title}}{{"\n"}}{{end}}'
```

- Add `--json field1,field2`.
- Run `--json` with no field list to print the available fields, then choose.
- Use `--jq` for filtering; do not pipe to system `jq` when `gh` can do it.
- `--template`/`-T` uses a Go template and is also a body-template flag on some commands (`gh pr create`, `gh issue create`); check the context.
- On `gh issue view` and `gh pr view`, put `comments` inside `--json`; `--comments` is for human-readable output.

## Result limits and pagination

- `gh issue list`, `gh pr list`, and `gh search ...` default to about 30 results. Pass `-L N` (`--limit N`) when more may exist.
- `gh pr list` and `gh issue list` do not expose an aggregate `totalCount` through `--json`; use GraphQL if you need a true total.
- For raw API, use `gh api --paginate <path>`.
- Combine `--paginate` with `--slurp` to receive one outer JSON array.
- `--jq` applies to the stream; with `--slurp`, filter the array.

```bash
gh api repos/{owner}/{repo}/issues --paginate --slurp --jq 'map(.number)'
gh api repos/{owner}/{repo}/pulls/123/comments --paginate --jq '.[].body'
```

## Repository targeting

- `gh` infers the repository from the current directory's git remotes.
- Pass `-R OWNER/REPO` or `--repo OWNER/REPO` to target another repository.
- For GHES, use `-R HOST/OWNER/REPO`.
- `GH_REPO=OWNER/REPO` sets the default for the process.
- If multiple remotes or a fork make inference ambiguous, run `gh repo set-default OWNER/REPO`.

## Search versus list

`gh search` is cross-repository and uses GitHub's search index:

```bash
gh search issues --repo OWNER/REPO is:open label:bug --limit 50
gh search prs --repo OWNER/REPO is:open review:required --limit 50
gh search code "handleLogin" --repo OWNER/REPO
gh search commits --repo OWNER/REPO "fix auth"
```

- Pass each qualifier as its own bare token: `repo:cli/cli is:open author:monalisa`.
- Quote only multi-word free text: `gh search issues "broken feature"`.
- `gh issue list --search "..."` and `gh pr list --search "..."` take one quoted query and are scoped to one repository.
- Bots author as GitHub Apps: use `--app dependabot` or `--author "dependabot[bot]"`.
- `gh search issues` may support `--search-type lexical|semantic|hybrid` on github.com/GHEC; check the installed version.

## gh api basics

```bash
gh api repos/{owner}/{repo}
gh api repos/{owner}/{repo}/issues --method GET -f state=open -f per_page=100
gh api repos/{owner}/{repo}/issues -F title="bug: ..." -F body=@issue-body.md
gh api repos/{owner}/{repo}/issues --input issue.json
gh api repos/{owner}/{repo}/pulls/123/comments --paginate
```

- `{owner}`, `{repo}`, and `{branch}` are replaced from the current repository or `GH_REPO`.
- On PowerShell, quote endpoints containing `{...}`.
- `-f/--raw-field key=value` adds a string parameter.
- `-F/--field key=value` converts `true`, `false`, `null`, and integers; supports `@file` and `-`.
- Adding fields switches the method to `POST`; use `--method GET` for query parameters.
- `--input file` sends a raw JSON body; `-` reads stdin.
- `-H` adds headers; `--preview` opts into API previews.
- `--paginate` follows pages; `--slurp` wraps them.
- Use `gh api` for endpoints or fields the typed commands do not expose.

## GraphQL

```bash
gh api graphql -f query='{ viewer { login } }'
gh api graphql \
  -f query='query($owner:String!,$repo:String!){ repository(owner:$owner,name:$repo){ pullRequests { totalCount } } }' \
  -F owner=OWNER -F repo=REPO
```

- GraphQL variables are passed with `-F`/`-f`.
- For pagination, the query must accept `$endCursor: String` and request `pageInfo { hasNextPage endCursor }`.
- Use GraphQL for aggregate counts and data shapes not exposed by REST/typed commands.

## Rate limits and errors

```bash
gh api rate_limit --jq '.rate'
gh api rate_limit --jq '.resources.graphql'
```

- `403` may mean rate limit, missing scope, SSO authorization, or protected branch. Check `gh auth status` and `gh api rate_limit`.
- `404` often means wrong repository/host or no access; try `-R HOST/OWNER/REPO`.
- `gh pr checks` exits 8 while checks are pending; do not treat it as failure or success.
- `gh help exit-codes` lists command exit codes.

## Review-thread comments

`gh pr view --json comments` returns issue-level comments, not inline review threads.

```bash
gh api repos/{owner}/{repo}/pulls/123/comments --paginate --jq '.[] | {path,line,body,user:.user.login}'
```

- Use the REST endpoint above for review-thread comments.
- Use `gh api graphql` when you need review threads with resolution state.
- Do not scrape the web UI.
