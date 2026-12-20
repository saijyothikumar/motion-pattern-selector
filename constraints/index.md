---
type: constraint
aliases: [constraints, selection constraints, priority, motion tiers, gates, defaults]
tags: [motion, constraint, gating, performance]
---

# Selection Constraints

Filter routed candidates with these gates before recommending a pattern. A name match alone is never enough.

## Priority (`A` / `S` / `N`)

- **`A` — Always:** Default guidance. Keep only if it respects the stated rule.
- **`S` — Situational:** Use only when the condition applies; entries marked `[S: expressive only]` require an expressive brief.
- **`N` — Niche:** Requires explicit user request. Canonical niche IDs live inside each family node under [`patterns/`](../patterns/index.md) (not duplicated here). Tier and priority are separate axes: all Tier-3 patterns are niche, and some Tier-2 cursor/repulsion patterns are also niche.

## Motion tier (`1` / `2` / `3`)

- **Tier 1:** Lightweight — typically native CSS, WAAPI, or View Transitions.
- **Tier 2:** Standard — typically a focused API or animation library (e.g. `motion/react`).
- **Tier 3:** Heavy — shaders, GPU filters, or advanced physics. Do not use without explicit approval, a performance budget, and a [reduced-motion fallback](reduced-motion.md).

Motion tier measures implementation weight; it is separate from host-project policy or review-severity tiers.

## Runtime labels

| Label | Expected capability |
|---|---|
| `CSS` / `API` | Browser-native CSS, WAAPI, or View Transitions |
| `JS` / `GES` / `PHY` | JavaScript, gesture, or physics runtime (e.g. `motion/react`) |
| `GL` | WebGL, shader, or SVG-filter effects |

Verify the target project's framework, dependencies, and browser support before selecting a candidate.

## Global gates

- Prefer the project's established tokens and motion conventions if they conflict with a pattern entry.
- Skip animation for high-frequency actions.
- Prefer `transform` and `opacity`; use `clip-path` only when composited.
- Apply the matching [reduced-motion fallback](reduced-motion.md) for every spatial pattern.
- Exclude patterns that fail a gate and state why; never silently present them as safe.
- Before recommending a Tier-3 or niche effect, confirm the request justifies it, check the performance budget, and keep a Tier-1 alternative when feasible.

## Baseline motion defaults

| Surface | Default duration |
|---|---|
| Everyday controls | `<= 300 ms`; simple feedback `~100 ms` |
| Dropdowns, menus, and popovers | `150–250 ms` |
| Page or route transitions | `300–500 ms` |
| Hero or first-run moments | `500–800 ms` maximum |

- Enter: `cubic-bezier(0.23, 1, 0.32, 1)`; exit: `cubic-bezier(0.4, 0, 1, 1)` at ~75% of enter duration.
- Popovers start at `scale(0.95)` with `transform-origin` at the trigger.
- Avoid bounce on everyday controls. Use stagger only when it aids comprehension (`30–80 ms`); never delay input.
- Retarget interrupted springs instead of queuing motion; pause looping animations while off-screen.

## Related nodes

- [Reduced-motion fallbacks (`F0`–`F5`)](reduced-motion.md)
- [Pattern families index](../patterns/index.md)
- [Selection checklist](../guides/selection-checklist.md)
