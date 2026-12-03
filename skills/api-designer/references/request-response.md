# Request and response schemas

The read model, the create request, and the update request are different contracts. Treating them as one schema is the most common source of mass-assignment bugs and accidental breaking changes.

## Contents

- [Method and success status](#method-and-success-status)
- [Read model and write models](#read-model-and-write-models)
- [Create requests](#create-requests)
- [Full updates with PUT](#full-updates-with-put)
- [Partial updates with PATCH](#partial-updates-with-patch)
- [Response envelopes](#response-envelopes)
- [Bulk operations](#bulk-operations)
- [Idempotency](#idempotency)
- [Concurrency control](#concurrency-control)
- [Sparse fieldsets and expansion](#sparse-fieldsets-and-expansion)
- [Asynchronous operations](#asynchronous-operations)
- [Webhooks](#webhooks)
- [Checklist](#checklist)

## Method and success status

| Method | Typical success | Notes |
| --- | --- | --- |
| `GET` | `200`, `304` | Safe; use `If-None-Match` for conditional reads |
| `POST` | `201`, `202` | `201` plus `Location` for creates; `202` plus an operation resource for async |
| `PUT` | `200`, `204` | Full replacement; `412` on `If-Match` failure |
| `PATCH` | `200`, `204` | Partial update; `409`/`412` for concurrency conflicts |
| `DELETE` | `204`, `404` | Idempotent end state; `409` if the resource cannot be deleted |
| `HEAD` | `200`, `304` | Metadata only; no body |
| `OPTIONS` | `204` | Allowed methods; include an `Allow` header |

- `405 Method Not Allowed` must include an `Allow` header listing the supported methods.
- `401 Unauthorized` must include `WWW-Authenticate`; `403 Forbidden` must not pretend authentication is missing.
- Use `409 Conflict` for state conflicts and `412 Precondition Failed` for `If-Match`/conditional failures.
- `204 No Content` has no response body; do not return a JSON `{}` with it.

## Read model and write models

| Schema | Includes | Excludes |
| --- | --- | --- |
| Read / response | Server-managed fields (`id`, `created_at`, `updated_at`, `etag`) | Secrets, internal fields, password hashes |
| Create request | Client-settable fields; required fields for creation | `id`, timestamps, server-computed totals, `readOnly` fields |
| Update request (PUT) | Full replacement of mutable fields | `id`, `created_at`, server-managed fields |
| Patch request (PATCH) | Only the fields being changed | Fields the client must not change |

Mark server-managed fields `readOnly` and secret fields `writeOnly` in OpenAPI. A response schema should not be reused as a create schema.

## Create requests

```http
POST /v1/users
Content-Type: application/json

{
  "email": "ada@example.com",
  "name": "Ada Lovelace"
}
```

```http
HTTP/1.1 201 Created
Location: /v1/users/usr_01J8Z...
Content-Type: application/json

{
  "id": "usr_01J8Z...",
  "email": "ada@example.com",
  "name": "Ada Lovelace",
  "status": "active",
  "created_at": "2026-12-04T10:30:00Z",
  "updated_at": "2026-12-04T10:30:00Z"
}
```

Rules:

- `201 Created` with a `Location` header pointing at the new resource.
- Return the created resource (or at least its ID and server-managed fields) so the client does not need a follow-up GET.
- Do not accept `id`, `created_at`, `updated_at`, or server-computed fields in the create request. Reject unknown or read-only fields rather than silently ignoring them.
- `required` in the create schema means the server cannot create a valid resource without it. Do not mark fields required merely because they are always present in responses.

## Full updates with PUT

`PUT` replaces the mutable representation. Omitted optional fields reset to their defaults or are rejected; pick one behavior and document it.

```http
PUT /v1/users/usr_01J8Z...
If-Match: "etag-123"
Content-Type: application/json

{
  "email": "ada@example.com",
  "name": "Ada Byron"
}
```

- Return `200 OK` with the updated representation, or `204 No Content` if the client does not need it; be consistent.
- Use `If-Match` with an ETag when lost updates matter; return `412 Precondition Failed` if the ETag is stale.
- Do not let `PUT` change server-managed fields. If a field is not part of the mutable representation, ignore it or reject it.

## Partial updates with PATCH

Define the patch format explicitly. Two common choices:

### JSON Merge Patch (RFC 7396)

```http
PATCH /v1/users/usr_01J8Z...
Content-Type: application/merge-patch+json

{
  "name": "Ada Byron",
  "middle_name": null
}
```

- `null` removes/clears the field; an omitted field is unchanged.
- You cannot use JSON Merge Patch to set a field to a literal `null` if `null` means remove. If you need a stored null, use JSON Patch or explicit operations.

### JSON Patch (RFC 6902)

```http
PATCH /v1/users/usr_01J8Z...
Content-Type: application/json-patch+json

[
  { "op": "replace", "path": "/name", "value": "Ada Byron" },
  { "op": "remove", "path": "/middle_name" }
]
```

- Explicit operations (`add`, `remove`, `replace`, `move`, `copy`, `test`) make the intent unambiguous.
- Reject `test` failures with `409` or `412` and a typed error.

Rules for either format:

- Document whether `null` clears, whether omission leaves unchanged, and whether unknown fields are rejected.
- Return the updated resource or `204`; be consistent across endpoints.
- Do not accept changes to `id`, `created_at`, or other immutable fields.
- Validate the patched result, not just the individual patch operations.

## Response envelopes

Pick one envelope strategy and apply it everywhere:

| Shape | Example | Notes |
| --- | --- | --- |
| Bare single resource | `{"id": "...", "name": "..."}` | Simple; no room for metadata |
| Wrapped single resource | `{"data": {"id": "...", "name": "..."}}` | Consistent with collections; room for `meta` |
| Collection | `{"data": [...], "pagination": {...}}` | Never a top-level array |

- A top-level array cannot gain pagination or metadata without a breaking change. Wrap collections.
- Do not return a bare single resource on one endpoint and a wrapped resource on another.
- Keep `meta` for request-scoped metadata (`request_id`, warnings); keep `pagination` for page state. Do not mix them.
- Do not put the HTTP status inside the body as the primary success signal; the status line is the contract.

## Bulk operations

```http
POST /v1/users/bulk
Content-Type: application/json

{
  "items": [
    { "email": "ada@example.com", "name": "Ada" },
    { "email": "grace@example.com", "name": "Grace" }
  ]
}
```

```json
{
  "results": [
    { "index": 0, "status": 201, "id": "usr_01J..." },
    {
      "index": 1,
      "status": 422,
      "error": {
        "type": "https://api.example.com/problems/validation-error",
        "title": "Validation failed",
        "status": 422,
        "detail": "The email field is invalid.",
        "instance": "/v1/requests/req_01J...",
        "request_id": "req_01J...",
        "errors": [
          { "pointer": "/email", "code": "invalid_format", "message": "Must be a valid email address." }
        ]
      }
    }
  ]
}
```

- Identify each result by `index` or a client-supplied `id`; never return an unlabeled array of mixed outcomes.
- Define the partial-success policy: all-or-nothing (`409`/`422` with no writes) or per-item success (`207 Multi-Status`). Do not leave it implicit.
- Bound the batch size and document the limit.
- Make bulk creates idempotent where possible, or require an idempotency key per batch.
- Return the same per-item error schema used by single-item endpoints.

## Idempotency

- Support `Idempotency-Key` on non-idempotent creates (especially payments, orders, and jobs).
- Store the key with the request fingerprint and the response; return the stored response for a replay.
- Reject the same key with a different payload (`409` or `422`) instead of executing it twice.
- Document the retention window and the behavior after it expires.
- Do not rely on a client-generated ID alone; the server must enforce uniqueness.

## Concurrency control

- Return an `ETag` for resources that can be updated concurrently.
- Require `If-Match` for updates where lost updates are unacceptable; return `412 Precondition Failed` when it does not match. `If-Match` requires a strong validator; a weak `W/` ETag cannot match.
- Use `If-None-Match` for conditional GET and return `304 Not Modified` when the client's validator matches.
- Use `409 Conflict` for state conflicts (duplicate email, invalid transition), and `412` for precondition failures. Do not use them interchangeably.
- If you expose a `version` field, document whether it is an ETag, a monotonic version, or a business version; do not mix them.

## Sparse fieldsets and expansion

- `fields=id,name,email` returns only the requested fields. Document the default (usually all fields) and the allowed values.
- Reject unknown fields with `400` instead of silently ignoring them; silent ignores hide typos.
- `expand=customer` embeds a related resource. Document allowed expansions, depth limits, and permission behavior.
- Do not let expansion change the shape of the base resource in incompatible ways; keep the expanded key stable.
- Sparse fieldsets and expansion are optimizations; they must not change the meaning of the resource.

## Asynchronous operations

For work that cannot finish within a normal request:

```http
POST /v1/reports
Prefer: respond-async
```

```http
HTTP/1.1 202 Accepted
Location: /v1/operations/op_01J...
```

```json
{
  "id": "op_01J...",
  "status": "running",
  "progress": 0.42,
  "created_at": "2026-12-04T10:30:00Z",
  "result_url": null,
  "error": null
}
```

- Return `202 Accepted` with a `Location` pointing at an operation resource.
- Model the operation with a stable status enum (`queued`, `running`, `succeeded`, `failed`, `cancelled`), progress if meaningful, and a result or error.
- Define polling guidance (`Retry-After`) or a webhook/callback.
- Do not return a fake `200` before the work is done.

## Webhooks

- Send an event envelope with `id`, `type`, `created_at`, and `data`; the `id` must be stable for deduplication.
- Sign the payload and document the signature algorithm, headers, and key rotation.
- Assume at-least-once delivery; consumers must be idempotent by event `id`.
- Document retries, backoff, timeout, and the disable policy after repeated failures.
- Do not put secrets or full PII in the event payload; send IDs and let the consumer fetch details.

## Checklist

- [ ] Read, create, update, and patch schemas are separate.
- [ ] `readOnly`/`writeOnly` are applied; secrets never appear in responses.
- [ ] `201` includes `Location`; `PUT`/`PATCH` return a consistent representation or `204`.
- [ ] Patch semantics for `null` and omitted fields are documented.
- [ ] Collections are wrapped; single resources use one envelope style.
- [ ] Bulk operations identify per-item results and define partial success.
- [ ] Idempotency keys are supported where duplicate creates matter.
- [ ] `If-Match`/`ETag` protects updates that can lose data.
- [ ] Sparse fieldsets and expansions are documented and bounded.
- [ ] Async operations return `202` plus an operation resource.
- [ ] Webhooks are signed, deduplicated by event ID, and retried safely.
