---
name: firestore-architect
description: Designs Firestore data models, collection hierarchies, denormalization patterns, composite indexes and Firestore security rules. Use when modeling NoSQL collections, designing queries or writing firestore.rules. Don't use for Firebase Auth/Functions/deploy (firebase-specialist) or SQL schemas (postgres-specialist).
---

# firestore-architect

## Goal
Query-driven, cost-predictable Firestore schemas with least-privilege security rules and zero hot-spot bottlenecks.

## Use when
- Designing collections, subcollections, document shapes or denormalization strategies.
- Defining `firestore.indexes.json` or writing/auditing `firestore.rules`.
- Fixing N+1 reads, unbounded queries or 1 MiB / 1 write-per-second limits.

## Don't use when
- Auth, Cloud Functions, Hosting, Storage or deploy -> `firebase-specialist`.
- Relational schemas or SQL -> `postgres-specialist`.

## Triggers
`firestore.rules`, `firestore.indexes.json`, `collection(`, `collectionGroup`, `onSnapshot`, "Firestore model", "security rules".

## Checklist
1. Model from access patterns first: list every screen/API query before picking collections vs subcollections.
2. Keep documents small (< 100 KB typical, hard limit 1 MiB) and avoid unbounded arrays; move growing lists to subcollections.
3. Denormalize read-heavy fields selectively; define the exact owner (Cloud Function or transaction) that keeps copies consistent.
4. Bound every list query with `.limit()`; paginate with cursors (`startAfter`), never `offset`.
5. Avoid hot documents (> 1 write/sec sustained); use distributed counters or sharded docs when needed.
6. Write `firestore.rules` default-deny: validate `request.auth != null`, ownership/role, allowed keys (`keys().hasOnly`), types and field sizes.
7. Never mix client-writable and server-only fields in one rule without `affectedKeys().hasOnly(...)`.
8. Test rules in the Firestore Emulator (`@firebase/rules-unit-testing`) for allow AND deny cases.

## Example
```
match /orgs/{orgId}/projects/{projectId} {
  allow read: if isMember(orgId);
  allow create: if isAdmin(orgId)
    && request.resource.data.keys().hasOnly(['name', 'createdAt', 'createdBy'])
    && request.resource.data.createdBy == request.auth.uid;
  allow update: if isAdmin(orgId)
    && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['name']);
}
```

## Anti-patterns
- `allow read, write: if request.auth != null;` in production.
- Storing entire user/order histories inside a single document array.
- Deep nesting where parent documents don't exist or queries require cross-collection joins on the client.

## Quality bar
Every query has a matching index or single-field path; rules tested against Emulator with explicit deny tests; read/write cost per flow estimated.
