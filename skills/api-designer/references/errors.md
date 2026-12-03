# Error responses

Errors are part of the API contract. Clients need a stable machine-readable shape to branch on, a human-readable explanation to show, and enough correlation data to support debugging. Use RFC 9457 Problem Details instead of inventing a new error envelope per endpoint.

## Contents

- [Why RFC 9457](#why-rfc-9457)
- [The problem object](#the-problem-object)
- [Content type and status](#content-type-and-status)
- [Validation errors](#validation-errors)
- [Error catalog](#error-catalog)
- [Status code mapping](#status-code-mapping)
- [Retryability](#retryability)
- [Request IDs and correlation](#request-ids-and-correlation)
- [Security](#security)
- [Localization](#localization)
- [Asynchronous errors](#asynchronous-errors)
- [Anti-patterns](#anti-patterns)
- [Checklist](#checklist)

## Why RFC 9457

RFC 9457 (which obsoletes RFC 7807) defines a standard "problem details" object for HTTP APIs. It gives clients a predictable set of fields without preventing domain-specific extensions.

Benefits:

- one error shape across every endpoint;
- a stable `type` URI that clients can switch on;
- a standard content type (`application/problem+json`);
- room for validation details, request IDs, and retry hints.

## The problem object

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "The request has 2 invalid fields.",
  "instance": "/v1/requests/req_01J...",
  "request_id": "req_01J8Z...",
  "errors": [
    {
      "pointer": "/email",
      "code": "invalid_format",
      "message": "Must be a valid email address."
    },
    {
      "pointer": "/age",
      "code": "out_of_range",
      "message": "Must be at least 18.",
      "constraints": { "min": 18 }
    }
  ]
}
```

Standard members:

| Member | Meaning |
| --- | --- |
| `type` | Stable URI identifying the problem type; the primary machine-readable key |
| `title` | Short, human-readable summary of the problem type; stable across occurrences |
| `status` | HTTP status code; should match the response status |
| `detail` | Human-readable explanation specific to this occurrence |
| `instance` | URI identifying this specific occurrence (not just the collection path; often the request path plus a request ID) |

Extension members are allowed. Use a documented namespace or a clearly named field (`errors`, `request_id`, `retryable`) so clients can rely on them.

Rules:

- `type` must be a stable, documented URI, not a random string. If you have no public documentation URL, use a stable URN such as `urn:problem:validation-error` and document it.
- `title` should not change between occurrences of the same type; put occurrence-specific text in `detail`.
- Do not use `detail` as the only machine-readable signal. Clients should branch on `type` and `code`, not parse English.
- Keep error payloads small; do not echo the entire request or full records.

## Content type and status

- Use `Content-Type: application/problem+json` for error responses.
- Use the HTTP status line as the primary success/failure signal. Do not return `200 OK` with an error body.
- `status` inside the problem object must match the HTTP status. A mismatch confuses proxies, clients, and monitoring.
- Do not use a different error envelope for validation, authentication, and rate limiting; the problem object covers all of them.

## Validation errors

Use an `errors[]` array for field-level and cross-field validation:

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "The request has 2 invalid fields.",
  "errors": [
    {
      "pointer": "/items/0/quantity",
      "code": "out_of_range",
      "message": "Quantity must be at least 1.",
      "constraints": { "min": 1, "max": 1000 }
    },
    {
      "fields": ["start_date", "end_date"],
      "code": "invalid_range",
      "message": "End date must be after start date."
    }
  ]
}
```

- Use `pointer` with an RFC 6901 JSON Pointer for nested fields (`/items/0/quantity`). If your API is not JSON-only, a `field` path is fine; pick one and document it.
- Include a stable `code` per error, not just a message.
- Include constraints when they help the client render a fix (`min`, `max`, `pattern`, `allowed_values`).
- For cross-field errors, use `fields` (an array) instead of pretending one field is at fault.
- Do not echo sensitive values in `message` or `constraints`.

## Error catalog

Publish a catalog of error types and codes. A table in the docs or an OpenAPI `components` section is enough:

| `type` suffix | HTTP | `code` examples | Retryable |
| --- | --- | --- | --- |
| `validation-error` | 400/422 | `required`, `invalid_format`, `out_of_range`, `invalid_range` | No |
| `authentication-required` | 401 | `missing_token`, `invalid_token`, `expired_token` | No (re-authenticate) |
| `forbidden` | 403 | `insufficient_permissions`, `resource_forbidden` | No |
| `not-found` | 404 | `resource_not_found` | No |
| `conflict` | 409 | `duplicate_resource`, `invalid_state_transition`, `concurrent_modification` | Sometimes (after refresh) |
| `precondition-failed` | 412 | `etag_mismatch`, `if_match_required` | No (refresh and retry) |
| `rate-limited` | 429 | `rate_limit_exceeded` | Yes, after `Retry-After` |
| `internal-error` | 500 | `internal_error` | Maybe, with backoff |
| `service-unavailable` | 503 | `maintenance`, `overloaded` | Yes, after `Retry-After` |

The catalog is part of the contract. Adding a code is additive; changing the meaning of an existing code is breaking.

## Status code mapping

| Status | Use for | Do not use for |
| --- | --- | --- |
| `400 Bad Request` | Malformed syntax, invalid query/body shape | Business-rule failures that are semantically valid |
| `401 Unauthorized` | Missing or invalid authentication; include `WWW-Authenticate` | Authenticated-but-forbidden |
| `403 Forbidden` | Authenticated but not allowed | Missing authentication |
| `404 Not Found` | The resource does not exist or is hidden by authorization policy | A validation error |
| `405 Method Not Allowed` | Method not supported; include `Allow` | A missing endpoint |
| `409 Conflict` | Duplicate, state transition, or concurrent modification | A generic validation failure |
| `412 Precondition Failed` | `If-Match`/ETag mismatch | A duplicate resource |
| `415 Unsupported Media Type` | Wrong `Content-Type` | A malformed body in the correct type |
| `422 Unprocessable Content` | Syntactically valid but semantically invalid | Malformed JSON |
| `429 Too Many Requests` | Rate limit exceeded; include `Retry-After` | Generic overload with no retry hint |
| `500 Internal Server Error` | Unexpected server failure; no internals in the body | A known client error |
| `502 Bad Gateway` / `504 Gateway Timeout` | Upstream failure | A local validation failure |
| `503 Service Unavailable` | Maintenance or overload; include `Retry-After` | A permanent failure |

Pick a convention for validation (`400` for everything, or `400` for syntax and `422` for semantic validation) and apply it consistently. Do not use `422` on one endpoint and `400` for the same class of error on another.

## Retryability

- Tell clients whether an error is retryable, either through the status code, a `retryable` boolean, or `Retry-After`.
- Retryable: `408`, `429`, `502`, `503`, `504`, and some `500`s for idempotent requests. Non-retryable: most other `4xx`.
- Always include `Retry-After` for `429` and `503` when you know a window.
- Recommend exponential backoff with jitter; do not retry a non-idempotent request without an idempotency key.
- Do not return a retry hint for a validation error; the client must change the request first.

## Request IDs and correlation

- Return a `request_id` in every error payload and in a response header (`X-Request-ID` or your gateway's equivalent).
- Use the same ID in server logs, traces, and support tooling so a user can quote it.
- Do not expose internal trace IDs, hostnames, or database identifiers. A request ID should be opaque and safe to share.
- If you have a distributed trace ID, expose it only if it is safe and documented; otherwise keep it internal and map it to the request ID.

## Security

Never expose:

- stack traces or panic messages;
- SQL, ORM queries, or table/column names;
- internal file paths or hostnames;
- secrets, tokens, cookies, or full personal records;
- raw upstream responses that may contain internals.

Do log the full error server-side with the request ID. Return a generic `500` problem to the client and keep the details in your observability system.

## Localization

- Keep `type`, `code`, and `status` locale-independent.
- Localize `title`, `detail`, and validation `message` based on `Accept-Language` if you support multiple languages.
- Include `Content-Language` when the message language is not the default.
- Do not translate codes or enum values; clients use them for logic and their own translations.
- If clients need to render their own messages, the stable `code` plus `constraints` is enough; `message` is a convenience.

## Asynchronous errors

For an asynchronous operation, the `202` response is not the final outcome. Put the error in the operation resource:

```json
{
  "id": "op_01J...",
  "status": "failed",
  "error": {
    "type": "https://api.example.com/problems/processing-failed",
    "title": "Processing failed",
    "status": 422,
    "detail": "The uploaded file is not a valid CSV.",
    "request_id": "req_01J..."
  }
}
```

- Do not return a `500` from the initial `202` request because the background work might fail.
- Define how the client learns about the failure: polling the operation, a webhook, or both.
- Keep the same problem object shape inside the operation.

## Anti-patterns

- **Different error shapes per endpoint.** Clients cannot write one error handler.
- **`200 OK` with an error body.** Proxies, retries, and monitoring all treat it as success.
- **Only a human message.** Clients cannot branch reliably on English text.
- **No `type` or code.** Every error looks the same to the client.
- **Echoing the request or full record.** It leaks data and bloats logs.
- **Stack traces in production.** It exposes internals.
- **Using `403` for missing authentication.** Use `401` so clients know to authenticate.
- **Using `409` for every validation failure.** Reserve it for state conflicts.
- **A `Retry-After` that is missing or wrong.** Clients either give up too early or hammer the server.
- **Localized codes.** `code: "邮箱无效"` breaks every non-Chinese client.

## Checklist

- [ ] Errors use RFC 9457 with `application/problem+json`.
- [ ] `type`, `title`, `status`, `detail`, and `instance` are present where applicable.
- [ ] `status` matches the HTTP status; no `200` with an error body.
- [ ] Validation errors use `errors[]` with a pointer/field, a stable `code`, and a message.
- [ ] The error catalog maps type/code to status and retryability.
- [ ] `429`/`503` include `Retry-After`; retry guidance is documented.
- [ ] `401` includes `WWW-Authenticate`; `405` includes `Allow`.
- [ ] Every error includes a safe `request_id`.
- [ ] No stack traces, SQL, secrets, internal paths, or PII in the response.
- [ ] `type`/`code` are locale-independent; messages can be localized.
- [ ] Async failures are represented in the operation resource, not only in the initial response.
