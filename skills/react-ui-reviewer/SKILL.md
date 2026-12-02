---
name: react-ui-reviewer
description: Reviews React/TSX components for state and effect bugs, re-render waste, accessibility, composition and typing. Use when reviewing or refactoring UI components. Don't use for visual/aesthetic direction (frontend-design), Next.js routing/data (nextjs-expert) or full PR review (reviewer agent).
---

# react-ui-reviewer

## Goal
Find correctness, accessibility and maintainability problems in React components, with concrete fixes.

## Use when
- A diff adds/changes `.tsx`/`.jsx` components or hooks.
- A component re-renders too much, flickers or has stale state.

## Don't use when
- Choosing look and feel -> `frontend-design`. Routing/caching -> `nextjs-expert`.
- Measuring bundle/Web Vitals -> `performance-reviewer`.

## Triggers
"review this component", `useEffect`, `useState`, `useMemo`, props drilling, a11y issues, hydration warnings.

## Checklist
1. **State**: single source of truth; derive instead of syncing (`useEffect` that only sets state is a smell).
2. **Effects**: correct deps, cleanup for subscriptions/timers/aborts, no data fetching that belongs on the server.
3. **Keys**: stable IDs, never array index for reorderable lists.
4. **Rendering**: memoize only measured hot paths; no new object/func props into memoized children without reason.
5. **A11y**: semantic elements (`button`, not clickable `div`), labels for inputs, focus management in dialogs, keyboard paths, alt text, color contrast.
6. **Types**: no `any`; props typed narrowly; discriminated unions for variants/states.
7. **Composition**: components < ~150 lines, one responsibility; extract hooks for logic.
8. **States**: loading, empty, error and success all rendered.

## Example
Finding format:
```
[HIGH] UserList.tsx:42 - key={index} on sortable list -> rows keep wrong state after sort. Fix: key={user.id}.
```

## Anti-patterns
- Rewriting the component in your preferred style instead of reporting issues.
- Blanket `useMemo`/`useCallback` everywhere.
- Ignoring keyboard and screen-reader paths.

## Quality bar
Each finding has severity, file:line, impact and fix; no style nitpicks without a rule behind them.
