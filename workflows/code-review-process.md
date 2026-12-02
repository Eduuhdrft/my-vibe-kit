# Workflow: Code Review Process

Consistent, fast, low-noise code reviews.

## Pre-conditions (Author)
- Run `verification-before-completion` locally (tests, typecheck, lint, build pass).
- Self-check diff with `bug-hunter` and `requesting-code-review`.
- Keep PRs small and single-purpose.

## Review Steps (`reviewer`)
1. **Intent & Scope**: confirm diff matches plan/issue and has no unrelated edits.
2. **Correctness & Edge Cases** (`bug-hunter`): nullability, concurrency, error paths, boundaries.
3. **Layer Specialists** (load only what matches diff):
   - UI -> `react-ui-reviewer`, `tailwind-design-system`, `shadcn-specialist`
   - Next.js -> `nextjs-expert`
   - API -> `api-design-reviewer`
   - DB -> `postgres-specialist` / `firestore-architect`
   - Perf -> `performance-reviewer`
4. **Tests & Security Handoff**: verify new behavior has tests; escalate auth/secret/input boundary changes to `security-engineer`.

## Output Standard
- Label every comment: `[BLOCKER]`, `[HIGH]`, `[MEDIUM]` or `[NIT]`.
- Include `file:line`, why it matters and a concrete fix.
- Approve immediately once zero blockers remain.
