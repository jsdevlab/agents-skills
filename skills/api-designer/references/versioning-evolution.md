# Versioning and evolution

An API that cannot change is dead; an API that changes without warning breaks its clients. Versioning is the contract that lets both be true. Most changes should be additive; the few breaking changes need a version, a deprecation window, and a migration path.

## Contents

- [Breaking vs non-breaking](#breaking-vs-non-breaking)
- [Versioning strategies](#versioning-strategies)
- [Choose URI versioning](#choose-uri-versioning)
- [Version format](#version-format)
- [Lifecycle](#lifecycle)
- [Deprecation headers](#deprecation-headers)
- [Sunset and removal](#sunset-and-removal)
- [Migration guide](#migration-guide)
- [OpenAPI versioning](#openapi-versioning)
- [Compatibility testing](#compatibility-testing)
- [Checklist](#checklist)

## Breaking vs non-breaking

| Change | Breaking? | Notes |
| --- | --- | --- |
| Add a new endpoint | No | |
| Add an optional request field | No | Old clients simply do not send it |
| Add a response field | Usually no | Only if clients are documented to ignore unknown fields and the response schema is permissive or updated |
| Add an enum value to a request | No | The server accepts more input; old clients still work |
| Add an enum value to a response | Potentially yes | Exhaustive clients may fail; document forward compatibility |
| Make an optional field required | Yes | Old clients may omit it |
| Remove or rename a field | Yes | Even if the value is unchanged |
| Change a type, format, or unit | Yes | `string` to `integer`, cents to dollars, seconds to milliseconds |
| Change a default value | Yes | Clients may rely on the default |
| Change the meaning of an existing value | Yes | Same field, different semantics |
| Tighten validation | Yes | Input previously accepted is now rejected |
| Change a status code for the same case | Yes | Clients and retries branch on status |
| Change authentication or authorization | Yes | Clients need new credentials or scopes |
| Change pagination shape | Yes | Clients parse the response |
| Remove a field from a response | Yes | Clients may read it |

"Add a response field" is only safe if clients are explicitly told to ignore unknown fields. Make that a documented compatibility rule, not an assumption.

## Versioning strategies

| Strategy | Example | Trade-offs |
| --- | --- | --- |
| URI | `/v1/users` | Visible, cacheable, easy to route; duplicates the path per version |
| Header | `API-Version: 2026-12-04` | Stable URIs; less visible and harder to test in a browser |
| Media type | `Accept: application/vnd.example.v2+json` | RESTful; more complex for clients and caches |
| Query parameter | `/users?version=2` | Easy to test; pollutes the query string and is not semantic |

Choose one strategy for the whole API. Mixing URI and header versioning on different endpoints is a compatibility trap.

## Choose URI versioning

URI versioning is the default for public REST APIs:

- it is visible in logs, docs, and browser tests;
- it is easy to route and cache;
- it lets multiple major versions run side by side.

Use header or media-type versioning when stable URIs are a hard requirement (for example, a resource that clients bookmark or share). Do not use a query parameter as the primary versioning strategy for a public API.

## Version format

- Use major versions only: `/v1`, `/v2`, `/v3`. Do not use `/v1.1`; patch and minor changes should be backward-compatible and invisible on the wire.
- Date-based path versions (`/2026-12-04`) are valid for APIs whose clients pin a release date; they make the timeline visible but obscure the semantic difference between releases. Stripe uses a date-based header (`Stripe-Version`), not a path.
- SDK versions may use semver independently; the HTTP API version and the SDK version are different contracts.
- Document what a version covers: the whole API, a set of endpoints, or a media type. Do not version individual endpoints ad hoc.

## Lifecycle

1. **Introduce** — release the new major version alongside the old one. Publish the breaking-change list and migration guide.
2. **Deprecate** — mark the old version deprecated but keep it working. Send deprecation headers and announce the sunset date.
3. **Sunset** — stop serving the old version after the announced date. Return `410 Gone` with a migration link for a grace period.
4. **Remove** — remove the old code and docs after the grace period.

Recommended window: announce at least 6 months before sunset and keep at least two major versions active for external clients. Adjust for your audience, but publish the policy.

## Deprecation headers

During the migration window, return headers on deprecated endpoints:

```http
Deprecation: @1735689600
Sunset: Thu, 15 Jan 2026 00:00:00 GMT
Link: <https://api.example.com/v2/users>; rel="successor-version"
```

- `Deprecation` (RFC 9745) is a Structured Fields date, e.g. `@1735689600`; the old draft form `Deprecation: true` is obsolete.
- `Sunset` (RFC 8594) states when the resource will stop being available.
- `Link` with `rel="successor-version"` points to the replacement; the relation is defined by RFC 5829.
- Also mark operations and schemas `deprecated: true` in OpenAPI.
- Do not rely on headers alone; email, changelog, and dashboard notices reach more clients.

## Sunset and removal

After the sunset date:

```http
HTTP/1.1 410 Gone
Content-Type: application/problem+json

{
  "type": "https://api.example.com/problems/version-sunset",
  "title": "API version sunset",
  "status": 410,
  "detail": "API v1 was sunset on 2026-01-15. Use v2.",
  "instance": "/v1/users",
  "migration_url": "https://api.example.com/docs/migrate-v1-to-v2"
}
```

- `410 Gone` is clearer than `404` for a version that intentionally no longer exists.
- Include a migration link and the sunset date.
- Keep the grace-period response for at least 30 days so clients can discover the change.

## Migration guide

A version bump without a migration guide is a breaking change squared. Provide:

- the list of breaking changes, each with a before/after payload;
- field mapping (old → new), including unit/format changes;
- new required fields and their defaults;
- authentication/scope changes;
- a compatibility table (SDK versions, deprecation dates);
- a migration script or codemod where feasible;
- a test environment for the new version.

Example:

```text
v1: { "name": "Ada Lovelace" }
v2: { "first_name": "Ada", "last_name": "Lovelace" }

Migration: split `name` on the first space; handle mononyms explicitly.
```

## OpenAPI versioning

Two valid approaches:

- **Separate specs per major version**: `openapi-v1.yaml`, `openapi-v2.yaml`. Each is complete and independently validated. Best when versions diverge significantly.
- **One spec with multiple servers**: a single schema with `servers` entries for `/v1` and `/v2`, and `deprecated: true` on old operations. Best when versions share most schemas.

Do not publish a spec that claims to cover multiple incompatible versions with one schema; clients and code generators will produce the wrong contract.

## Compatibility testing

- Run `oasdiff breaking old/openapi.yaml new/openapi.yaml` in CI for every spec change.
- Add contract tests that validate real responses against the OpenAPI schema.
- Test the new version with an old client SDK where possible.
- Keep a compatibility matrix in the docs: API version, SDK versions, deprecation date, sunset date.
- Treat a breaking diff without a version bump as a CI failure.

## Checklist

- [ ] The API has a version from day one (`/v1`, not `/api`).
- [ ] One versioning strategy is used across the whole API.
- [ ] Major versions only on the wire; minor/patch changes are compatible.
- [ ] Breaking changes are listed with before/after payloads.
- [ ] Deprecated endpoints send `Deprecation`, `Sunset`, and `Link` headers.
- [ ] A migration guide and a sunset date are published.
- [ ] `410 Gone` with a migration link is returned after sunset.
- [ ] OpenAPI marks deprecated operations and schemas.
- [ ] `oasdiff breaking` or an equivalent check runs in CI.
- [ ] At least two major versions remain active for external clients during migration.
