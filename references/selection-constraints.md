# Selection Constraints

Use these catalog fields to filter candidates after routing. A match on component or effect alone is not enough.

## Priority

**A — Always** — Default guidance. Keep the pattern only if it respects the stated rule.

**S — Situational** — Use only when the stated condition applies; entries marked expressive-only require an expressive brief.

**N — Niche** — Require explicit user request. The list below is the niche-pattern reference for this bundle.

The niche IDs are:

`PT-12`, `PT-13`, `PT-18`; `TY-03`, `TY-04`, `TY-15`, `TY-21`, `TY-27`; `CD-06`, `CD-07`, `CD-08`, `CD-11`, `CD-13`, `CD-20`; `NT-16`; `LQ-01`, `LQ-02`, `LQ-04`, `LQ-05`, `LQ-06`, `LQ-07`, `LQ-10`, `LQ-11`, `LQ-12`, `LQ-13`, `LQ-15`, `LQ-18`, `LQ-19`, `LQ-20`; `IC-05`; `CU-02`, `CU-03`, `CU-04`, `CU-05`, `CU-06`, `CU-08`, `CU-09`, `CU-10`, `CU-11`, `CU-12`, `CU-13`, `CU-16`, `CU-20`, `CU-24`, `CU-26`, `CU-28`, `CU-29`.

Patterns marked `[S: expressive only]` are situational; select them only when the brief explicitly calls for expressive motion. Tier and priority are separate axes: the source marks all Tier-3 patterns as niche, and also marks some Tier-2 cursor/repulsion patterns as niche.

## Motion tier

**Tier 1** — Lightweight, commonly native CSS, WAAPI, or View Transitions.

**Tier 2** — Standard implementation, commonly a focused API or animation library.

**Tier 3** — Heavy implementation such as shaders, GPU effects, or advanced physics. Do not use Tier 3 without explicit approval, a performance budget, and a reduced-motion fallback.

Motion tier describes implementation weight; it is separate from any policy or review-severity tiers a host project may use.

## Runtime

The catalog's implementation labels indicate expected capability: `CSS`/`API` are browser-native options; `JS`/`GES`/`PHY` generally call for JavaScript or gesture/physics support; `GL` indicates WebGL, shader, or SVG-filter effects. Check the actual project's framework, dependencies, and browser support before selecting.

## Reduced-motion fallback

Every spatial pattern needs its listed `F` fallback. Never treat a spatial pattern as `F0`.

| Code | Fallback meaning |
|---|---|
| `F0` | Keep a non-spatial functional state change, such as color, opacity, or numeric progress. |
| `F1` | Swap instantly; no tween. |
| `F2` | Opacity-only crossfade, 150–200 ms. |
| `F3` | Opacity plus a subtle translation of at most 8 px. |
| `F4` | Remove purely decorative motion. |
| `F5` | Keep the functional indicator while cutting amplitude and duration by about half. |

## Global gates

- Prefer the project's established tokens and motion conventions when they conflict with a catalog suggestion.
- Skip animation for high-frequency actions.
- Prefer `transform` and `opacity`; use `clip-path` only when composited.
- Check the user or system reduced-motion preference.
- For a pattern that fails a gate, exclude it and state why; do not silently suggest it as safe.
- Before recommending a Tier-3 or niche effect, confirm the request justifies it, check the performance budget, and retain a Tier-1 alternative when feasible.

## Baseline motion defaults

| Surface | Default duration |
|---|---|
| Everyday controls | At most 300 ms; simple feedback is about 100 ms. |
| Dropdowns, menus, and popovers | 150–250 ms. |
| Page or route transitions | 300–500 ms. |
| Hero or first-run moments | 500–800 ms maximum. |

- Enter with `cubic-bezier(0.23, 1, 0.32, 1)`; exit with `cubic-bezier(0.4, 0, 1, 1)` at about 75% of enter duration.
- Popovers start at `scale(0.95)` with their transform origin at the trigger.
- Avoid bounce on everyday controls. Use stagger only when it aids comprehension (30–80 ms); never delay input.
- Retarget interrupted springs instead of queuing motion; pause looping animation while off-screen.
