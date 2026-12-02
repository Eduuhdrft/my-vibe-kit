# Workflow: Security Review

Triggered on auth, permissions, payments, webhooks, uploads, DB rules/RLS, AI/MCP integrations or pre-release.

## Steps
1. **Scope Mapping** (`researcher`):
   - List entry points, trust boundaries, auth middleware, data stores, secrets and external calls in the diff.
2. **Audit** (`security-engineer` + `security-reviewer`):
   - Check OWASP Top 10, IDOR/BOLA, injection, SSRF, XSS, CSRF, secret exposure, CORS/CSP and rate limits.
   - If Firestore touched -> run `firestore-architect` rules audit.
   - If Postgres touched -> run `postgres-specialist` RLS & SQL parameterization check.
   - If AI/MCP touched -> verify server-side keys, prompt/tool input validation and SSRF/path guards.
3. **Gate Decision**:
   - `BLOCK` on any CRITICAL or HIGH finding until fixed and re-verified.
   - Add regression tests (`test-engineer`) for auth/denial paths.
4. **Sign-off**:
   - Attach sanitized findings summary and remediation status to PR/release notes.
