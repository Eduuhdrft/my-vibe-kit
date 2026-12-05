# Skills, Agents & Workflows Catalog

## Agents (`agents/`)
| Agent | Mode | Write/Exec | Bound Skills |
| --- | --- | --- | --- |
| `researcher` | Read-only | No | — |
| `architect` | Read-only | No | `brainstorming`, `writing-plans`, `api-design-reviewer`, `postgres-specialist`, `firestore-architect` |
| `frontend-engineer` | Implementer | Yes | `nextjs-expert`, `react-ui-reviewer`, `tailwind-design-system`, `shadcn-specialist`, `frontend-design`, `verification-before-completion` |
| `backend-engineer` | Implementer | Yes | `api-design-reviewer`, `postgres-specialist`, `firebase-specialist`, `firestore-architect`, `gemini-specialist`, `mcp-specialist`, `verification-before-completion` |
| `reviewer` | Read-only | No | `bug-hunter`, `react-ui-reviewer`, `api-design-reviewer`, `performance-reviewer`, `requesting-code-review` |
| `security-engineer` | Read-only | No | `security-reviewer`, `firestore-architect`, `firebase-specialist`, `postgres-specialist` |
| `test-engineer` | Implementer | Yes | `test-driven-development`, `playwright-e2e`, `webapp-testing`, `verification-before-completion` |

## Custom Specialized Skills (`skills/`)
| Skill | Responsibility | Hand-off / Negative Trigger |
| --- | --- | --- |
| `nextjs-expert` | App Router, RSC/Client split, caching, Server Actions | Styling -> `tailwind-design-system`; React bugs -> `react-ui-reviewer` |
| `react-ui-reviewer` | Component state, effects, hooks, a11y, typing review | Visual direction -> `frontend-design`; Next routing -> `nextjs-expert` |
| `tailwind-design-system` | Semantic CSS tokens, `@theme`, dark mode, `cn()` | Component variants -> `shadcn-specialist`; aesthetics -> `frontend-design` |
| `shadcn-specialist` | shadcn CLI, `cva`, Radix primitives, RHF + zod forms | Global tokens -> `tailwind-design-system`; routing -> `nextjs-expert` |
| `firebase-specialist` | Firebase Auth, Cloud Functions, Storage, App Check, Emulators | Firestore schema/rules -> `firestore-architect`; SQL -> `postgres-specialist` |
| `firestore-architect` | Collection design, denormalization, indexes, `firestore.rules` | Auth/Functions/deploy -> `firebase-specialist`; SQL -> `postgres-specialist` |
| `postgres-specialist` | SQL schema, zero-downtime migrations, indexes, RLS, `EXPLAIN` | Firestore -> `firestore-architect`; HTTP contracts -> `api-design-reviewer` |
| `playwright-e2e` | Maintainable Playwright `.spec.ts` suites, fixtures, CI config | Ad-hoc local scripts -> `webapp-testing`; unit tests -> `test-driven-development` |
| `bug-hunter` | Proactive diff/module audit for logic, race & boundary bugs | Live runtime failure -> `systematic-debugging`; OWASP -> `security-reviewer` |
| `pr-generator` | Evidence-backed PR titles/bodies via `gh` | Code review -> `reviewer`; releases -> `workflows/release-process.md` |
| `security-reviewer` | OWASP Top 10, IDOR, injection, SSRF, secrets, headers | Clean code -> `reviewer`; logic bugs -> `bug-hunter` |
| `performance-reviewer` | Measured CWV, bundle size, waterfalls, N+1, memory | SQL indexes -> `postgres-specialist`; React state -> `react-ui-reviewer` |
| `mcp-specialist` | MCP servers (stdio/HTTP), `mcp_config.json`, OAuth, tool budgets | Gemini API calls -> `gemini-specialist`; REST/GraphQL -> `api-design-reviewer` |
| `gemini-specialist` | `@google/genai`, AI SDK, structured outputs, model tiers, caching | MCP protocol -> `mcp-specialist`; agent skills -> `skill-creator` |
| `api-design-reviewer` | REST/GraphQL contracts, status codes, zod, pagination, errors | DB design -> `postgres-specialist`; OWASP audit -> `security-reviewer` |
| `design-craft` | Unified UI direction (`impeccable`) + 9-pass anti-slop polish (`unslop`) | CSS tokens -> `tailwind-design-system`; React state -> `react-ui-reviewer` |

## Upstream Core Skills (`skills/`)
- **anthropics/skills**: `frontend-design`, `webapp-testing`, `skill-creator`
- **obra/superpowers**: `brainstorming`, `writing-plans`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`
- **pbakaus/impeccable**: `impeccable`
- **heydamir/unslop**: `unslop`

## Workflows (`workflows/`) & Prompts (`prompts/`)
- **Workflows**: `feature-development.md`, `bug-fixing.md`, `architecture-review.md`, `security-review.md`, `code-review-process.md`, `release-process.md`
- **Prompts**: `feature-kickoff.md`, `bug-triage.md`, `pr-review.md`, `security-audit.md`, `new-skill-check.md`
