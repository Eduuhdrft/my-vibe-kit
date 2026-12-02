# Prompt: Focused PR / Diff Review

Use to review a branch, commit range or PR without loading unnecessary context.

```text
Act as `reviewer` and review the diff against `main` (`git diff main...HEAD`).
Load only skills matching the changed files (`react-ui-reviewer`, `nextjs-expert`, `api-design-reviewer`, `postgres-specialist`, `bug-hunter`, `performance-reviewer`).
If auth, permissions, uploads, webhooks or rules changed, also run `security-engineer` (`security-reviewer`).

Return:
1. Verdict (`APPROVE` | `REQUEST_CHANGES`)
2. Blockers & High findings (`file:line` + impact + concrete fix)
3. Missing tests or verification gaps
Keep output concise; skip trivial style nits.
```
