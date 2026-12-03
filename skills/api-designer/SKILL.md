---
name: api-designer
description: >-
  Use this skill to design, standardize, review, and evolve REST/JSON API interface data structures: field naming and casing, IDs and timestamps, money and enums, nullability and absent values, request/response schemas, pagination and filtering, RFC 9457 error payloads, versioning and compatibility, and OpenAPI 3.1 contracts. Trigger it when the user mentions API design, API schema, request/response structure, field conventions, payload design, pagination, error format, API versioning, OpenAPI/Swagger, JSON Schema, or standardizing inconsistent endpoints. Chinese cues — API 设计, 接口设计, 接口规范, 接口数据结构, 数据模型, 字段规范, 命名规范, 请求体, 响应体, 响应格式, 分页, 过滤, 排序, 错误码, 错误响应, 版本化, 兼容性, OpenAPI, Swagger, JSON Schema, REST. Skip GraphQL schema/API design, standalone JSON Schema for configuration or forms, database schema design, frontend form design, and general HTTP client usage that does not change the API contract.
---

# API designer

An API's data structures are a contract. Clients depend on field names, types, nullability, error shapes, pagination, and version behavior. A single inconsistent field can force a breaking change or a client-side workaround. The goal is one schema language for the whole API, applied everywhere and written down in a machine-checkable contract.

This skill focuses on REST/JSON interface data structures. It does not design database schemas or UI forms; it designs the payloads clients send and receive.

## Core principles

1. **One wire convention.** Pick one casing, one timestamp format, one ID representation, one money representation, and one error shape. Apply them to every endpoint, including query parameters and error codes.
2. **Model resources and domain values, not database rows or UI screens.** Expose what clients need, not internal columns, ORM relations, or screen-specific aggregates.
3. **Make absence explicit.** Decide and document what `null`, an omitted field, and an empty array mean. Do not use `""`, `0`, or `-1` as sentinels.
4. **Requests and responses are different schemas.** Server-managed fields are `readOnly`; write-only secrets never appear in responses. Create, update, and patch payloads are not the same as the read model.
5. **Collections are paginated and stably ordered.** Never return an unbounded array; always give the client a deterministic way to fetch the next page.
6. **Errors are a schema.** Use RFC 9457 Problem Details with stable `type` URIs, machine-readable codes, a request ID, and a documented status-code mapping.
7. **Evolve additively.** Add optional fields and new endpoints; do not change types, remove fields, or tighten validation without a version and a migration path.
8. **The OpenAPI document is the source of truth.** Generate or validate it against the implementation, lint it in CI, and keep examples current.

## Workflow

1. **Inventory the domain and consumers.** Identify the resources, the operations clients need, and the fields they actually use. Separate public, partner, and internal consumers if their needs differ.
2. **Define shared scalar conventions.** IDs, timestamps, dates, money, percentages, enums, booleans, arrays, maps, and localization. Write them once in the API style guide or OpenAPI components.
3. **Model resources and relationships.** Use nouns for resources and links or IDs for relationships. Decide whether related data is embedded, referenced, or fetched separately.
4. **Define read, create, update, and patch schemas.** Mark server-managed fields `readOnly`, secrets `writeOnly`, and required fields deliberately.
5. **Define collection behavior.** Pagination strategy, default and maximum limits, stable sort, filters, and whether totals are available.
6. **Define the error catalog.** Map each failure to an HTTP status, a stable `type` URI, a code, and a fix or retry hint.
7. **Write the OpenAPI 3.1 contract.** Use reusable components, examples, and a discriminator for polymorphic payloads.
8. **Validate and diff.** Lint the spec, mock it, generate a client or server stub, and compare versions for breaking changes.
9. **Document evolution.** Publish examples, deprecation headers, sunset dates, and a migration guide.

## Canonical data shapes

