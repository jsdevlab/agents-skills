# OpenAPI 3.1 contracts

The OpenAPI document is the machine-checkable form of the API contract. It should be generated from or validated against the implementation, not maintained as an unrelated hand-written artifact.

## Contents

- [OpenAPI 3.1 and JSON Schema 2020-12](#openapi-31-and-json-schema-2020-12)
- [Nullability in 3.1](#nullability-in-31)
- [Numeric bounds in 3.1](#numeric-bounds-in-31)
- [Examples](#examples)
- [Components and $ref](#components-and-ref)
- [readOnly and writeOnly](#readonly-and-writeonly)
- [Required and nullable](#required-and-nullable)
- [Additional properties](#additional-properties)
- [Polymorphism](#polymorphism)
- [Errors in the spec](#errors-in-the-spec)
- [Security](#security)
- [Operation IDs and tags](#operation-ids-and-tags)
- [A complete 3.1 example](#a-complete-31-example)
- [Validation and tooling](#validation-and-tooling)
- [Contract testing](#contract-testing)
- [Anti-patterns](#anti-patterns)
- [Checklist](#checklist)

## OpenAPI 3.1 and JSON Schema 2020-12

OpenAPI 3.1 uses JSON Schema 2020-12 for schemas. Several familiar OpenAPI 3.0 keywords changed or disappeared. Treat a 3.1 document as JSON Schema first and OpenAPI second.

- `openapi: 3.1.0` at the top level.
- `type` can be a string or an array of strings.
- `nullable` is not a 3.1 keyword.
- `exclusiveMinimum`/`exclusiveMaximum` are numbers, not booleans.
- `example` is deprecated in schemas; prefer `examples`.
- `$schema` may appear inside a Schema Object to select the dialect.

## Nullability in 3.1

Do not use `nullable: true` (OpenAPI 3.0 syntax). Use a type array:

```yaml
middle_name:
  type: ["string", "null"]
```

For a nullable reference, use `oneOf`:

```yaml
customer:
  oneOf:
    - $ref: "#/components/schemas/Customer"
    - type: "null"
```

Remember the difference between a nullable field and an optional field:

- `required: [middle_name]` plus `type: [string, "null"]` means the key must exist and may be `null`.
- Omitting `middle_name` from `required` means the key may be absent; the value may also be `null` if the type allows it.

## Numeric bounds in 3.1

In JSON Schema 2020-12, `exclusiveMinimum` and `exclusiveMaximum` are numbers:

```yaml
age:
  type: integer
  minimum: 0
  exclusiveMinimum: 0   # greater than 0
```

Do not write `exclusiveMinimum: true`; that is the OpenAPI 3.0/JSON Schema draft-04 style.

## Examples

- In a Schema Object, use `examples` (an array of example values), not `example`:

```yaml
email:
  type: string
  format: email
  examples: ["ada@example.com"]
```

- On a media type, use the `examples` map with named examples:

```yaml
content:
  application/json:
    schema:
      $ref: "#/components/schemas/User"
    examples:
      ada:
        summary: A typical user
        value:
          id: "usr_01J8Z..."
          email: "ada@example.com"
          status: "active"
```

- Include examples for success and error responses. A schema without an example is harder to review and easier to get wrong.

## Components and $ref

- Put reusable schemas, parameters, responses, headers, and security schemes under `components`.
- Reference them with `$ref`; do not duplicate the same object inline across operations.
- Name components by domain (`User`, `CreateUserRequest`, `UserPage`, `Problem`), not by endpoint.
- Keep request and response schemas separate; do not reuse `User` as a create request.
- Use `allOf` sparingly. Prefer composition of small named schemas over deep inheritance chains.

## readOnly and writeOnly

- `readOnly: true` marks a field that appears in responses but is not accepted in requests (`id`, `created_at`, `updated_at`).
- `writeOnly: true` marks a field accepted in requests but never returned (`password`, `token`).
- A schema containing both read-only and write-only fields must not be used as both a request and a response schema unless the generator handles the distinction. Prefer separate `Create...Request`, `Update...Request`, and response schemas.

## Required and nullable

- `required` means the key must be present, not that the value is non-null.
- A response field that is always present should be `required` even if its value can be `null`.
- A request field that is optional should be absent from `required`; if it can also be explicitly null, the type must allow null.
- Do not mark a field required in a create request just because it is required in the response.

## Additional properties

- Use `additionalProperties: false` for request payloads and internal schemas. This catches typos and prevents accidental mass assignment.
- For public response schemas, a closed schema makes adding a field a schema change; either keep the response permissive or update the schema and treat the addition as a spec change.
- JSON Schema 2020-12 evaluates `additionalProperties` per subschema; a closed base schema with `allOf` rejects properties introduced by siblings. Use `unevaluatedProperties: false` on the composed schema where tooling supports it.
- Use an explicit value schema for maps: `additionalProperties: { type: "string" }`.
- Do not leave `additionalProperties` unspecified when the object is closed; the default is permissive and hides schema drift.
- For a free-form metadata object, define the value type and document key and size limits.

## Polymorphism

Use `oneOf` plus a `discriminator` with a stable `type` property:

```yaml
PaymentMethod:
  oneOf:
    - $ref: "#/components/schemas/CardPayment"
    - $ref: "#/components/schemas/BankTransfer"
  discriminator:
    propertyName: type
    mapping:
      card: "#/components/schemas/CardPayment"
      bank_transfer: "#/components/schemas/BankTransfer"
```

- The discriminator values are part of the contract.
- Each variant should require its discriminator property and constrain it to a single enum value.
- Avoid untagged unions for client-facing payloads; clients cannot dispatch reliably when fields overlap.
- Adding a variant is usually additive for clients that tolerate unknown types; document that behavior.

## Errors in the spec

- Define a reusable `Problem` schema based on RFC 9457.
- Reference it from every error response, with the correct content type (`application/problem+json`).
- Document the status codes each operation can return, including `400`, `401`, `403`, `404`, `409`, `422`, `429`, and `5xx` where applicable.
- Include at least one error example per error class.
- Reusable responses (`components/responses/Problem`, `RateLimited`) keep the spec consistent.

## Security

- Define security schemes under `components/securitySchemes` (`bearerAuth`, `apiKey`, `oauth2`).
- Apply `security` globally or per operation. Use an empty array (`security: []`) to make an operation public.
- Document scopes and the authorization model; do not leave authorization implicit.
- Use `401` for missing/invalid authentication and `403` for insufficient permissions.

## Operation IDs and tags

- Every operation has a unique `operationId`; code generators use it for method names.
- Use a stable, verb-first name (`listUsers`, `createUser`, `getUser`).
- Group operations with tags (`Users`, `Orders`, `Webhooks`).
- Add a `summary` and a `description`; keep the summary short and the description detailed.
- Mark deprecated operations with `deprecated: true`.

## A complete 3.1 example

```yaml
openapi: 3.1.0
info:
  title: Users API
  version: 1.0.0
  description: Manage users.
servers:
  - url: https://api.example.com/v1
paths:
  /users:
    get:
      summary: List users
      operationId: listUsers
      tags: [Users]
      parameters:
        - name: limit
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
        - name: cursor
          in: query
          schema: { type: string }
      responses:
        "200":
          description: A page of users
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/UserPage"
              examples:
                page:
                  value:
                    data:
                      - id: "usr_01J8Z..."
                        email: "ada@example.com"
                        name: null
                        status: "active"
                        created_at: "2026-12-04T10:30:00Z"
                    pagination:
                      next_cursor: null
                      has_more: false
        "400":
          $ref: "#/components/responses/Problem"
        "401":
          $ref: "#/components/responses/Unauthorized"
        "429":
          $ref: "#/components/responses/RateLimited"
    post:
      summary: Create a user
      operationId: createUser
      tags: [Users]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateUserRequest"
      responses:
        "201":
          description: User created
          headers:
            Location:
              schema: { type: string, format: uri-reference }
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
              examples:
                created:
                  value:
                    id: "usr_01J8Z..."
                    email: "ada@example.com"
                    name: null
                    status: "active"
                    created_at: "2026-12-04T10:30:00Z"
        "401":
          $ref: "#/components/responses/Unauthorized"
        "422":
          $ref: "#/components/responses/Problem"

components:
  schemas:
    User:
      type: object
      required: [id, email, status, created_at]
      properties:
        id:
          type: string
          readOnly: true
          description: Opaque user ID (for example, usr_01J8Z...).
          examples: ["usr_01J8Z..."]
        email:
          type: string
          format: email
        name:
          type: ["string", "null"]
        status:
          type: string
          enum: [active, inactive, suspended]
        created_at:
          type: string
          format: date-time
          readOnly: true

    CreateUserRequest:
      type: object
      required: [email]
      properties:
        email:
          type: string
          format: email
        name:
          type: ["string", "null"]
      additionalProperties: false

    UserPage:
      type: object
      required: [data, pagination]
      properties:
        data:
          type: array
          items:
            $ref: "#/components/schemas/User"
        pagination:
          $ref: "#/components/schemas/Pagination"

    Pagination:
      type: object
      required: [next_cursor, has_more]
      properties:
        next_cursor:
          type: ["string", "null"]
        has_more:
          type: boolean

    Problem:
      type: object
      required: [type, title, status]
      properties:
        type:
          type: string
          format: uri
        title:
          type: string
        status:
          type: integer
          minimum: 400
          maximum: 599
        detail:
          type: string
        instance:
          type: string
          format: uri-reference
        request_id:
          type: string
        errors:
          type: array
          items:
            type: object
            required: [code, message]
            properties:
              pointer:
                type: string
              code:
                type: string
              message:
                type: string

  responses:
    Problem:
      description: Problem details
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/Problem"
          examples:
            validation:
              value:
                type: "https://api.example.com/problems/validation-error"
                title: "Validation failed"
                status: 422
                detail: "The request has 1 invalid field."
                instance: "/v1/requests/req_01J..."
                request_id: "req_01J..."
                errors:
                  - pointer: "/email"
                    code: "invalid_format"
                    message: "Must be a valid email address."
    RateLimited:
      description: Rate limit exceeded
      headers:
        Retry-After:
          description: Delay in seconds (this API emits delay-seconds, not an HTTP-date)
          schema: { type: integer, minimum: 0 }
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/Problem"
    Unauthorized:
      description: Authentication required
      headers:
        WWW-Authenticate:
          schema: { type: string }
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/Problem"
    MethodNotAllowed:
      description: Method not allowed
      headers:
        Allow:
          schema: { type: string }
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/Problem"

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []
```

## Validation and tooling

```bash
npx @redocly/cli lint openapi.yaml
npx @stoplight/spectral-cli lint openapi.yaml
npx @stoplight/prism-cli mock openapi.yaml
oasdiff breaking old/openapi.yaml new/openapi.yaml
```

- Redocly lint checks structure, references, and lint rules.
- Spectral enforces custom rules (casing, required examples, error responses).
- Prism serves a mock from the spec so clients can test before the server exists.
- `oasdiff breaking` detects breaking changes between two specs; run it in CI.
- Generate a client or server stub and compile it; a spec that cannot generate code is often under-specified.

## Contract testing

- Validate real responses against the OpenAPI schema in integration tests.
- Use Schemathesis, Dredd, or a generated client to exercise the contract.
- Keep a snapshot of the spec and diff it on every change.
- Make a breaking diff without a version bump fail CI.

## Anti-patterns

- **`nullable: true` in 3.1.** It is an OpenAPI 3.0 keyword; use a type array.
- **Boolean `exclusiveMinimum`.** In 3.1 it is a number.
- **`example` instead of `examples`.** The singular form is deprecated in schemas.
- **Missing `additionalProperties`.** The default is permissive; typos silently pass validation.
- **Reusing the response schema as the create request.** It allows mass assignment of server-managed fields.
- **Inline schemas everywhere.** They drift and cannot be reused by generators.
- **Missing error responses.** Clients cannot see the failure contract.
- **Duplicate or missing `operationId`.** Code generation breaks or produces unstable names.
- **`required` that does not match reality.** Clients trust it; the server violates it.
- **Spec drift.** A hand-written spec that no longer matches the server is worse than no spec.

## Checklist

- [ ] `openapi: 3.1.0` and JSON Schema 2020-12 semantics are used.
- [ ] Nullability uses type arrays, not `nullable: true`.
- [ ] Numeric bounds use numeric `exclusiveMinimum`/`exclusiveMaximum`.
- [ ] Examples exist for success and error responses.
- [ ] Reusable schemas live in `components` and are referenced with `$ref`.
- [ ] Request and response schemas are separate; `readOnly`/`writeOnly` are correct.
- [ ] `required` matches the actual key presence rules.
- [ ] Closed objects use `additionalProperties: false`; maps define their value type.
- [ ] Polymorphism uses `oneOf` plus a discriminator.
- [ ] Error responses use the shared RFC 9457 `Problem` schema.
- [ ] Security schemes and per-operation security are documented.
- [ ] `operationId`, tags, summaries, and deprecated flags are present.
- [ ] Redocly/Spectral lint, Prism mock, and `oasdiff breaking` pass.
- [ ] Contract tests validate real responses against the spec.
