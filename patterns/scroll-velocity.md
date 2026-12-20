---
type: pattern-family
aliases: [SC, scroll, scroll-driven, parallax, velocity]
tags: [motion, trigger, scroll]
---

# Scroll and Velocity (SC)

Scroll-triggered, scroll-scrubbed, sticky, and velocity-driven motion.

- Facet: `trigger` | Count: 19 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`): none listed in this family

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| SC-01 | Scroll parallax depth | JS·1 | Per-layer `translateY` from progress | F4 |
| SC-02 | Velocity skew | JS·2 | Clamped `skewX` from scroll velocity | F4 |
| SC-03 | Scroll-triggered text reveal | JS·1 | `IntersectionObserver` + stagger (canonical) | F2 |
| SC-04 | Scroll blur transition | CSS·2 | Blur driven by scroll timeline | F2 |
| SC-05 | Scroll zoom | JS·2 | Scale from progress | F4 |
| SC-06 | Sticky section morph | CSS·2 | Sticky + FLIP | F2 |
| SC-07 | Horizontal scroll snap | CSS·1 | `scroll-snap-type` | F0 |
| SC-08 | Image mask reveal | CSS·1 | `clip-path` from progress | F2 |
| SC-09 | Scroll progress draw | JS·1 | `dashoffset` / `scaleX` | F0 |
| SC-10 | Scroll-driven color shift | CSS·2 | `@property` + scroll timeline | F1 |
| SC-11 | Momentum scroll | PHY·1 | Native scroll + inertia | F0 |
| SC-12 | Scroll-based perspective | CSS·2 | `rotateX` from progress | F4 |
| SC-13 | Staggered scroll entrance | JS·1 | IO + stagger (variant of SC-03) | F2 |
| SC-14 | Velocity-based fade | JS·2 | Opacity from velocity | F2 |
| SC-15 | Scroll-synchronized typography | JS·2 | Progress-driven type | F2 |
| SC-16 | Scroll-scrubbed animation | JS·1 | `ScrollTimeline` / `useScroll` | F2 |
| SC-17 | Scroll-driven layout morph | API·2 | FLIP driven by progress | F2 |
| SC-18 | Pinned section transition | JS·2 | Pin + scrub | F2 |
| SC-19 | Scroll-triggered grid reveal | JS·1 | IO + stagger grid | F2 |

## Related nodes

- [Text and Typography (`TY`)](text-typography.md) — scroll-revealed text (`TY-05`, `TY-07`)
- [Notifications and Feedback (`NT`)](notifications-feedback.md) — scroll progress rings/bars (`NT-12`, `NT-13`)
- [Physics and Techniques (`PH`)](physics-techniques.md) — velocity and stagger timing (`PH-07`, `PH-10`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
