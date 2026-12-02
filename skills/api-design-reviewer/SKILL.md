---
name: api-design-reviewer
description: Reviews and designs REST and GraphQL API contracts - resource modeling, status codes, zod validation, pagination, error envelopes, idempotency and versioning. Use when creating or reviewing API routes/resolvers. Don't use for DB schema/SQL tuning (postgres-specialist) or OWASP audit (security-reviewer).
---

# api-design-reviewer

## Goal
Consistent, backward-compatible, well-typed API contracts with predictable error handling and validation.

## Use when
- Designing or reviewing Next.js `route.ts`, Express/Fastify endpoints, Server Actions or GraphQL schemas.
- Reviewing breaking changes, pagination, rate-limit headers or error shapes.

## Don't use when
- SQL/index design -> `postgres-specialist`.
- Deep auth/injection exploit audit -> `security-reviewer`.

## Triggers
`route.ts`, OpenAPI, REST endpoint, GraphQL schema, status codes, pagination, error format, "API design".

## Checklist
1. **Resources & Verbs**: plural nouns (`/v1/projects/{id}`), proper HTTP semantics (`GET` safe, `PUT`/`DELETE` idempotent, `POST` creates with `201` + `Location` or `202` async).
2. **Validation**: validate params, query and body at the boundary with shared `zod` schemas; reject unknown/unexpected fields when appropriate; return `400`/`422` with field-level details.
3. **Uniform Error Envelope**: `{ error: { code, message, details?, requestId } }` — never leak stack traces or internal DB errors.
4. **Pagination & Filtering**: cursor-based for feeds (`limit`, `cursor`, `nextCursor`), hard max `limit` (e.g. 100); avoid unbounded `GET /items`.
5. **Idempotency & Concurrency**: support `Idempotency-Key` on payment/create mutations; use `ETag` / `If-Match` or version fields for optimistic concurrency.
6. **Compatibility**: additive changes only in existing versions; deprecate with `Sunset`/`Deprecation` headers before breaking.
7. **Observability**: correlate with `X-Request-Id`, log structured method/route/status/duration.

## Example
```ts
// Consistent error response helper
return NextResponse.json(
  { error: { code: "VALIDATION_ERROR", message: "Invalid payload", details: parsed.error.flatten() } },
  { status: 422 }
);
```

## Anti-patterns
- Returning `200 OK` with `{ ok: false, error: "..." }`.
- Unbounded list endpoints returning thousands of rows.
- Exposing raw ORM models (leaking internal columns like `passwordHash` or `deletedAt`).

## Quality bar
Explicit DTOs in/out, boundary validation, bounded lists, uniform error format and documented breaking-change impact.
