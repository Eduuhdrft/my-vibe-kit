# Skill Creation Protocol

Follow this 6-step gate before adding any new skill to `skills/`.

1. **Inspect existing skills**: read `docs/CATALOG.md` and scan `skills/*/SKILL.md` frontmatter.
2. **Detect overlap**: check if an existing skill already covers >= 50% of the triggers or checklist.
3. **Reuse first**: if an existing skill covers it, stop and use it.
4. **Refactor/extend if close**: if a small gap exists in an existing single-responsibility skill, update that skill (and sharpen its negative triggers) rather than creating a sibling.
5. **Create only with clear ROI**: create a new folder `skills/<name>/SKILL.md` only when:
   - The domain has distinct triggers, tools or failure modes, AND
   - Merging into an existing skill would exceed ~100 lines or blur responsibility.
6. **Document the decision**:
   - Use `templates/skill.md`.
   - Include negative triggers (`Don't use for...`) pointing to adjacent skills.
   - Record the addition and rationale in `docs/CHANGELOG.md`, `docs/CATALOG.md` and `README.md`.
