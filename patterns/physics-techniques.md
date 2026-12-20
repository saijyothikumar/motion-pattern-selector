---
type: pattern-family
aliases: [PH, physics, springs, inertia, stagger, gesture]
tags: [motion, technique, physics, spring]
---

# Advanced Physics and Motion Techniques (PH)

Spring retargeting, inertia, overshoot, stagger, and gesture physics techniques.

- Facet: `technique` | Count: 12 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`): none listed in this family

| ID | Name | T·Tier | P | Implementation | F |
|---|---|---|---|---|---|
| PH-01 | Spring-based interruptible animation | PHY·2 | A | Retarget mid-flight; no fixed duration | F2 |
| PH-02 | Inertial motion | PHY·1 | A | Velocity + decay (see CD-05 / CU-19) | F1 |
| PH-03 | Rubber-band scrolling | PHY·1 | A | Resistance past bounds | F5 |
| PH-04 | Overshoot and settle | PHY·2 | S | Spring curve; expressive briefs only | F2 |
| PH-05 | Anticipation and follow-through | PHY·2 | S | Offset secondary elements in time | F2 |
| PH-06 | Squash and stretch | PHY·2 | A | Volume-preserving scale | F1 |
| PH-07 | Staggered motion cascade | PHY·1 | S | Delay curve across siblings (30–80 ms) | F2 |
| PH-08 | Damped oscillation | PHY·2 | A | Damping ratio tuned per mass | F1 |
| PH-09 | Gesture-driven animation | GES·2 | A | Pointer/touch velocity -> state | F2 |
| PH-10 | Velocity-direction physics | PHY·2 | A | Direction from sign/magnitude (physics backing CU-18) | F2 |
| PH-11 | Physics-based snap | PHY·2 | A | Spring snap points | F1 |
| PH-12 | Interruptible shared layout transition | API·2 | A | `motion/react` `layoutId` + spring retarget | F2 |

## Related nodes

- [Cards and Drag (`CD`)](cards-drag.md) — drag reorder and inertia release (`CD-05`, `CD-26`)
- [Buttons (`BT`)](buttons.md) — spring release and tactile snap (`BT-19`, `BT-23`)
- [Toggles and Controls (`TC`)](toggles-controls.md) — snap points and rubber-band pull (`TC-25`, `TC-27`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
