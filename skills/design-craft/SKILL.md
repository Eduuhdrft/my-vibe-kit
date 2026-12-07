---
name: design-craft
description: "Unified UI design and anti-slop polish skill combining Impeccable (art direction, surface modes, heuristic critique) with Unslop (9-pass craft refinement: spacing, color, icons, copy, type, layout, details, visuals, motion). Use when designing or refactoring any web interface to eliminate generic AI templates and achieve intentional, domain-authentic craft. Not for backend-only tasks."
license: MIT
---

# Design Craft (Impeccable + Unslop)

Unified design workflow combining **Impeccable** (direction, modes, critique) and **Unslop** (9-pass execution).

## Workflow

1. **Diagnose & Set Direction (from Impeccable + Unslop)**
   - Identify the **Surface Mode** (`Operate` for dashboards/ERPs/tools, `Persuade` for landing/marketing, `Read` for docs, `Experience` for showcases).
   - Write the 5-line Direction: **Product**, **Character** (2–3 concrete words, never "clean/modern/sleek"), **World** (material & place), **Moments** (1–2 rich focal points), **Signature** (1 consistent product detail).
   - Audit existing UI for AI slop: purple/blue gradients, glowing cards, emoji labels, generic icons, uneven spacing, hype copy, or mismatched domain metaphors.

2. **Execute in 9 Ordered Passes (from Unslop)**
   1. **Spacing:** strict 4px grid; consistent row heights & card padding; group proximity.
   2. **Color:** one tinted neutral ramp; quiet chrome; 1 intentional accent; semantic colors muted and purposeful.
   3. **Icons:** unified line/stroke set (`16–18px`), zero decorative emojis, domain-authentic custom SVGs where needed.
   4. **Copy:** plain, domain-specific labels; sentence case; no exclamation marks or hype.
   5. **Type:** 1–2 intentional font families; hierarchy via size & color rather than heavy weights; `tabular-nums` for metrics.
   6. **Layout:** clear visual hierarchy; scanability first in `Operate` surfaces.
   7. **Details:** crisp hairlines, aligned columns, thoughtful empty/loading/error states.
   8. **Visuals:** domain-authentic imagery or SVG craft in the 1–2 chosen Moments.
   9. **Motion:** subtle, purposeful transitions (`150–250ms`), zero gratuitous pulsing.

3. **Verify & Critique (from Impeccable)**
   - Inspect rendered output at desktop and mobile viewports.
   - Reference [`../impeccable/SKILL.md`](../impeccable/SKILL.md) for deep heuristic critiques/audits and [`../unslop/SKILL.md`](../unslop/SKILL.md) for exact token tables and slop signs.
