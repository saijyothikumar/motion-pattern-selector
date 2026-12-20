---
type: pattern-family
aliases: [NT, notifications, feedback, toasts, progress, status]
tags: [motion, surface, feedback, status]
---

# Notifications and Feedback (NT)

Toasts, status pills, loading indicators, progress rings, and confirmation feedback.

- Facet: `surface` | Count: 22 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`, explicit request required): `NT-16`

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| NT-01 | Toast stack | JS·1 | Y-offset + scale per index | F2 |
| NT-02 | Toast swipe dismiss | GES·1 | `translateX` + threshold | F1 |
| NT-03 | Toast spring entrance | JS·1 | Spring `translateY` | F2 |
| NT-04 | Notification badge pop | JS·1 | `[S: expressive only]` Scale overshoot | F1 |
| NT-05 | Notification counter roll | JS·2 | Odometer digits | F1 |
| NT-06 | Activity feed cascade | JS·1 | Stagger in | F2 |
| NT-07 | Success state morph | JS·2 | Shared-element state swap | F1 |
| NT-08 | Checkmark draw | JS·1 | `stroke-dashoffset` | F1 |
| NT-09 | Checkmark stamp | JS·2 | Scale + rotate settle | F1 |
| NT-10 | Error shake | CSS·1 | `translateX` keyframes (<=3 cycles, <=250 ms) | F1 |
| NT-11 | Warning pulse | CSS·1 | Opacity pulse | F0 |
| NT-12 | Progress ring draw | CSS·1 | SVG `stroke-dashoffset` | F0 |
| NT-13 | Progress bar liquid fill | CSS·2 | `scaleX` + gooey edge | F0 |
| NT-14 | Loading-to-success morph | JS·2 | Loader -> check shared element | F1 |
| NT-15 | Skeleton-to-content morph | JS·2 | Crossfade + FLIP | F2 |
| NT-16 | Confetti burst | JS·3 | Particle burst | F4 |
| NT-17 | Undo snackbar slide | JS·1 | `translateY` + timer | F2 |
| NT-18 | Notification stack compression | JS·2 | Collapse oldest with spring | F1 |
| NT-19 | Status pill morph | JS·2 | `L4-M12` safe: `motion/react` `layout` + color/icon morph | F1 |
| NT-20 | Live indicator pulse | CSS·1 | Scale/opacity loop (pause off-screen) | F2 |
| NT-21 | Animated border trace | CSS·2 | Conic rotation or dashoffset | F4 |
| NT-22 | Animated status transition | JS·1 | Color/icon crossfade | F0 |

## Related nodes

- [Scroll and Velocity (`SC`)](scroll-velocity.md) — scroll-driven progress (`SC-09`)
- [Buttons (`BT`)](buttons.md) — button-to-loader/success morphs (`BT-20`, `BT-21`)
- [Icons (`IC`)](icons.md) — checkmark and confirmation icon draws (`IC-02`, `IC-10`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
