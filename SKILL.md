---
name: motion-pattern-selector
description: Selects or audits motion-pattern IDs for an interface using the UI surface, trigger, available runtime, and motion constraints. Use when planning a specific UI animation or reviewing code that contains motion; skip for static UI work with no motion requested or present.
version: "0.3.0"
---

# Motion Pattern Selector

Match concrete interface motion to verified pattern IDs from this skill's knowledge graph — either to **select** candidates from a brief or to **audit** existing motion in a diff or component. IDs such as `PT-01` are motion patterns, not design-system tokens.

Start at [`index.md`](index.md) if browsing; pick the matching mode below when working.

## Mode A — Select (from a brief)

1. Identify the intended UI surface, user goal, trigger, and visible result from the brief or available interface.
2. Route across applicable facets in [`guides/routing.md`](guides/routing.md). Categories overlap; do not force a single category.
3. Open only the matching family file(s) listed in [`patterns/index.md`](patterns/index.md); never load all 12 family files at once. Treat matches as candidates, not a menu to exhaust.
4. Apply [`constraints/index.md`](constraints/index.md) (priority, tier, runtime, baseline defaults) and [`constraints/reduced-motion.md`](constraints/reduced-motion.md) (`F0`–`F5`).
5. Return the concise checklist format in [`guides/selection-checklist.md`](guides/selection-checklist.md), with a reason for each selected ID and an explicit note when no suitable match exists.

## Mode B — Audit (from a diff or component)

1. Inventory every animated behavior already present (skip static UI with no motion requested or present).
2. Route each behavior via [`guides/routing.md`](guides/routing.md) to only the matching family file(s) in [`patterns/index.md`](patterns/index.md).
3. Check against [conditional audit minimums by surface](constraints/index.md#conditional-audit-minimums-by-surface), global gates, and [`constraints/reduced-motion.md`](constraints/reduced-motion.md) (`F0`–`F5`).
4. Return the table defined in [`guides/audit-checklist.md`](guides/audit-checklist.md).

Do not add motion merely because a pattern can be attached to an existing component. If a necessary input is missing, state the assumption or ask only for the detail that changes selection or audit judgment.
