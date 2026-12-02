# Prompt: Pre-Skill Creation Audit

Use before creating any new skill to prevent duplication and bloat.

```text
I want to add capability: <CAPABILITY>.
Follow `docs/SKILL_CREATION_PROTOCOL.md`:
1. Inspect existing `skills/` and `docs/CATALOG.md` for overlap.
2. Decide: REUSE existing skill | EXTEND/REFACTOR existing skill | CREATE new skill (only if clearly distinct).
3. If creating, follow `templates/skill.md` and `skill-creator`, keep `SKILL.md` <= 80 lines, include explicit negative triggers, and update `docs/CATALOG.md`, `README.md` and `docs/CHANGELOG.md`.
```
