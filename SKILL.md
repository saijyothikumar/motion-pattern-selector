---
name: motion-pattern-selector
description: Selects relevant motion-pattern IDs from an interface brief using the UI surface, trigger, available runtime, and motion constraints. Use when planning or reviewing a specific UI animation; skip for static UI work with no motion request.
version: "0.2.0"
---

# Motion Pattern Selector

Turn a concrete motion request into a small, justified checklist of candidate pattern IDs from this skill's knowledge graph. IDs such as `PT-01` are motion patterns, not design-system tokens.

Start at [`index.md`](index.md) if browsing; follow the workflow below directly when selecting patterns.

## Selection workflow

1. Identify the intended UI surface, user goal, trigger, and visible result from the brief or available interface.
2. Route across applicable facets in [`guides/routing.md`](guides/routing.md). Categories overlap; do not force a single category.
3. Open only the matching family file(s) listed in [`patterns/index.md`](patterns/index.md); never load all 12 family files at once. Treat matches as candidates, not a menu to exhaust.
4. Apply [`constraints/index.md`](constraints/index.md) (priority, tier, runtime, baseline defaults) and [`constraints/reduced-motion.md`](constraints/reduced-motion.md) (`F0`–`F5`).
5. Return the concise checklist format in [`guides/selection-checklist.md`](guides/selection-checklist.md), with a reason for each selected ID and an explicit note when no suitable match exists.

Do not add motion merely because a pattern can be attached to an existing component. If a necessary input is missing, state the assumption or ask only for the detail that changes selection.
