# Workflow: Release Process

Safe, repeatable production release and verification flow.

## Steps
1. **Freeze & Diff Audit**:
   - Inspect commits since last tag (`git log <last-tag>..HEAD --oneline`).
   - Confirm all PRs passed Code Review + Security Review.
2. **Full Verification** (`verification-before-completion` + `test-engineer`):
   - Run full unit, integration, Playwright E2E, typecheck and production build on clean state.
3. **Database / Migration Readiness**:
   - Verify migrations (`postgres-specialist`) are expand-safe and backward-compatible with currently running code.
   - Verify Firebase/Firestore rules & indexes (`firebase-specialist`, `firestore-architect`) deploy before/with code as required.
4. **Env & Secrets Check**:
   - Confirm new env vars/secrets exist in target environment (never committed).
5. **Changelog & Tag**:
   - Update `CHANGELOG.md` (and `README.md` if public capabilities changed).
   - Tag release (`vX.Y.Z`) and deploy.
6. **Post-Deploy Smoke Check**:
   - Verify health checks, critical routes, error logs and rollback command readiness.