| Concept | Representation | Avoid |
| --- | --- | --- |
| ID | Opaque string with a documented format (`uuid`, prefixed ID, ULID) | Exposing sequential database integers; mixing string and integer IDs |
| Timestamp | RFC 3339 UTC string, e.g. `2026-12-04T10:30:00Z` | Local time, epoch without a unit, mixed formats |
| Date | `YYYY-MM-DD` (`format: date`) | A date-time when the time is not meaningful |
| Money | Integer minor units plus an ISO 4217 currency, e.g. `{"amount_minor": 1099, "currency": "USD"}` | Binary floats; amounts without a currency |
| Percentage/rate | Decimal string or basis points with a documented unit | Binary floats for exact values |
| Duration | ISO 8601 duration or integer with a unit in the name (`timeout_ms`) | A bare number with no unit |
| Enum | Stable lowercase string (`"active"`) | Numeric codes; localized labels as values |
| Boolean | Non-nullable, named `is_`/`has_`/`can_` | Tri-state booleans; `"true"` strings |
| Empty collection | `[]` | `null` for an empty list |
| Absent value | Omitted or `null`, with documented meaning | Using both interchangeably |
| Map | Object with an explicit `additionalProperties` value type | Untyped free-form objects |
| Polymorphism | `oneOf` plus a `discriminator` with a stable `type` field | Untagged unions clients cannot dispatch |
| Arbitrary metadata | A `metadata` object with constrained values | Unknown top-level fields |

## Naming and casing

- Pick one JSON casing: `snake_case` or `camelCase`. Apply it to properties, query parameters, and error codes. Do not mix.
- Resource URIs use plural nouns and lowercase hyphens: `/shipping-addresses`, not `/ShippingAddress` or `/getAddresses`.
- Field names are nouns; avoid vague names such as `data`, `info`, `value`, and `meta` unless their meaning is obvious from the schema.
- Put the unit in the name when the type does not carry it: `timeout_ms`, `size_bytes`, `price_minor`.
- Boolean fields read as predicates: `is_active`, `has_more`, `can_retry`.
- Error codes are stable, locale-independent identifiers. Use lowercase snake_case (`invalid_format`, `out_of_range`) consistently; do not localize the code.
- Do not put verbs in resource URIs. Use HTTP methods for actions; model non-CRUD actions as sub-resources or documented command endpoints.

For a deeper field-by-field guide, see [`references/data-modeling.md`](references/data-modeling.md).

## Request and response schemas

- **Read model**: includes server-managed fields (`id`, `created_at`, `updated_at`) marked `readOnly`.
- **Create request**: excludes server-managed fields; includes only fields the client may set. Required means "the server cannot create a valid resource without it".
- **Update request (`PUT`)**: full replacement of the mutable fields; omitted optional fields reset to their defaults or are rejected, consistently.
- **Patch request (`PATCH`)**: partial update. Document the semantics of `null` versus an omitted field. If `null` clears and omission leaves unchanged, say so; provide explicit `clear_*` flags if your JSON merge strategy cannot express it.
- **Response envelope**: pick one. For single resources, a bare object is fine; for collections, use `{"data": [...], "pagination": {...}}` (or the same keys with `items`/`next_cursor`). Do not return different envelopes for the same resource on different endpoints.
- **Sparse fieldsets and expansion** (`fields=`, `expand=`): only add them when clients need them; document defaults, allowed values, and the cost.
- **Bulk operations**: accept an `items` array and return per-item results with indexes or IDs. Use `207 Multi-Status` or a per-item status field; never return a bare array of mixed success and failure without identifying which item failed.
- **Idempotency**: support `Idempotency-Key` on non-idempotent creates and document the retention window. Return the same response for a replayed key.
- **Concurrency**: support `ETag`/`If-Match` for updates that must not clobber concurrent changes; return `409` or `412` with a typed body.

See [`references/request-response.md`](references/request-response.md).

## Pagination, filtering, and sorting

- **Always paginate collections.** Default limit around 20–50, maximum limit around 100–1000, and reject values above the maximum with a validation error.
- **Prefer cursor pagination for large or changing datasets.** The cursor is opaque to clients and encodes the sort key plus a unique tiebreaker.
- **Use offset pagination only for small, stable datasets** where random page access or a total count is required.
- **Response shape**:

```json
{
  "data": [
    { "id": "usr_01J...", "email": "ada@example.com" }
  ],
  "pagination": {
    "next_cursor": "eyJjcmVhdGVkX2F0Ijoi...",
    "has_more": true
  }
}
```

- **Stable ordering**: always sort by a unique tiebreaker, e.g. `(created_at DESC, id DESC)`. Without it, pages can skip or duplicate items.
- **Filters**: use flat parameters (`status=active`) or a documented bracket syntax (`filter[status]=active`). Define operators (`gte`, `lte`, `in`) and whitelist filterable fields.
- **Sorting**: use one documented syntax, e.g. `sort=-created_at,id` or `sort=created_at&order=desc`. Whitelist sortable fields and always append a unique tiebreaker.
- **Totals**: a `total` count can be expensive and inaccurate on changing data. Make it optional (`include_total=true`) or omit it for cursor pagination.

