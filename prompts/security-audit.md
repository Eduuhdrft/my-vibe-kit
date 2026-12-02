# Prompt: Security Audit

Use before merging sensitive features or preparing a release.

```text
Act as `security-engineer` using `security-reviewer` (plus `firestore-architect` / `postgres-specialist` if data rules apply) on `<TARGET_PATH_OR_DIFF>`.

Audit for:
- AuthN/AuthZ & IDOR across routes, Server Actions, Cloud Functions and DB rules/RLS
- Injection (SQL, XSS, command, SSRF) & unvalidated inputs
- Secret exposure (`NEXT_PUBLIC_*`, logs, config files)
- Webhooks, uploads, rate limits, cookies and CORS

Output a prioritized findings table with OWASP category, `file:line`, attack path and minimal fix.
```
