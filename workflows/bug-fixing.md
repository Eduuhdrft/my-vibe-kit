# Workflow: Bug Fixing

Disciplined root-cause resolution. Never guess-patch before reproducing.

## Steps
1. **Reproduce & Investigate** (`researcher` + `systematic-debugging`):
   - Capture exact error, stack trace, input and environment.
   - Trace execution back to root cause (`file:line`), not just the symptom.
2. **Write Failing Regression Test** (`test-engineer` + `test-driven-development`):
   - Create the smallest unit, integration or Playwright test that reproduces the bug.
   - Run it and confirm it **fails for the expected reason**.
3. **Minimal Fix** (`frontend-engineer` / `backend-engineer`):
   - Fix root cause cleanly without unrelated refactors.
   - Check adjacent call sites with `bug-hunter` for the same pattern.
4. **Verify & Security Check** (`verification-before-completion` + `security-reviewer` if auth/input/data boundary touched):
   - Re-run regression test + full affected suite + typecheck/build.
5. **Document & PR** (`pr-generator`):
   - Summarize root cause, regression test and verification output.
