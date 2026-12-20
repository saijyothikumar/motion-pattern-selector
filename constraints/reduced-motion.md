---
type: constraint
aliases: [reduced motion, fallbacks, F0, F1, F2, F3, F4, F5, a11y]
tags: [motion, constraint, accessibility, reduced-motion]
---

# Reduced-Motion Fallbacks (`F0`–`F5`)

Every spatial pattern requires its listed `F` fallback. Never treat a spatial pattern as `F0`.

| Code | Fallback behavior |
|---|---|
| `F0` | Keep a non-spatial functional state change (color, opacity, or numeric progress). |
| `F1` | Swap instantly; no tween. |
| `F2` | Opacity-only crossfade, `150–200 ms`. |
| `F3` | Opacity plus a subtle translation of at most `8 px`. |
| `F4` | Remove purely decorative motion. |
| `F5` | Keep the functional indicator while cutting amplitude and duration by about half. |

## Related nodes

- [Selection constraints (priority, tiers & gates)](index.md)
- [Selection checklist](../guides/selection-checklist.md)
- [Pattern families index](../patterns/index.md)
