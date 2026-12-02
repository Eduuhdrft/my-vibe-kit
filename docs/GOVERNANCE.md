# Ecosystem Governance

Permanent rules for maintaining `my-vibe-kit` as a lean, versioned engineering knowledge base.

## Core Principles
1. **No temporary knowledge**: learnings, recurring fixes, architectural conventions and reusable prompts belong in this repo—never left ephemeral in chat.
2. **Every Skill has structure**: Goal, Use when, Don't use when, Triggers, Checklist, Example, Anti-patterns, Quality bar.
3. **Single responsibility**: one skill = one domain/layer. Prefer composition of 2 small skills over 1 bloated skill.
4. **Strict reuse before creation**: follow `docs/SKILL_CREATION_PROTOCOL.md` before adding anything to `skills/`.
5. **Read-only investigation & review**: `researcher`, `architect`, `reviewer` and `security-engineer` must not edit product code directly during investigation/review gates.
6. **Mandatory feature pipeline**: `workflows/feature-development.md` governs all new features (`Research -> Architecture Review -> Implementation -> Code Review -> Test Generation -> Security Review -> Documentation -> PR Generation`).

## Continuous Maintenance Checklist
On every repository update:
- [ ] Verify no duplicate or overlapping skills (`docs/CATALOG.md`).
- [ ] Prune obsolete instructions or deprecated framework patterns.
- [ ] Ensure every skill `SKILL.md` stays concise (< 120 lines for custom skills; < 500 lines max per Antigravity standard) and has explicit negative triggers.
- [ ] Update `docs/CATALOG.md` and `README.md` if skills, agents, workflows or prompts changed.
- [ ] Append an entry to `docs/CHANGELOG.md`.
