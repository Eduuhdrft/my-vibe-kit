# Workflow: Feature Development

Mandatory end-to-end delivery pipeline for new features. Never skip gates; scale effort to blast radius.

## Pipeline

```
1. Research
   ↓
2. Architecture Review
   ↓
3. Implementation
   ↓
4. Code Review
   ↓
5. Test Generation
   ↓
6. Security Review
   ↓
7. Documentation
   ↓
8. PR Generation
```

## Stage Contracts

| Stage | Owner | Skills Loaded | Exit Gate |
| --- | --- | --- | --- |
| 1. Research | `researcher` | — | Investigation report with exact `file:line` refs, deps and unknowns. No code edits. |
| 2. Architecture Review | `architect` | `brainstorming`, `writing-plans`, domain schema/API skills | Approved design + ordered implementation plan; trade-offs & risks documented; zero overengineering. |
| 3. Implementation | `frontend-engineer` / `backend-engineer` | Stack-specific skills only (`nextjs-expert`, `postgres-specialist`, etc.) | Plan implemented cleanly; typecheck, lint and build pass locally. |
| 4. Code Review | `reviewer` | `bug-hunter`, `react-ui-reviewer`, `api-design-reviewer`, `performance-reviewer`, `requesting-code-review` | Verdict `APPROVE`; zero unresolved Blockers/High findings. |
| 5. Test Generation | `test-engineer` | `test-driven-development`, `playwright-e2e`, `verification-before-completion` | Unit, integration and E2E specs added/passing; exact test command output captured. |
| 6. Security Review | `security-engineer` | `security-reviewer`, `firestore-architect` / `postgres-specialist` (if rules/RLS touched) | Security Gate `PASS`; zero unmitigated CRITICAL/HIGH OWASP findings. |
| 7. Documentation | Implementer | — | Relevant README, API docs, env examples, `CHANGELOG.md` and skill/architecture docs updated. |
| 8. PR Generation | Implementer | `pr-generator`, `verification-before-completion` | Clean diff; PR title <= 72 chars with summary, verified checks and rollback notes. |

## Token Optimization Rules
- Pass only the Researcher's compact report forward—not raw full-file dumps.
- Load only the skills matching touched layers (e.g. don't load `firebase-specialist` on a pure Postgres change).
- Run independent reviews (e.g. Stage 4 & Stage 6 when implementation + tests are ready) in parallel if appropriate, then re-verify after fixes.
