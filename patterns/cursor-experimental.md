---
type: pattern-family
aliases: [CU, cursor, pointer, experimental, shader, webgl]
tags: [motion, trigger, cursor, experimental]
---

# Cursor and Experimental (CU)

Pointer-tracking, magnetic field, particle, and shader/WebGL experiments.

- Facet: `trigger` | Count: 29 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`, explicit request required): `CU-02`, `CU-03`, `CU-04`, `CU-05`, `CU-06`, `CU-08`, `CU-09`, `CU-10`, `CU-11`, `CU-12`, `CU-13`, `CU-16`, `CU-20`, `CU-24`, `CU-26`, `CU-28`, `CU-29`

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| CU-01 | Cursor spotlight | CSS·1 | Radial gradient at pointer | F4 |
| CU-02 | Cursor magnetic field | GES·2 | Repulsion/attraction field | F4 |
| CU-03 | Cursor trail | JS·2 | Lerp trail dots (canonical) | F4 |
| CU-04 | Cursor particle repel | GL·3 | Particle field | F4 |
| CU-05 | Image distortion hover | GL·3 | Shader displacement | F4 |
| CU-06 | Lens magnification | GL·3 | Zoomed background in a lens | F1 |
| CU-07 | Holographic tilt | CSS·2 | `rotateX/Y` + rainbow gradient | F4 |
| CU-08 | Perspective warp | GL·3 | Shader warp | F4 |
| CU-09 | Chromatic aberration reveal | GL·3 | RGB channel offset | F4 |
| CU-10 | Pixel dissolve | GL·3 | Mosaic dissolve | F2 |
| CU-11 | Particle disintegration | GL·3 | Point-cloud explode | F4 |
| CU-12 | Particle assembly | GL·3 | Point-cloud converge | F2 |
| CU-13 | Image-to-text morph | GL·3 | Dual-scene blend | F2 |
| CU-14 | Object-to-card morph | API·2 | FLIP shared element (variant of CD-10) | F2 |
| CU-15 | 3D flip stack | CSS·2 | `rotateY` stack | F2 |
| CU-16 | Gravity-based UI | PHY·3 | Physics simulation | F1 |
| CU-17 | Spring physics interface | PHY·2 | Global spring params | F2 |
| CU-18 | Velocity-based transition | PHY·2 | Direction from gesture velocity (canonical) | F2 |
| CU-19 | Inertia-based drag | PHY·1 | Velocity + decay (see CD-05) | F1 |
| CU-20 | Image displacement transition | GL·3 | Displacement wipe | F2 |
| CU-21 | Cursor-tracked parallax | GES·1 | Pointer -> layer translate | F4 |
| CU-22 | Staggered grid reveal | JS·1 | Stagger (variant of SC-19) | F2 |
| CU-23 | Conic gradient rotation | CSS·1 | Animated conic angle (pause off-screen) | F4 |
| CU-24 | Image refraction hover | GL·3 | Refraction shader | F4 |
| CU-25 | Interactive spotlight reveal | CSS·2 | Mask at pointer | F4 |
| CU-26 | Particle trail interaction | GL·3 | Canvas trail | F4 |
| CU-27 | Depth-based hover | CSS·2 | `translateZ` layers | F3 |
| CU-28 | Magnetic cursor repulsion | GES·2 | Repel near elements | F4 |
| CU-29 | Mesh gradient morph | GL·3 | Shader gradient morph | F4 |

## Related nodes

- [Buttons (`BT`)](buttons.md) — magnetic button surface (`BT-01`)
- [Physics and Techniques (`PH`)](physics-techniques.md) — velocity and inertia backing (`PH-02`, `PH-10`)
- [Cards and Drag (`CD`)](cards-drag.md) — pointer tilt and cursor-following cards (`CD-02`, `CD-15`, `CD-17`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
