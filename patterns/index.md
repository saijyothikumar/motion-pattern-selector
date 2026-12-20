---
type: index
aliases: [patterns, pattern index, surface categories, pattern catalog]
tags: [motion, index, patterns, taxonomy]
---

# Pattern Families Index

266 patterns organized into 12 independent family nodes. Route using the [multi-facet routing guide](../guides/routing.md); do not load all 12 files at once.

## Surface families (what changes)

| Prefix | Family node | Count | Niche (`N`) | Route here when… |
|---|---|---:|---|---|
| `PT` | [Page and Theme Transitions](page-theme-transitions.md) | 22 | 3 | A route, page, or theme changes as a whole. |
| `TY` | [Text and Typography](text-typography.md) | 28 | 5 | Text or numerals reveal, swap, count, or animate. |
| `BT` | [Buttons and Magnetic Interactions](buttons.md) | 23 | 0 | A button press, hover, or morph responds. Add `CU` only if a cursor field matters. |
| `CD` | [Cards and Drag](cards-drag.md) | 28 | 6 | A card moves, responds to drag, or changes layout. |
| `NT` | [Notifications and Feedback](notifications-feedback.md) | 22 | 1 | A toast, status, loading, success, error, or progress indicator changes. |
| `TC` | [Toggles, Pills, and Controls](toggles-controls.md) | 27 | 0 | A switch, pill, segmented control, slider, or sheet changes. |
| `NV` | [Navigation and Menus](navigation-menus.md) | 18 | 0 | A menu, nav item, drawer, dock, or command palette changes. |
| `IC` | [Icons and Illustrative Motion](icons.md) | 18 | 1 | An icon or small illustration draws, morphs, or animates. |

## Trigger families (what starts or drives the change)

| Prefix | Family node | Count | Niche (`N`) | Route here when… |
|---|---|---:|---|---|
| `SC` | [Scroll and Velocity](scroll-velocity.md) | 19 | 0 | Scroll progress, viewport entry, or scroll velocity drives motion. |
| `CU` | [Cursor and Experimental](cursor-experimental.md) | 29 | 17 | Pointer position/proximity drives motion, or an experimental effect is requested. |

## Technique families (physical or visual quality)

| Prefix | Family node | Count | Niche (`N`) | Route here when… |
|---|---|---:|---|---|
| `LQ` | [Liquid and Organic](liquid-organic.md) | 20 | 14 | Fluid, gooey, elastic, or metaball aesthetics are explicitly requested. |
| `PH` | [Advanced Physics and Motion Techniques](physics-techniques.md) | 12 | 0 | Interruptible springs, inertia, overshoot, stagger, or gesture physics shape motion. |

## Category overlap rules

- **Target + trigger:** "reveal text while scrolling" matches [TY](text-typography.md) + [SC](scroll-velocity.md), not one or the other.
- **Control + feedback:** A copy button morphing to a checkmark can span [BT](buttons.md), [IC](icons.md), and [NT](notifications-feedback.md). Include another family only when it adds a distinct state or behavior.
- **Input + target:** A magnetic button starts in [BT](buttons.md); add [CU](cursor-experimental.md) only when a cursor field affects nearby controls.
- **Surface + technique:** A dragged card starts in [CD](cards-drag.md); add [PH](physics-techniques.md) only when physics materially shapes the result.
- **Niche is a gate, not a trigger:** Read [selection constraints](../constraints/index.md) before keeping any `N` or Tier-3 candidate.

---

Back to [root index](../index.md) · [routing guide](../guides/routing.md) · [selection checklist](../guides/selection-checklist.md)
