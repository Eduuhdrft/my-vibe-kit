---
name: bug-hunter
description: Audits diffs or modules proactively to uncover subtle logic, concurrency, edge-case, null-handling and resource-leak bugs before they fail in prod. Use when hunting latent bugs in existing code or diffs. Don't use when investigating an already-occurring runtime failure/test error (systematic-debugging) or security audit (security-reviewer).
---

# bug-hunter

## Goal
Surface high-probability latent bugs with exact reproduction conditions and minimal targeted fixes.

## Use when
- Auditing new or risky code before merge when no failure has been reported yet.
- Investigating intermittent glitches, race conditions or data corruption risks.

## Don't use when
- A concrete bug/test failure is already happening -> `systematic-debugging`.
- Focused on vulnerabilities/OWASP -> `security-reviewer`.
- Focused on React component patterns -> `react-ui-reviewer`.

## Triggers
"find bugs", "audit for edge cases", "race condition check", "why could this break", pre-merge bug hunt.

## Checklist
1. Trace inputs and boundaries: `null`/`undefined`, empty arrays/strings, `0`, `-1`, max ints, unicode, DST/timezones.
2. Check state transitions & concurrency: out-of-order async responses, double submits, non-atomic read-modify-write, missing idempotency keys.
3. Verify error paths: swallowed rejections, partial failures leaving dirty state, missing `finally`/cleanup (streams, timers, listeners, DB connections).
4. Inspect loops & pagination: off-by-one (`<` vs `<=`), infinite retry without backoff/cap, cursor skips on duplicate sort keys.
5. Check type lies: unsafe `as` casts, `JSON.parse` without validation, optional chaining hiding logic bugs.
6. Confirm each suspected bug by pointing to exact lines and a concrete failing input or execution trace.
7. Propose or write a failing regression test before fixing.

## Example
```
[BUG][HIGH] src/lib/credits.ts:34-41
Race: `getBalance()` then `setBalance(bal - cost)` without transaction/atomic decrement.
Trigger: two concurrent requests with balance=10 and cost=8 both pass check -> balance=-6.
Fix: `UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1 RETURNING balance`.
```

## Anti-patterns
- Reporting theoretical issues that cannot happen given upstream invariants.
- Mixing style nitpicks into a bug report.
- Guessing fixes without tracing data flow.

## Quality bar
Every finding includes exact `file:line`, concrete trigger scenario, blast radius and verifiable fix.
