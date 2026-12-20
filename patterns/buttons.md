---
type: pattern-family
aliases: [BT, buttons, button press, magnetic button]
tags: [motion, surface, button, interaction]
---

# Buttons and Magnetic Interactions (BT)

Button press, hover, morph, or button-specific tactile responses.

- Facet: `surface` | Count: 23 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`): none listed in this family

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| BT-01 | Magnetic button | GES·2 | Pointer proximity falloff + spring | F3 |
| BT-02 | Button squish | CSS·1 | `scale(0.96)` press, spring release (canonical) | F1 |
| BT-03 | Button press and release | CSS·1 | `:active` + release spring (alias of BT-02) | F1 |
| BT-04 | Button shine sweep | CSS·1 | Skewed gradient pseudo-element on hover | F4 |
| BT-05 | Button liquid fill | CSS·2 | `clip-path` circle fill from cursor | F2 |
| BT-06 | Button border orbit | CSS·2 | Conic-gradient mask rotation (pause off-screen) | F4 |
| BT-07 | Button arrow escape | CSS·1 | Arrow translate out, second in | F1 |
| BT-08 | Button text roll | CSS·1 | Dual label `translateY` | F1 |
| BT-09 | Button icon morph | JS·2 | SVG path interpolation | F1 |
| BT-10 | Button expand-to-circle | JS·2 | `L4-M12` safe: `motion/react` `layout` / FLIP (do not tween raw `width`) | F1 |
| BT-11 | Button capsule morph | JS·2 | `L4-M12` safe: `motion/react` `layout` / `scale` (do not tween raw `padding`) | F1 |
| BT-12 | Button jelly bounce | JS·2 | `[S: expressive only]` Spring overshoot scale | F1 |
| BT-13 | Button elastic stretch | JS·2 | `[S: expressive only]` Counter-phase `scaleX/Y` | F1 |
| BT-14 | Button 3D press | CSS·2 | `translateZ` + shadow | F1 |
| BT-15 | Button spotlight follow | CSS·1 | Radial gradient at pointer | F4 |
| BT-16 | Button glow follow | CSS·1 | Blurred shadow at pointer | F4 |
| BT-17 | Button velocity skew | JS·2 | `skewX` from pointer velocity | F4 |
| BT-18 | Button hover lift | CSS·1 | `translateY` + shadow | F2 |
| BT-19 | Button tactile snap | JS·2 | Fast critically-damped spring | F1 |
| BT-20 | Button morph-to-loader | JS·2 | Button -> spinner `layoutId` | F1 |
| BT-21 | Button morph-to-success | JS·2 | Button -> checkmark `layoutId` | F1 |
| BT-22 | Button ripple press | CSS·1 | Expanding radial pseudo-element | F2 |
| BT-23 | Button spring release | JS·1 | `motion/react` release spring | F1 |

## Related nodes

- [Icons (`IC`)](icons.md) — copy-to-check and action icon morphs (`IC-10`, `IC-11`)
- [Notifications and Feedback (`NT`)](notifications-feedback.md) — loading/success state swaps (`NT-07`, `NT-14`)
- [Cursor and Experimental (`CU`)](cursor-experimental.md) — pointer proximity fields (`CU-02`)
- [Physics and Techniques (`PH`)](physics-techniques.md) — interruptible springs (`PH-01`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
