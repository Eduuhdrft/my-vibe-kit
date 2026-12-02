# Prompt: Bug Triage & Fix

Use for runtime failures, regressions or flaky tests.

```text
Follow `workflows/bug-fixing.md` for this bug:
- Symptom / Error: <ERROR_OR_BEHAVIOR>
- Reproduction steps: <STEPS>

Rules:
1. Investigate root cause first (`researcher` + `systematic-debugging`)—do not patch blindly.
2. Write a failing test (`test-driven-development`) that reproduces the failure before changing implementation.
3. Apply the minimal fix and verify with exact test output (`verification-before-completion`).
```