See [`references/pagination-filtering.md`](references/pagination-filtering.md).

## Error contract

Use RFC 9457 Problem Details (`application/problem+json`):

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "The request has 2 invalid fields.",
  "instance": "/v1/requests/req_01J...",
  "request_id": "req_01J...",
  "errors": [
    { "pointer": "/email", "code": "invalid_format", "message": "Must be a valid email address." },
    { "pointer": "/age", "code": "out_of_range", "message": "Must be at least 18." }
  ]
}
```

Rules:

- `type` is a stable, documented URI; `title` is a stable short summary; `status` matches the HTTP status; `detail` describes this occurrence; `instance` identifies this specific occurrence (for example, the request path plus a request ID, not just the collection path).
- Use `application/problem+json` for error responses.
- Include a `request_id` for support and correlation. Do not expose stack traces, SQL, internal paths, secrets, or personal data.
- Validation errors use an `errors[]` array with a JSON Pointer (`pointer`) or field path, a machine code, and a human message.
- Map failures consistently: `400` malformed syntax, `401` missing/invalid authentication (include `WWW-Authenticate`), `403` authenticated but not allowed, `404` missing resource, `405` unsupported method (include `Allow`), `409` state conflict, `422` semantic validation (or `400` if you document that choice), `429` rate limit with `Retry-After`, `5xx` unexpected failure.
- Document retryability and backoff. Do not return `200` with an error body.

See [`references/errors.md`](references/errors.md).

## Versioning and evolution

| Change | Compatibility |
| --- | --- |
| Add an endpoint | Safe |
| Add an optional request field | Safe |
| Add a response field | Safe only if clients ignore unknown fields and the response schema is permissive or updated; a closed response schema makes it a schema change |
| Add an enum value | Potentially breaking for exhaustive clients; document forward compatibility or use an extensible enum |
| Make an optional field required | Breaking |
| Remove or rename a field | Breaking |
| Change a type, format, or unit | Breaking |
| Change validation to reject previously accepted input | Breaking |
| Change the meaning of an existing value or status code | Breaking |
| Change authentication or authorization requirements | Breaking |

- Use URI major versions (`/v1`) by default; they are visible, cacheable, and easy to route. Header or media-type versioning is valid when URIs must stay stable, but choose one strategy for the whole API.
- Mark deprecated operations and schemas with `deprecated: true` in OpenAPI.
- Send `Deprecation`, `Sunset` (RFC 8594), and `Link: <...>; rel="successor-version"` headers during the migration window.
- Return `410 Gone` with a migration link after the sunset date.
- Maintain at least two active major versions if you have external clients, and publish a migration guide with before/after payloads.

See [`references/versioning-evolution.md`](references/versioning-evolution.md).

## OpenAPI 3.1 contract

- Use `openapi: 3.1.0`. It uses JSON Schema 2020-12, not OpenAPI 3.0's schema dialect.
- **Do not use `nullable: true`.** In 3.1, express nullability with a type array:

```yaml
middle_name:
  type: ["string", "null"]
```

- `exclusiveMinimum` and `exclusiveMaximum` are numbers, not booleans:

```yaml
age:
  type: integer
  minimum: 0
  exclusiveMinimum: 0
