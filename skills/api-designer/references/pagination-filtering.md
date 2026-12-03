# Pagination, filtering, and sorting

Collections grow. An endpoint that returns a bare array today becomes a breaking change when it needs a limit tomorrow. Pagination, filtering, and sorting are part of the initial schema, not an optimization added later.

## Contents

- [Always paginate](#always-paginate)
- [Choose a strategy](#choose-a-strategy)
- [Cursor pagination](#cursor-pagination)
- [Offset and page pagination](#offset-and-page-pagination)
- [Response shape](#response-shape)
- [Limits and validation](#limits-and-validation)
- [Stable ordering](#stable-ordering)
- [Filtering](#filtering)
- [Sorting](#sorting)
- [Totals](#totals)
- [Edge cases](#edge-cases)
- [Checklist](#checklist)

## Always paginate

Every endpoint that returns a collection is paginated. There is no "small enough" exception for a public API; small tables grow, and a client that assumes unbounded results will break when they do.

- A default limit applies when the client sends none.
- A maximum limit is enforced; values above it are rejected, not silently clamped, unless you document clamping.
- The response tells the client whether more results exist and how to fetch them.

## Choose a strategy

| Strategy | Use when | Avoid when |
| --- | --- | --- |
| Cursor | Large or changing datasets, feeds, infinite scroll | You need random page access |
| Keyset | Simple indexed ordering (`id`, `created_at`) | Multi-field sorting is common |
| Offset | Small, stable datasets; admin tables that need page numbers | Deep offsets or real-time data |
| Page number | Web UIs that need "page 3 of 150" | Large datasets; unstable data |

Cursor is the default for public collection endpoints. Offset is acceptable for internal or small datasets where random access and a total count matter.

## Cursor pagination

Request:

```http
GET /v1/users?limit=20&cursor=eyJjcmVhdGVkX2F0IjoiMjAyNi0xMi0wNFQxMDozMDowMFoiLCJpZCI6InVzcl8wMUo4WiJ9
```

Response:

```json
{
  "data": [
    { "id": "usr_01J8Z...", "email": "ada@example.com" }
  ],
  "pagination": {
    "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMi0wNFQxMDozMDowMFoiLCJpZCI6InVzcl8wMUo5QSJ9",
    "has_more": true
  }
}
```

Rules:

- The cursor is opaque to clients. It may encode the last sort key, a unique tiebreaker, and a snapshot/filter fingerprint. Base64 is encoding, not security; sign or encrypt it if clients must not tamper with it.
- `next_cursor` is `null` on the last page; `has_more` is `false`. Always include the key so clients have one shape to parse.
- The cursor must include every sort field plus a unique tiebreaker. Without the tiebreaker, equal sort keys can be skipped or duplicated.
- Define cursor expiry and behavior for an invalid or expired cursor: `400` with a typed error is the safest default.
- Do not expose internal database offsets or raw IDs in the cursor unless your contract explicitly allows it.
- The first page is requested with no cursor. Do not require `cursor=null` or an empty cursor.

## Offset and page pagination

Request:

```http
GET /v1/users?offset=40&limit=20
GET /v1/users?page=3&per_page=20
```

Response:

```json
{
  "data": [...],
  "pagination": {
    "offset": 40,
    "limit": 20,
    "total": 150,
    "has_more": true
  }
}
```

- Offset pagination is simple but degrades with deep offsets and can skip or duplicate items when data changes. Use it only when those trade-offs are acceptable.
- Define whether `total` is exact, estimated, or omitted.
- An out-of-range offset should return an empty page (`200`) or `404`, consistently; do not return a partial page with a misleading `has_more`.
- Page numbers are a presentation over offset; document the conversion (`offset = (page - 1) * per_page`).

## Response shape

Use one pagination object across every collection:

```json
{
  "data": [ ... ],
  "pagination": {
    "next_cursor": "eyJ...",
    "has_more": true
  }
}
```

For offset pagination, include the fields the client needs to compute the next page:

```json
{
  "data": [ ... ],
  "pagination": {
    "offset": 40,
    "limit": 20,
    "total": 150,
    "has_more": true
  }
}
```

- Do not return pagination metadata in HTTP headers only; body metadata is easier to type and test. `Link` headers are a useful supplement, not a replacement.
- Do not put pagination fields inside each item.
- Keep `pagination` stable across endpoints; a client should not need a different parser per resource.

## Limits and validation

- Default limit: usually 20–50.
- Maximum limit: usually 100–1000; choose based on payload size and database cost.
- Minimum limit: 1; reject zero or negative values.
- Reject `limit` above the maximum with a `400`/`422` validation error and a message that states the allowed range. Do not silently clamp unless clamping is documented.
- Bound cursor length and reject malformed cursors before decoding expensive data.
- Bound filter and sort parameter counts to prevent abuse.

## Stable ordering

Pagination without a deterministic order is broken. Always sort by a unique tiebreaker:

- `(created_at DESC, id DESC)` for feeds.
- `(name ASC, id ASC)` for alphabetical lists.
- For keyset pagination, the `WHERE` clause must match the `ORDER BY` exactly, including the tiebreaker.

If the client can choose a sort, always append the unique tiebreaker server-side. Do not let the client remove it.

## Filtering

- Use flat parameters for simple filters: `?status=active&role=admin`.
- Use a documented bracket syntax for operators and nested fields: `?filter[created_at][gte]=2026-01-01`.
- Define the supported operators (`eq`, `ne`, `gte`, `lte`, `in`, `contains`) and their encoding.
- Whitelist filterable fields. Never interpolate a filter field or operator into SQL; map it to a known column/expression.
- Apply filters before pagination, and make the cursor include the filter/sort fingerprint so a cursor from a different query is rejected.
- Define behavior for repeated parameters (`?tag=a&tag=b`): AND, OR, or reject; do not leave it ambiguous.
- Document null filters (`?status=null` vs `?status=`), and prefer an explicit operator if both are needed.

## Sorting

- Pick one syntax: `sort=-created_at,id` or `sort=created_at&order=desc`. Do not support both unless one is deprecated.
- Document the default sort and the allowed fields.
- Whitelist sortable fields; unknown fields are a `400`.
- Always append a unique tiebreaker.
- Define null ordering (`NULLS FIRST`/`NULLS LAST`) if nullable sort fields are allowed.

## Totals

- `total` is useful for page-number UIs and "150 results" labels, but it can be expensive and inaccurate on changing data.
- For cursor pagination, omit `total` by default; offer `include_total=true` if the client truly needs it.
- If you return an estimate, label it as such (`total_estimate`) and document its accuracy.
- Do not compute a count on every request if the UI does not need it.

## Edge cases

- **Empty collection**: `data: []`, `has_more: false`, `next_cursor: null`.
- **Last page**: `data` may be non-empty; `has_more: false`; `next_cursor: null`.
- **Invalid cursor**: `400`/`422` with a typed error; do not silently return the first page.
- **Expired cursor**: a typed error with a retry-from-start hint.
- **Cursor from a different filter/sort**: reject with `400`; do not return a confusing page.
- **Offset beyond the end**: empty page or `404`, consistently.
- **Duplicate sort keys**: the unique tiebreaker prevents skipped/duplicated items.

## Checklist

- [ ] Every collection endpoint is paginated with a default and maximum limit.
- [ ] The strategy is documented and appropriate for the dataset.
- [ ] Cursor is opaque, includes the sort key and a unique tiebreaker, and has a defined expiry/error behavior.
- [ ] Response uses one `pagination` shape across endpoints; `next_cursor` is always present and `null` on the last page.
- [ ] Sorting is whitelisted and always has a unique tiebreaker.
- [ ] Filters are whitelisted, documented, and applied before pagination.
- [ ] Totals are exact or explicitly estimated/optional.
- [ ] Empty, last-page, invalid-cursor, and out-of-range cases are defined.
