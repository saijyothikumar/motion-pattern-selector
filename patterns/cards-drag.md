---
type: pattern-family
aliases: [CD, cards, drag, reorder, layout]
tags: [motion, surface, card, drag]
---

# Cards and Drag (CD)

Cards that tilt, expand, swipe, reorder, or respond to drag gestures.

- Facet: `surface` | Count: 28 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`, explicit request required): `CD-06`, `CD-07`, `CD-08`, `CD-11`, `CD-13`, `CD-20`

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| CD-01 | Drag lift | GES·1 | `scale` + shadow (`motion/react` `whileDrag`) | F2 |
| CD-02 | Drag tilt | GES·2 | `rotateX/Y` from pointer offset | F4 |
| CD-03 | Drag elasticity | GES·2 | Resistance beyond bounds (`dragElastic`) | F1 |
| CD-04 | Drag shadow depth | GES·1 | Opacity-layered shadow scales with elevation | F0 |
| CD-05 | Drag velocity release | GES·2 | Inertia throw + decay (canonical) | F1 |
| CD-06 | Magnetic card stack | GES·3 | Proximity attraction | F4 |
| CD-07 | Card depth carousel | JS·3 | Z-translate + scale per index | F2 |
| CD-08 | 3D coverflow | JS·3 | `rotateY` per index | F2 |
| CD-09 | Card flip reveal | CSS·2 | `rotateY(180deg)` + backface | F2 |
| CD-10 | Card expand morph | API·2 | `motion/react` `layoutId` / View Transitions (canonical) | F2 |
| CD-11 | Card stack shuffle | JS·3 | Reorder with spring stagger | F1 |
| CD-12 | Card swipe dismiss | GES·1 | `translateX` + threshold | F1 |
| CD-13 | Card peel reveal | CSS·3 | Corner `clip-path` peel | F1 |
| CD-14 | Card hover spotlight | CSS·1 | Radial gradient at pointer | F4 |
| CD-15 | Card parallax tilt | GES·2 | Pointer -> `rotateX/Y` | F4 |
| CD-16 | Card spring snap | JS·1 | Spring snap to grid | F1 |
| CD-17 | Card follow cursor | GES·2 | Lerp position toward pointer | F4 |
| CD-18 | Card layer separation | JS·2 | Child `translateZ` on hover | F4 |
| CD-19 | Card fan out | JS·2 | Rotate/translate per index | F1 |
| CD-20 | Card gravity drop | JS·3 | Physics fall + bounce | F2 |
| CD-21 | Velocity-based elevation | JS·2 | Opacity shadow/Z from velocity | F2 |
| CD-22 | Sticky card stack | CSS·1 | `position: sticky` + depth scale | F1 |
| CD-23 | Swipe deck transition | GES·2 | Deck throw + next in | F1 |
| CD-24 | Floating card dock | JS·2 | Proximity scale curve (see NV-01) | F3 |
| CD-25 | FLIP layout animation | API·1 | `motion/react` `layout` / First-Last-Invert-Play | F2 |
| CD-26 | Drag-to-reorder animation | GES·2 | `Reorder.Group` + FLIP reflow | F1 |
| CD-27 | 3D card perspective | CSS·2 | Perspective + `rotateY` | F2 |
| CD-28 | Card stack compression | JS·2 | Scale/translate by depth | F1 |

## Related nodes

- [Physics and Techniques (`PH`)](physics-techniques.md) — interruptible springs and inertia (`PH-01`, `PH-02`, `PH-09`)
- [Toggles and Controls (`TC`)](toggles-controls.md) — swipe-to-action and sheet drags (`TC-23`, `TC-25`)
- [Page and Theme Transitions (`PT`)](page-theme-transitions.md) — shared container morphs (`PT-09`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
