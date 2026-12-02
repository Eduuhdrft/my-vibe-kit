---
name: tailwind-design-system
description: Defines and enforces a Tailwind design system - tokens (color, spacing, radius, type) as CSS variables, theme config, dark mode, cn() utility and consistent class usage. Use when creating/changing theme tokens or cleaning inconsistent styling. Don't use for shadcn component composition (shadcn-specialist) or aesthetic direction (frontend-design).
---

# tailwind-design-system

## Goal
One token source, consumed everywhere through Tailwind utilities, with zero arbitrary values in feature code.

## Use when
- Setting up or changing the theme (colors, typography, spacing, radius, shadows).
- Adding dark mode or brand theming.
- Styling has drifted (arbitrary `[#hex]`, inconsistent spacing).

## Don't use when
- Building/customizing shadcn components -> `shadcn-specialist`.
- Choosing the visual concept -> `frontend-design`.

## Triggers
`tailwind.config.*`, `@theme`, `globals.css`, CSS variables, `dark:`, "design tokens", `cn(`.

## Checklist
1. Detect the Tailwind major (v4 uses CSS-first `@theme`; v3 uses `tailwind.config`). Follow the installed one.
2. Define semantic tokens (`--background`, `--foreground`, `--primary`, `--muted`, `--destructive`, `--ring`) as CSS variables; map them to Tailwind colors.
3. Dark mode by swapping variable values under `.dark` (not by duplicating classes).
4. Use the default spacing/type scale; extend only with named tokens.
5. Provide `cn()` = `clsx` + `tailwind-merge` for conditional classes.
6. Replace arbitrary values in feature code with tokens; allow them only inside design-system files.
7. Use `prettier-plugin-tailwindcss` for class ordering if Prettier exists.

## Example
```css
@theme {
  --color-primary: oklch(0.55 0.2 260);
  --color-primary-foreground: oklch(0.98 0 0);
  --radius-lg: 0.75rem;
}
.dark { --color-primary: oklch(0.7 0.17 260); }
```

## Anti-patterns
- Raw palette classes (`bg-blue-600`) for semantic roles.
- `@apply` re-creating components in CSS.
- Per-component magic numbers (`mt-[13px]`).

## Quality bar
Grep for `\[#` and `-\[\d+px\]` in feature code returns nothing; light/dark both pass contrast AA.
