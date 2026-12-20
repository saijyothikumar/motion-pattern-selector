---
type: pattern-family
aliases: [IC, icons, svg motion, logo draw, icon morph]
tags: [motion, surface, icon, svg]
---

# Icons and Illustrative Motion (IC)

Icons, small illustrations, and logos that draw, morph, fill, or confirm.

- Facet: `surface` | Count: 18 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`, explicit request required): `IC-05`

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| IC-01 | Icon morph | JS·2 | SVG path interpolation | F1 |
| IC-02 | Icon draw | JS·1 | `stroke-dashoffset` | F1 |
| IC-03 | Icon elastic bounce | JS·1 | `[S: expressive only]` Spring scale | F1 |
| IC-04 | Icon spin and settle | JS·1 | Rotate + spring settle | F1 |
| IC-05 | Icon liquid transform | GL·3 | Gooey path morph | F1 |
| IC-06 | Bell shake | CSS·1 | Rotate keyframes | F4 |
| IC-07 | Heartbeat | CSS·1 | Scale pulse (pause off-screen) | F4 |
| IC-08 | Star burst | JS·2 | Scale + particle rays | F4 |
| IC-09 | Bookmark fold | CSS·2 | `rotateX` + `clip-path` | F1 |
| IC-10 | Copy-to-check morph | JS·2 | Path morph / crossfade | F1 |
| IC-11 | Download-to-success | JS·2 | Path morph | F1 |
| IC-12 | Play-to-pause | JS·2 | Path morph | F1 |
| IC-13 | Lock-to-unlock | JS·2 | Path morph | F1 |
| IC-14 | Eye-to-eye-slash | JS·2 | Path morph | F1 |
| IC-15 | Animated logo draw | JS·2 | `dashoffset` sequence | F2 |
| IC-16 | Animated icon grid | JS·2 | Stagger cascade | F2 |
| IC-17 | Icon bounce cascade | JS·2 | `[S: expressive only]` Stagger bounce | F2 |
| IC-18 | Icon fill transition | CSS·1 | Fill/stroke transition | F0 |

## Related nodes

- [Buttons (`BT`)](buttons.md) — button icon morphs (`BT-09`, `BT-21`)
- [Notifications and Feedback (`NT`)](notifications-feedback.md) — checkmark draw and status swaps (`NT-07`, `NT-08`)
- [Toggles and Controls (`TC`)](toggles-controls.md) — toggle icon morphs (`TC-03`, `TC-20`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
