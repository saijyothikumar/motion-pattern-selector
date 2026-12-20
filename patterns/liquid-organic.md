---
type: pattern-family
aliases: [LQ, liquid, organic, gooey, metaball, blob]
tags: [motion, technique, liquid, expressive]
---

# Liquid and Organic (LQ)

Fluid, gooey, elastic, and metaball effect styles (mostly niche Tier-3).

- Facet: `technique` | Count: 20 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`, explicit request required): `LQ-01`, `LQ-02`, `LQ-04`, `LQ-05`, `LQ-06`, `LQ-07`, `LQ-10`, `LQ-11`, `LQ-12`, `LQ-13`, `LQ-15`, `LQ-18`, `LQ-19`, `LQ-20`

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| LQ-01 | Liquid heart | GL·3 | Metaball / heart blob | F4 |
| LQ-02 | Heart pop and burst | JS·3 | Scale overshoot + particles | F4 |
| LQ-03 | Jelly button | JS·2 | `[S: expressive only]` Spring scale | F1 |
| LQ-04 | Liquid blob morph | GL·3 | SVG path morph / metaball | F4 |
| LQ-05 | Gooey menu transition | GL·3 | Blur + contrast filter | F1 |
| LQ-06 | Fluid navigation | GL·3 | Gooey indicator | F1 |
| LQ-07 | Liquid toggle | GL·3 | Gooey thumb | F1 |
| LQ-08 | Elastic border | CSS·2 | Radius/scale spring | F1 |
| LQ-09 | Rubber band pull | GES·1 | Resistance curve | F5 |
| LQ-10 | Liquid progress fill | GL·3 | Wave displacement | F0 |
| LQ-11 | Blob cursor follow | GL·3 | Lerp blob + metaball | F4 |
| LQ-12 | Gooey notification | GL·3 | Gooey merge | F1 |
| LQ-13 | Fluid shape transformation | GL·3 | Path morph | F4 |
| LQ-14 | Morphing gradient | CSS·2 | Animate gradient stops | F4 |
| LQ-15 | Liquid swipe reveal | GL·3 | Displacement wipe | F2 |
| LQ-16 | Organic spring motion | PHY·2 | Damped-spring parameter set | F2 |
| LQ-17 | Morphing SVG path | JS·2 | Path interpolation | F1 |
| LQ-18 | Liquid glass refraction | GL·3 | `backdrop-filter` + displacement | F2 |
| LQ-19 | Gooey shape merge | GL·3 | Metaball merge | F4 |
| LQ-20 | Elastic surface distortion | GL·3 | Vertex displacement shader | F4 |

## Related nodes

- [Physics and Techniques (`PH`)](physics-techniques.md) — organic damped springs (`PH-08`)
- [Cursor and Experimental (`CU`)](cursor-experimental.md) — shader/WebGL experiments
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
