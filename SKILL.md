---
name: motion-pattern-selector
description: Selects relevant motion-pattern IDs from an interface brief using the UI surface, trigger, available runtime, and motion constraints. Use when planning or reviewing a specific UI animation; skip for static UI work with no motion request.
---

# Motion Pattern Selector

Turn a concrete motion request into a small, justified checklist of candidate pattern IDs from the bundled catalog. IDs such as `PT-01` are motion patterns, not design-system tokens.

## Selection workflow

1. Identify the intended UI surface, user goal, trigger, and visible result from the brief or available interface.
2. Route by all applicable facets in [the routing guide](references/routing.md). Categories overlap; do not force a single category.
3. Search only the matching category table in [the pattern catalog](references/pattern-catalog.md); do not load or enumerate the whole catalog. Treat matches as candidates, not a menu to exhaust.
4. Apply [the selection constraints](references/selection-constraints.md): requested intent, runtime availability, priority, motion tier, performance, and reduced-motion fallback.
5. Return the concise checklist format defined in [the selection checklist](references/selection-checklist.md). Include a reason for each selected ID and state when there is no suitable match.

Do not add motion merely because a pattern can be attached to an existing component. If a necessary input is missing, state the assumption or ask only for the detail that changes selection.

