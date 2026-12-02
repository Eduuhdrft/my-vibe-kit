---
name: shadcn-specialist
description: Adds, composes and customizes shadcn/ui components (CLI, cva variants, Radix primitives, forms with react-hook-form + zod, dialogs, tables). Use when building UI from shadcn components. Don't use for theme tokens (tailwind-design-system) or generic React review (react-ui-reviewer).
---

# shadcn-specialist

## Goal
Build UI from owned shadcn components, customized through variants and tokens, keeping Radix accessibility intact.

## Use when
- Adding a component (`npx shadcn@latest add <name>`), creating variants, building forms, dialogs, data tables, command menus.

## Don't use when
- Changing colors/radius/typography globally -> `tailwind-design-system`.
- Next.js data/routing -> `nextjs-expert`.

## Triggers
`components/ui/`, `components.json`, `cva(`, `@radix-ui/*`, `<Form`, `<Dialog`, `shadcn add`.

## Checklist
1. Read `components.json` for aliases/style before adding anything; add components via CLI, not copy-paste from memory.
2. Customize with `cva` variants in `components/ui/*`; feature code composes, it does not fork.
3. Keep Radix behavior: `asChild` for custom triggers, never strip focus/aria props.
4. Forms: `react-hook-form` + `zodResolver`; same zod schema reused server-side.
5. Tables: TanStack Table with server-side pagination for large data.
6. Toasts/dialogs: one provider at root; confirm destructive actions.
7. Keep `components/ui` diff-able against upstream: note local changes in a comment header.

## Example
```tsx
const button = cva("inline-flex items-center rounded-md", {
  variants: { intent: { primary: "bg-primary text-primary-foreground", ghost: "hover:bg-muted" } },
  defaultVariants: { intent: "primary" },
});
```

## Anti-patterns
- Re-implementing a dialog/select that shadcn already provides.
- Inline className overrides in every usage instead of a variant.
- Client-only validation.

## Quality bar
Keyboard-only flow works for every interactive component; no duplicated primitives; variants cover all used styles.
