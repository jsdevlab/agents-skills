# API data modeling

A field's name and type are part of the API contract. This reference defines the scalar conventions and structural choices that should be identical across every endpoint.

## Contents

- [One wire convention](#one-wire-convention)
- [IDs](#ids)
- [Timestamps and dates](#timestamps-and-dates)
- [Durations and units](#durations-and-units)
- [Money and decimals](#money-and-decimals)
- [Enums and extensibility](#enums-and-extensibility)
- [Booleans and tri-state values](#booleans-and-tri-state-values)
- [Nullability and absence](#nullability-and-absence)
- [Arrays and maps](#arrays-and-maps)
- [Nested objects and polymorphism](#nested-objects-and-polymorphism)
- [Localization and display fields](#localization-and-display-fields)
- [PII and secrets](#pii-and-secrets)
- [Metadata and extensions](#metadata-and-extensions)
- [Checklist](#checklist)

## One wire convention

Choose one JSON casing (`snake_case` or `camelCase`) and apply it to properties, query parameters, and error codes. Choose one format for each scalar family and document it in the API style guide or OpenAPI components.

The most common failures are not wrong choices; they are mixed choices. A payload with `user_id`, `createdAt`, and `isActive` has three conventions and no contract.

- Treat acronyms as words in field names: `http_url`, not `h_t_t_p_url`; be consistent.
- Avoid field names that collide with common keywords or generated identifiers (`type`, `default`, `class`, `from`); if you must use one, document the generated-name mapping.
- Use one pluralization convention for arrays (`items`, `tags`), not a mix of `item_list` and `items`.
- Require case-insensitive uniqueness: do not expose both `user_id` and `userId`; code generators and case-insensitive clients will collide.

## IDs

- Use an opaque string for public IDs: `"usr_01J8Z..."`, a UUID, or a ULID. Clients should not parse the ID; the format is an implementation detail.
- Do not expose sequential database integers if avoidable. They leak volume, invite enumeration, and make migration hard. If you must expose an integer, document that it is a 64-bit value and that JavaScript clients cannot represent all values exactly.
- Keep the same ID type for the same resource across endpoints. Do not return `"123"` from one endpoint and `123` from another.
- Use separate ID types for separate resources (`user_id`, `order_id`) even when both are strings; this prevents argument swaps in generated clients.
- For external IDs, document the namespace and format (`"stripe_cus_..."`), and do not assume they are globally unique without a provider.
- When a resource has both an internal ID and an external/display ID, name them explicitly (`id` for the API ID, `external_id` for the provider ID).

## Timestamps and dates

- Use RFC 3339 / ISO 8601 strings with an explicit offset. Prefer UTC with `Z`: `"2026-12-04T10:30:00Z"`.
- For an instant, use UTC `Z`. For a zoned local time (scheduling, business hours), return the local date-time plus an IANA `time_zone` field (for example, `"2026-12-04T10:30:00"` and `"America/New_York"`); an offset alone loses DST rules. Document ambiguous and skipped times.
- Use `format: date-time` in OpenAPI and document whether the value is an instant or a zoned local time. Do not mix local time, UTC, and epoch in the same API.
- If you use Unix timestamps, name them with the unit (`created_at_epoch_ms`) and use an integer. A bare `created_at: 1733300000` is ambiguous.
- Use `YYYY-MM-DD` (`format: date`) for calendar dates without a time or timezone. Do not use a date-time when the time is not meaningful.
- Distinguish `created_at`, `updated_at`, and domain times (`published_at`, `expires_at`, `deleted_at`). Do not overload one timestamp for multiple meanings.
- Nullable timestamps are fine when absence is meaningful (`deleted_at: null`); do not use `"0001-01-01"` or `0` as a sentinel.
- Document precision and rounding. If the server truncates to seconds, say so; clients should not assume millisecond precision.

## Durations and units

- Put the unit in the field name: `timeout_ms`, `ttl_seconds`, `size_bytes`, `retention_days`.
- Use ISO 8601 durations (`"P30D"`) only when the duration is genuinely calendar-aware or variable; otherwise an integer with a unit is simpler.
- Do not accept a bare `timeout` or `size` with an implied unit. The unit is part of the contract.
- Be explicit about whether a duration is inclusive, exclusive, or rounded, especially for retention and expiry.

## Money and decimals

- Represent money as integer minor units plus an ISO 4217 currency:

```json
{
  "amount_minor": 1099,
  "currency": "USD"
}
```

- Never use binary floating point for money. `0.1 + 0.2` is not `0.3`, and rounding errors become financial errors.
- If you need arbitrary precision or very large values, use a decimal string with a documented scale: `{"amount": "10.99", "currency": "USD"}`. Do not silently switch between number and string.
- Include the currency with every amount. An amount without a currency is not a monetary value.
- Document minor-unit exponents for non-2-decimal currencies (for example, JPY has 0, KWD has 3). Do not assume two decimals.
- Use the same representation for prices, discounts, taxes, and totals. Do not mix floats and minor units in one payload.
- For percentages and rates, use basis points (`rate_bps: 1250` for 12.5%) or a decimal string. Do not use a binary float for exact rates.
- Define the rounding mode (for example, half-even or half-up) and the stage where it is applied. Line-item totals should reconcile with the order total; document how rounding differences are allocated (largest remainder or a fixed line). State whether prices are tax-inclusive or tax-exclusive.

## Enums and extensibility

- Use stable lowercase strings for enum values: `"active"`, `"pending_review"`. Do not use numeric codes that require a lookup table; do not use localized labels as values.
- Document what an unknown enum value means. Clients should generally tolerate unknown values in responses and render a fallback; servers should reject unknown values in requests unless the field is explicitly open.
- Adding a value to a request enum is usually safe. Adding a value to a response enum can break clients that exhaustively switch on the values; document forward compatibility or use an extensible enum. `x-extensible-enum` is a vendor extension, not a standard OpenAPI keyword, and tools may ignore it; also document the client rule that unknown values must be tolerated.
- Prefer a separate status field or a state machine over encoding multiple states in one string. If states are mutually exclusive, use an enum; if they can combine, use booleans or a set, whichever matches the domain.
- Do not return a human-readable label as the enum value. If clients need a display label, return a code plus a separate localized message or let clients localize.

## Booleans and tri-state values

- Name booleans as predicates: `is_active`, `has_more`, `can_retry`.
- Booleans should not be nullable. A nullable boolean is a tri-state value in disguise; use an enum (`"unknown"`, `"enabled"`, `"disabled"`) or two fields with clear semantics.
- Avoid boolean parameters that change behavior in surprising ways (`include_deleted=true` is fine; `fast=true` is not). Prefer an enum when more than two behaviors exist.

## Nullability and absence

Document three distinct states:

| State | JSON | Meaning |
| --- | --- | --- |
| Absent | key omitted | Not provided, not applicable, or unchanged (PATCH) — define which |
| Null | `"field": null` | Known absence; the value exists conceptually but has no value |
| Empty | `[]`, `""`, `{}` | A present value with zero elements/content |

Rules:

- Do not use `""`, `0`, `-1`, or `"N/A"` as a sentinel for absence. Use `null` or omit the field.
- For `PATCH`, define whether `null` clears a value and omission leaves it unchanged. JSON Merge Patch makes `null` mean remove; if you need to set a literal null, use a different patch format or explicit `clear_*` flags.
- In responses, include the key with `null` when clients need to distinguish "no value" from "field not supported"; omit it when the field is genuinely optional and its absence is unambiguous.
- Do not return `null` for an empty collection; return `[]`.

## Arrays and maps

- Collections are always arrays, even when empty: `"tags": []`. Never use `null` for an empty list.
- Document array ordering. If order is not meaningful, say so; if it is, define the sort and keep it stable.
- Arrays should be homogeneous. A mixed array of strings and objects forces clients to branch on runtime types.
- Use `uniqueItems` when duplicates are invalid. Do not rely on the client to deduplicate silently.
- Use an object with an explicit `additionalProperties` value type for maps. Document keys and value types; do not return an untyped free-form object.
- Do not use a map for a fixed set of known fields. A map is for dynamic keys; known fields belong in the schema.
- Document size limits for arrays and maps; unbounded structures are a denial-of-service risk.

## Nested objects and polymorphism

- Embed a nested object when it is owned by the parent, small, and always needed together. Use an ID or a separate resource when it is independently addressable, large, or permission-controlled.
- Avoid deep nesting. More than two or three levels is usually a sign that the resource boundaries are wrong.
- For polymorphic payloads, use a `oneOf` with a `discriminator` on a stable `type` field:

```json
{
  "type": "card",
  "last4": "4242",
  "exp_month": 12,
  "exp_year": 2028
}
```

- The discriminator values are part of the contract. Treat adding one as a potentially breaking change for clients that exhaustively match.
- Avoid untagged unions for client-facing payloads; clients cannot reliably dispatch on shape alone when fields overlap.
- Do not expose a database polymorphic association (`entity_type` + `entity_id`) unless the API is explicitly generic; model the concrete resources instead.

## Localization and display fields

- Return stable codes for machine logic, not localized strings. A `status: "已取消"` value breaks every non-Chinese client.
- If you return display text, document the locale, fallback, and whether the text is stable enough to store. Prefer returning a message key plus parameters and letting the client localize.
- Use `Accept-Language` / `Content-Language` for localized messages, but keep error codes and enum values locale-independent.
- Do not use localized strings as map keys or identifiers.

## PII and secrets

- Mark write-only fields (`password`, `token`, `secret`) as `writeOnly`; never return them in responses.
- Do not return password hashes, internal tokens, or full payment credentials.
- Minimize PII: return only the fields the client needs. For example, return `last4` and `brand`, not the full card number.
- Redact PII in logs and error details. A validation error should not echo a full secret or personal record.
- Document retention and deletion behavior for personal data where applicable.

## Metadata and extensions

- Use a dedicated `metadata` object for client-defined key-value data, with a constrained value type (usually string) and documented key and size limits.
- Namespace extension keys to avoid collisions (`"acme:internal_id"`).
- Do not let arbitrary top-level fields into the schema; they break strict validation and make contracts ambiguous.
- If you need vendor extensions in the API payload, document them and version them; do not rely on clients ignoring them unless that is a stated contract rule.
- Keep metadata out of the core resource schema unless it is truly generic; a specific field is better than a bag of strings.

## Checklist

- [ ] One casing, one timestamp format, one ID representation, one money representation.
- [ ] Public IDs are opaque strings; the same resource uses one ID type everywhere.
- [ ] Timestamps are RFC 3339 UTC; dates are `YYYY-MM-DD`; units are in field names.
- [ ] Money uses minor units or decimal strings, never floats, and always includes a currency.
- [ ] Enums are stable strings; unknown-value behavior is documented.
- [ ] Booleans are predicates and not nullable; tri-state values use an enum.
- [ ] `null`, omitted, and `[]` have documented meanings.
- [ ] Arrays are homogeneous and bounded; maps have explicit value types.
- [ ] Polymorphism uses a discriminator; no untagged unions for client-facing payloads.
- [ ] Display strings are not used as machine values; secrets are write-only.
