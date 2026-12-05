# my-vibe-kit

A lean, versioned, token-efficient **Antigravity** engineering ecosystem of specialized **Skills**, **Subagents**, **Workflows**, **Prompts**, and **Templates**.

Built to maximize delivery speed and code quality while keeping context windows small through progressive disclosure, strict single-responsibility skills, and negative triggering.

## Repository Structure

```text
/
├── agents/          # 7 specialized Antigravity subagents (researcher, architect, engineers, reviewers)
├── skills/          # 25 focused skills (15 custom stack/quality + 10 curated upstream)
├── workflows/       # 6 standard engineering workflows (feature delivery, bugs, reviews, release)
├── prompts/         # 5 reusable, token-efficient starter prompts
├── templates/       # Templates for new skills, agents, ADRs, research reports and PRs
├── docs/            # Governance, skill creation protocol, token optimization, setup & changelog
├── plugin.json      # Antigravity plugin manifest
└── README.md
```

## Mandatory Feature Pipeline

Every new feature follows [`workflows/feature-development.md`](workflows/feature-development.md):

```text
Research → Architecture Review → Implementation → Code Review → Test Generation → Security Review → Documentation → PR Generation
```

## Quick Install in Antigravity

Install directly as a plugin:

```bash
agy plugin install https://github.com/Eduuhdrft/my-vibe-kit
```

Or selectively load skills/agents in `~/.gemini/config/` or `.agents/` — see [`docs/ANTIGRAVITY_SETUP.md`](docs/ANTIGRAVITY_SETUP.md).

## Agents (`agents/`)

| Agent | Role | Modifies Code | Primary Skills |
| --- | --- | --- | --- |
| `researcher` | Codebase & architecture investigation | Never (read-only) | — |
| `architect` | Design, trade-offs, anti-overengineering | No (read-only) | `brainstorming`, `writing-plans`, `api-design-reviewer`, `postgres-specialist`, `firestore-architect` |
| `frontend-engineer` | Next.js, React, TypeScript, Tailwind, shadcn/ui | Yes | `nextjs-expert`, `react-ui-reviewer`, `tailwind-design-system`, `shadcn-specialist`, `frontend-design` |
| `backend-engineer` | Node.js, REST/GraphQL, Postgres, Firebase, Gemini, MCP | Yes | `api-design-reviewer`, `postgres-specialist`, `firebase-specialist`, `firestore-architect`, `gemini-specialist`, `mcp-specialist` |
| `reviewer` | Clean code, bug hunting, contracts, perf review | No (read-only) | `bug-hunter`, `react-ui-reviewer`, `api-design-reviewer`, `performance-reviewer`, `requesting-code-review` |
| `security-engineer` | OWASP Top 10, authn/authz, secrets, API/DB security | No (read-only) | `security-reviewer`, `firestore-architect`, `firebase-specialist`, `postgres-specialist` |
| `test-engineer` | Vitest, Jest, Playwright E2E, TDD | Yes | `test-driven-development`, `playwright-e2e`, `webapp-testing`, `verification-before-completion` |

## Skills (`skills/`)

### Stack & Quality Skills (16)
- **Frontend & Design**: `nextjs-expert`, `react-ui-reviewer`, `tailwind-design-system`, `shadcn-specialist`, `design-craft`
- **Backend & Data**: `firebase-specialist`, `firestore-architect`, `postgres-specialist`, `api-design-reviewer`
- **AI & Protocol**: `gemini-specialist`, `mcp-specialist`
- **Quality, Security & Delivery**: `playwright-e2e`, `bug-hunter`, `security-reviewer`, `performance-reviewer`, `pr-generator`

### Curated Upstream Skills (12)
- [`anthropics/skills`](https://github.com/anthropics/skills): `frontend-design`, `webapp-testing`, `skill-creator`
- [`obra/superpowers`](https://github.com/obra/superpowers): `brainstorming`, `writing-plans`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`
- [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable): `impeccable`
- [`heydamir/unslop`](https://github.com/heydamir/unslop): `unslop`

See [`docs/CATALOG.md`](docs/CATALOG.md) for the full skill boundary and hand-off matrix.

## External Requirements (Optional)

- **Unslop (`snapshot.mjs`, `story.mjs`)**: Node.js 22+, Playwright (for URL snapshots/renders), and `ffmpeg` (only when rendering MP4 story videos).
- **Impeccable (`scripts/impeccable`)**: Optional native `impeccable-engine` binary for automated context/screenshot commands (works without it in fallback mode).

## Workflows, Prompts & Templates

- **Workflows**: [`feature-development`](workflows/feature-development.md), [`bug-fixing`](workflows/bug-fixing.md), [`architecture-review`](workflows/architecture-review.md), [`security-review`](workflows/security-review.md), [`code-review-process`](workflows/code-review-process.md), [`release-process`](workflows/release-process.md)
- **Prompts**: [`feature-kickoff`](prompts/feature-kickoff.md), [`bug-triage`](prompts/bug-triage.md), [`pr-review`](prompts/pr-review.md), [`security-audit`](prompts/security-audit.md), [`new-skill-check`](prompts/new-skill-check.md)
- **Templates**: [`skill`](templates/skill.md), [`agent`](templates/agent.md), [`adr`](templates/adr.md), [`research-report`](templates/research-report.md), [`pr`](templates/pr.md)

## Governance & Token Efficiency

- Never create a duplicate skill: follow [`docs/SKILL_CREATION_PROTOCOL.md`](docs/SKILL_CREATION_PROTOCOL.md).
- Keep skills small and negative-triggered: see [`docs/TOKEN_OPTIMIZATION.md`](docs/TOKEN_OPTIMIZATION.md) and [`docs/GOVERNANCE.md`](docs/GOVERNANCE.md).
- Track all ecosystem updates in [`docs/CHANGELOG.md`](docs/CHANGELOG.md).

## Licenses

Upstream skills retain their original licenses (`anthropics-LICENSE`, `superpowers-LICENSE`, `skills/impeccable/LICENSE`, `skills/impeccable/NOTICE.md`, `skills/unslop/LICENSE`). Verify license terms before redistributing.

- Impeccable por Paul Bakaus (Apache 2.0) - https://github.com/pbakaus/impeccable
- Unslop por Damir Sokolovsky (@heydamir) (CC BY 4.0) - https://github.com/heydamir/unslop
