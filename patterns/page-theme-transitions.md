---
type: pattern-family
aliases: [PT, page transitions, theme transitions, view transitions]
tags: [motion, surface, page, theme]
---

# Page and Theme Transitions (PT)

Route, page, or theme changes affecting the viewport as a whole.

- Facet: `surface` | Count: 22 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`, explicit request required): `PT-12`, `PT-13`, `PT-18`

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| PT-01 | Dark mode circular reveal | CSS·2 | `clip-path: circle()` from click coords (`startViewTransition`) | F2 |
| PT-02 | Theme wipe | CSS·2 | `clip-path` linear sweep | F2 |
| PT-03 | Curtain reveal | CSS·2 | Two panels translate apart | F2 |
| PT-04 | Iris opening | CSS·2 | Circle/ellipse expand (canonical radial variant of PT-01) | F2 |
| PT-05 | Diagonal mask wipe | CSS·2 | Polygon sweep | F2 |
| PT-06 | Split screen reveal | CSS·2 | Two halves apart (canonical split variant of PT-03) | F2 |
| PT-07 | Blinds transition | CSS·2 | Repeating-gradient mask or strips | F2 |
| PT-08 | Zoom through | CSS·2 | Scale + fade old/new | F2 |
| PT-09 | Shared element / container transform | API·2 | `view-transition-name` + `motion/react` `layoutId` | F2 |
| PT-10 | Crossfade blur | CSS·2 | Opacity + blur | F2 |
| PT-11 | Stack push | CSS·2 | Stacked `translateX` | F2 |
| PT-12 | Liquid page transition | GL·3 | Shader displacement / `feTurbulence` | F2 |
| PT-13 | Pixelated reveal | GL·3 | Canvas mosaic dissolve | F2 |
| PT-14 | Ripple page reveal | CSS·2 | Radial `clip-path` (variant of PT-01) | F2 |
| PT-15 | Color field transition | CSS·2 | Full-bleed color layer | F2 |
| PT-16 | Sliding panel reveal | CSS·2 | `translateX` panel + scrim | F1 |
| PT-17 | Perspective door | CSS·2 | `rotateY` + perspective | F2 |
| PT-18 | Fold and unfold | CSS·3 | `rotateX/Y` + shading | F2 |
| PT-19 | Shared axis | API·1 | View Transitions preset | F2 |
| PT-20 | Fade through | API·1 | Out-fade -> in-fade | F2 |
| PT-21 | View Transitions API | API·1 | `document.startViewTransition()` | F1 |
| PT-22 | Perspective flip | CSS·2 | `rotateY` 90 deg swap | F2 |

## Related nodes

- [Navigation and Menus (`NV`)](navigation-menus.md) — shared-element navigation
- [Cards and Drag (`CD`)](cards-drag.md) — container expand morphs (`CD-10`, `CD-25`)
- [Physics and Techniques (`PH`)](physics-techniques.md) — interruptible shared layout (`PH-12`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
