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

## Conditional audit minimums by surface

Apply **only when a surface or trigger already animates** (or when a brief explicitly asks for motion). Do **not** flag un-animated static controls as missing motion. Non-motion accessibility checks (e.g. `focus-visible`, contrast, accessible names) are out of scope for this catalog.

| Family | When motion is present, verify |
|---|---|
| [`PT`](../patterns/page-theme-transitions.md) | `300–500 ms` ceiling, compositor-only (`clip-path`/`opacity`/`transform`), `F1`/`F2` fallback; explicit request if `N`/Tier-3 |
| [`TY`](../patterns/text-typography.md) | Avoid animating layout properties (e.g. `letter-spacing`); `tabular-nums` for changing digits; matching `F0`–`F2` fallback |
| [`BT`](../patterns/buttons.md) | `<= 300 ms` (`~100 ms` simple press), no bounce on everyday controls, compositor-only (no raw `width`/`padding` tween), `F1`/`F2`/`F4` |
| [`CD`](../patterns/cards-drag.md) | Interruptible drag/reorder physics ([`PH-01`](../patterns/physics-techniques.md) when settling), layered opacity shadow, `F1`/`F2` fallback |
| [`NT`](../patterns/notifications-feedback.md) | `<= 300 ms` feedback (error shake `<= 250 ms`, `<= 3` cycles), pause looping indicators off-screen, matching `F0`–`F4` |
| [`TC`](../patterns/toggles-controls.md) | `<= 300 ms`, no bounce unless expressive brief, FLIP/`layoutId` instead of raw `width` tween, `F0`–`F2`/`F5` |
| [`NV`](../patterns/navigation-menus.md) | `150–250 ms` menus/popovers, `scale(0.95)` from trigger origin, compositor-only, `F1`/`F2` fallback |
| [`IC`](../patterns/icons.md) | Pause looping icons off-screen, no bounce unless expressive, explicit request for `GL` (`IC-05`), `F0`–`F4` |
| [`SC`](../patterns/scroll-velocity.md) | Native scroll-driven or `IntersectionObserver` where possible; stagger `30–80 ms` without delaying input; `F0`/`F2`/`F4` |
| [`CU`](../patterns/cursor-experimental.md) | Explicit request + budget for `N`/Tier-3 (`GL`/field effects); pause loops off-screen; `F2`/`F4` fallback |
| [`LQ`](../patterns/liquid-organic.md) | Explicit request + budget for `N`/Tier-3 effects; retain a Tier-1 alternative where feasible; `F1`/`F2`/`F4` |
| [`PH`](../patterns/physics-techniques.md) | Retarget interrupted springs instead of queuing; overshoot/stagger only where situational rule holds; `F1`/`F2`/`F5` |

## Related nodes

- [Reduced-motion fallbacks (`F0`–`F5`)](reduced-motion.md)
- [Pattern families index](../patterns/index.md)
- [Selection checklist](../guides/selection-checklist.md)
- [Audit checklist](../guides/audit-checklist.md)
