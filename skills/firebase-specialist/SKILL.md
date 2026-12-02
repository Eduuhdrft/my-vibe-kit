---
name: firebase-specialist
description: Configures and implements Firebase platform pieces - Auth, Cloud Functions, Hosting/App Hosting, Storage, App Check, emulators, Admin vs client SDK, deploy. Use for Firebase setup, auth flows, functions and deployment. Don't use for Firestore data modeling, indexes or security rules design (firestore-architect).
---

# firebase-specialist

## Goal
Secure, emulator-tested Firebase integration with a clean split between client and Admin SDKs.

## Use when
- Initializing Firebase, wiring Auth (providers, session cookies, custom claims).
- Writing Cloud Functions (HTTP, callable, triggers, scheduled), Storage uploads, deploying.

## Don't use when
- Designing collections, queries, indexes or Firestore rules -> `firestore-architect`.
- Relational data -> `postgres-specialist`.

## Triggers
`firebase.json`, `.firebaserc`, `firebase-admin`, `firebase/auth`, `onCall`, `onRequest`, `onDocumentWritten`, `emulators`, `firebase deploy`.

## Checklist
1. Client SDK only in browser code; `firebase-admin` only on server/functions. Never ship service-account JSON.
2. Config via env; secrets via `defineSecret` / Secret Manager, not `.env` committed.
3. Auth: verify ID tokens server-side (`verifyIdToken`/session cookies); roles via custom claims, checked in rules and functions.
4. Functions: idempotent triggers (events can repeat), set region, memory and timeout, validate callable input, return typed errors (`HttpsError`).
5. Enable App Check for public endpoints.
6. Develop and test against the Emulator Suite (`firebase emulators:start`); tests point at emulators.
7. Storage: rules restrict by `request.auth.uid` and content type/size.
8. Deploy per target (`firebase deploy --only functions:name`) and check logs after.

## Example
```ts
export const createInvite = onCall({ region: "southamerica-east1", enforceAppCheck: true }, async (req) => {
  if (!req.auth?.token.admin) throw new HttpsError("permission-denied", "admin only");
  const { email } = InviteSchema.parse(req.data);
  // ...
});
```

## Anti-patterns
- Trusting `uid` sent in the request body.
- Non-idempotent triggers that double-charge or double-send.
- Testing against production projects.

## Quality bar
Emulator tests pass; no Admin SDK or secrets reachable from client bundles; every function checks auth.
