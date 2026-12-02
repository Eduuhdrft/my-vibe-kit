# Changelog

All notable changes to `my-vibe-kit` are recorded here.

## [1.0.0] - 2026-12-02
### Added
- **Antigravity Plugin Manifest**: `plugin.json` for direct installation and validation.
- **7 Custom Subagents** (`agents/`): `researcher` (read-only), `architect`, `frontend-engineer`, `backend-engineer`, `reviewer`, `security-engineer`, `test-engineer`.
- **15 Specialized Stack & Quality Skills** (`skills/`): `nextjs-expert`, `react-ui-reviewer`, `tailwind-design-system`, `shadcn-specialist`, `firebase-specialist`, `firestore-architect`, `postgres-specialist`, `playwright-e2e`, `bug-hunter`, `pr-generator`, `security-reviewer`, `performance-reviewer`, `mcp-specialist`, `gemini-specialist`, `api-design-reviewer`, each with triggers, negative triggers, checklists, examples, anti-patterns and quality bars.
- **6 Standard Workflows** (`workflows/`): `feature-development.md` (mandatory 8-stage pipeline), `bug-fixing.md`, `architecture-review.md`, `security-review.md`, `code-review-process.md`, `release-process.md`.
- **5 Reusable Prompts** (`prompts/`): `feature-kickoff.md`, `bug-triage.md`, `pr-review.md`, `security-audit.md`, `new-skill-check.md`.
- **5 Templates** (`templates/`): `skill.md`, `agent.md`, `adr.md`, `research-report.md`, `pr.md`.
- **Governance & Docs** (`docs/`): `GOVERNANCE.md`, `SKILL_CREATION_PROTOCOL.md`, `TOKEN_OPTIMIZATION.md`, `ANTIGRAVITY_SETUP.md`, `CATALOG.md`, `CHANGELOG.md`.

### Removed
- Removed accidental root `my-vibe-kit.zip` artifact from git tracking.

## [0.1.0] - 2026-12-02
### Added
- Initial import of 10 curated upstream skills from `anthropics/skills` and `obra/superpowers`.
