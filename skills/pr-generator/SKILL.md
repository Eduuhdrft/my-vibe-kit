---
name: pr-generator
description: Generates concise, evidence-backed Pull Request titles and descriptions from git diff and commit history, and creates/updates PRs via gh CLI. Use after checks pass and code is ready for review. Don't use for reviewing code (reviewer / requesting-code-review) or release changelogs (release-process workflow).
---

# pr-generator

## Goal
Produce clear, reviewer-friendly PRs containing only verified facts from the diff and test output.

## Use when
- Branch work is verified (`verification-before-completion`) and ready to open or update a PR.

## Don't use when
- Performing code review -> `reviewer` agent or `requesting-code-review`.
- Tagging/publishing a release -> `workflows/release-process.md`.

## Triggers
"open PR", "create pull request", "generate PR description", `gh pr create`.

## Checklist
1. Inspect `git status`, `git diff <base>...HEAD --stat` and `git log <base>..HEAD --oneline`.
2. Ensure no untracked secrets, debug logs or unrelated edits are staged/committed.
3. Title: imperative, <= 72 chars, follows repo convention (e.g. Conventional Commits if used).
4. Body sections (omit empty ones):
   - **Summary**: 1–3 bullets explaining *why* and *what* changed.
   - **Changes**: grouped by area/module, referencing key files.
   - **Verification**: exact commands run and observed results (never fabricate checks).
   - **Risks / Rollback**: breaking changes, migrations, feature flags, env vars added.
5. Link related issue (`Closes #123`) if known.
6. Confirm checks passed (`verification-before-completion`) before marking PR ready (use `--draft` otherwise).

## Example
```markdown
## Summary
- Add idempotency keys to Stripe webhook handler to prevent duplicate credit grants.

## Verification
- `pnpm vitest run src/webhooks/stripe.test.ts` — 12 passed
- `pnpm tsc --noEmit` — 0 errors
```

## Anti-patterns
- Listing checks you did not actually run.
- Dumping raw `git log` or every touched file without grouping.
- Opening a non-draft PR with failing tests or `TODO` hacks.

## Quality bar
A reviewer understands the intent, blast radius, verification proof and rollback plan in under 60 seconds.
