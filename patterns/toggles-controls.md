---
type: pattern-family
aliases: [TC, toggles, pills, controls, switches, sliders, sheets]
tags: [motion, surface, control, input]
---

# Toggles, Pills, and Controls (TC)

Switches, segmented controls, tabs, checkboxes, sliders, and bottom sheets.

- Facet: `surface` | Count: 27 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`): none listed in this family

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| TC-01 | Toggle squash | CSS·1 | Thumb counter-phase scale | F1 |
| TC-02 | Toggle elastic slide | JS·1 | Spring thumb translate | F1 |
| TC-03 | Toggle icon morph | JS·2 | SVG path interpolation | F1 |
| TC-04 | Toggle spring bounce | JS·1 | `[S: expressive only]` Overshoot spring | F1 |
| TC-05 | Hold to confirm | GES·1 | Progress ring while pressed (canonical) | F0 |
| TC-06 | Hold-to-unlock | GES·1 | Progress + slider track | F0 |
| TC-07 | Tap pill glide | JS·1 | `motion/react` `layoutId` indicator (canonical) | F1 |
| TC-08 | Sliding segmented control | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| TC-09 | Liquid tab indicator | JS·2 | Spring + radius morph | F1 |
| TC-10 | Active tab bubble | JS·1 | Scale + shadow indicator | F1 |
| TC-11 | Radio button ripple | CSS·1 | Radial expand | F0 |
| TC-12 | Checkbox draw | JS·1 | `stroke-dashoffset` | F1 |
| TC-13 | Checkbox pop | JS·1 | `[S: expressive only]` Scale overshoot | F1 |
| TC-14 | Switch track fill | CSS·1 | Background transition | F0 |
| TC-15 | Slider magnetic snap | GES·2 | Proximity pull to ticks | F1 |
| TC-16 | Slider velocity release | GES·2 | Inertia + snap | F1 |
| TC-17 | Pill-to-panel morph | API·2 | Shared-element expand | F2 |
| TC-18 | Pill-to-card expansion | API·2 | Shared-element expand | F2 |
| TC-19 | FAB morph | API·2 | FAB -> sheet/dialog | F2 |
| TC-20 | Hamburger->X morph | CSS·1 | 3 bars rotate/translate | F1 |
| TC-21 | Expandable search morph | JS·2 | `L4-M12` safe: `motion/react` `layout` / `clip-path` (avoid raw `width` tween) | F1 |
| TC-22 | Drag-to-confirm | GES·1 | Slider threshold | F0 |
| TC-23 | Swipe-to-action | GES·1 | Reveal actions on swipe | F1 |
| TC-24 | Long-press confirmation | GES·1 | Timer + progress ring (variant of TC-05) | F0 |
| TC-25 | Spring-loaded bottom sheet | GES·2 | Drag + spring snap points (canonical) | F2 |
| TC-26 | Animated selection indicator | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| TC-27 | Pull-to-refresh elasticity | GES·2 | Rubber band + spinner | F5 |

## Related nodes

- [Navigation and Menus (`NV`)](navigation-menus.md) — sliding nav indicators (`NV-05`, `NV-15`) and bottom sheets (`NV-11`)
- [Icons (`IC`)](icons.md) — toggle and action icon morphs (`IC-01`, `IC-12`, `IC-13`)
- [Physics and Techniques (`PH`)](physics-techniques.md) — rubber-band and snap physics (`PH-03`, `PH-11`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
