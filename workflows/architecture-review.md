# Workflow: Architecture Review

Triggered before non-trivial features, new services, schema changes or third-party integrations.

## Steps
1. **Context Gathering** (`researcher`):
   - Map current architecture, constraints, traffic/scale expectations and existing dependencies.
2. **Design & Trade-off Analysis** (`architect`):
   - Evaluate 2–3 viable options including "do nothing / extend existing module".
   - Apply domain specialists (`postgres-specialist`, `firestore-architect`, `api-design-reviewer`, `gemini-specialist`, `mcp-specialist`).
   - Check for overengineering, single points of failure, lock-in and migration path.
3. **Security & Cost Pre-Check** (`security-engineer` + `performance-reviewer`):
   - Verify trust boundaries, data classification, latency budgets and read/token costs.
4. **Decision Record**:
   - Save decision using `templates/adr.md` when architectural impact is long-lived.
   - Produce ordered execution steps (`writing-plans`) before coding begins.