```

- Use `examples` arrays inside schemas and `examples` maps on media types. The singular `example` is deprecated in Schema Objects; Media Type Objects still accept it, but `examples` is preferred.
- Put reusable schemas, parameters, responses, and security schemes under `components`; reference them with `$ref`.
- Give every operation a unique `operationId`, a `summary`, a `tag`, and all realistic responses, including errors.
- Use `readOnly`/`writeOnly` to separate response-only and request-only fields.
- Use `additionalProperties: false` for request payloads and internal schemas. For public response schemas, a closed schema makes adding a field a schema change; either keep the response permissive or update the schema and treat the addition as a spec change. JSON Schema 2020-12 evaluates `additionalProperties` per subschema, so a closed base schema with `allOf` rejects sibling properties; use `unevaluatedProperties: false` on the composed schema where tooling supports it.
- Model polymorphism with `oneOf` plus a `discriminator` whose property is a stable `type` enum. Avoid untagged unions for client-facing payloads.
- Keep `required` accurate: a field that is always present in responses should be required; a nullable field is still required if the key must exist.
- Add realistic examples for every schema and every error response.
- Validate, mock, and diff the spec before merging.

See [`references/openapi-contracts.md`](references/openapi-contracts.md).

## Validation

```bash
npx @redocly/cli lint openapi.yaml
npx @stoplight/spectral-cli lint openapi.yaml
npx @stoplight/prism-cli mock openapi.yaml
oasdiff breaking old/openapi.yaml new/openapi.yaml   # install the oasdiff binary
```

If a command is unavailable, say so; do not report the contract as validated when it was only read.

## Review checklist

- [ ] One JSON casing, one timestamp format, one ID representation, one money representation, one error shape.
- [ ] IDs are opaque strings; timestamps are RFC 3339 UTC; money is minor units plus a currency, not a float.
- [ ] Enums are stable strings; unknown-value behavior is documented.
- [ ] `null`, omitted, and `[]` have documented meanings.
- [ ] Read, create, update, and patch schemas are distinct; server-managed fields are `readOnly`.
- [ ] Every collection is paginated, bounded, and stably sorted.
- [ ] Filter and sort parameters are documented and whitelisted.
- [ ] Errors use RFC 9457, `application/problem+json`, stable `type` URIs, and `request_id`.
- [ ] Status codes match the documented semantics; no `200` with an error body.
- [ ] Breaking changes have a version, deprecation headers, a sunset date, and a migration guide.
- [ ] OpenAPI 3.1 is valid, has examples, and contains no `nullable: true` or boolean `exclusiveMinimum`.
- [ ] The spec matches the implementation (contract test or generated code).

## Reference map

| Task | Read |
| --- | --- |
| Field-by-field types: IDs, timestamps, money, enums, booleans, nullability, maps, polymorphism | [`references/data-modeling.md`](references/data-modeling.md) |
| Read/create/update/patch schemas, envelopes, bulk operations, idempotency, concurrency | [`references/request-response.md`](references/request-response.md) |
| Cursor/offset pagination, stable sort, filters, limits, totals | [`references/pagination-filtering.md`](references/pagination-filtering.md) |
| RFC 9457 Problem Details, validation errors, status mapping, retry guidance | [`references/errors.md`](references/errors.md) |
| Versioning strategies, compatibility rules, deprecation, migration | [`references/versioning-evolution.md`](references/versioning-evolution.md) |
| OpenAPI 3.1 schemas, components, examples, linting, mocking, diffs | [`references/openapi-contracts.md`](references/openapi-contracts.md) |

## Common anti-patterns

- **Mixed casing.** `user_id` and `createdAt` in the same payload force client-side mapping and invite bugs.
- **Bare arrays for collections.** A top-level array cannot grow pagination or metadata without a breaking change.
- **A different error shape per endpoint.** Clients cannot write one error handler.
- **`200 OK` with an error body.** It defeats HTTP status handling, retries, and monitoring.
- **Floats for money.** Binary floating point cannot represent most decimal amounts exactly.
- **Exposing database rows and sequential IDs.** It leaks implementation details and makes migration hard.
- **Using `null` and omission interchangeably.** Clients cannot tell "clear this" from "leave it unchanged".
- **Unbounded collections.** A missing limit is a production incident waiting to happen.
- **Breaking changes without a version or deprecation.** It breaks clients silently.
- **`nullable: true` in OpenAPI 3.1.** It is an OpenAPI 3.0 keyword and is ignored or invalid in 3.1.
- **Spec drift.** A hand-written spec that no longer matches the server is worse than no spec.

## Official links

- RFC 9457 Problem Details: <https://www.rfc-editor.org/rfc/rfc9457.html>
- OpenAPI Specification 3.1: <https://spec.openapis.org/oas/v3.1.0.html>
- JSON Schema 2020-12: <https://json-schema.org/draft/2020-12>
- HTTP Semantics (RFC 9110): <https://www.rfc-editor.org/rfc/rfc9110.html>
- Sunset header (RFC 8594): <https://www.rfc-editor.org/rfc/rfc8594.html>
- Deprecation header (RFC 9745): <https://www.rfc-editor.org/rfc/rfc9745.html>
- Web Linking (RFC 8288) and successor-version relation (RFC 5829): <https://www.rfc-editor.org/rfc/rfc8288.html>, <https://www.rfc-editor.org/rfc/rfc5829.html>
- Google API Design Guide: <https://cloud.google.com/apis/design>
- Zalando RESTful API Guidelines: <https://opensource.zalando.com/restful-api-guidelines/>
- JSON:API: <https://jsonapi.org/>
