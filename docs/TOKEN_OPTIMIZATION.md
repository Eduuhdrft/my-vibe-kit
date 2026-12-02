# Token Optimization Guide

Antigravity enforces an aggregate **20,000-token customization budget** shared across all active skills, subagents, workflows and MCP tools, plus a **24 KB** preloaded body cap and **800-line** read ceiling. Keep `my-vibe-kit` fast and cheap by following these rules:

## 1. Progressive Disclosure
- **Always loaded**: only `name` and `description` from YAML frontmatter. Keep `description` <= 250–350 chars so all 25+ skills fit comfortably without eviction.
- **Loaded on demand**: `SKILL.md` body. Target **40–80 lines** per custom skill.
- **Offloaded**: deep reference tables, large schemas or multi-step scripts go in `skills/<name>/references/` or `skills/<name>/scripts/` (never inline in `SKILL.md`).

## 2. Negative Triggers Prevent False Loads
Every skill description ends with `Don't use for <task> (<alternative-skill>).` This stops the agent from loading 3 overlapping skills for 1 task.

## 3. Selective Agent Binding
Agents declare only the `skills:` relevant to their layer in frontmatter:
- `researcher` loads **zero** domain skills by default—pure codebase mapping.
- `frontend-engineer` loads UI/Next.js skills, not Postgres/Firebase backend skills.
- Pass `researcher` summaries (`templates/research-report.md`) to `architect` and implementers instead of re-reading the same files across every agent.

## 4. Zero Generic Filler
Omit advice the model already follows ("write clean variables", "handle errors"). Store only project standards, decision trees, exact commands and non-obvious failure modes.
