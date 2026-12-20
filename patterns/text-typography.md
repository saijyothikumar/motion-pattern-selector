---
type: pattern-family
aliases: [TY, text motion, typography, counters, digits]
tags: [motion, surface, typography, text]
---

# Text and Typography (TY)

Text, labels, or numerals that reveal, swap, count, or animate.

- Facet: `surface` | Count: 28 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`, explicit request required): `TY-03`, `TY-04`, `TY-15`, `TY-21`, `TY-27`

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| TY-01 | Text decode | JS·2 | Chars resolve from random glyphs (canonical) | F1 |
| TY-02 | Text scramble | JS·2 | Scramble -> resolve (alias of TY-01) | F1 |
| TY-03 | Text disassemble | JS·3 | Per-char explode | F4 |
| TY-04 | Text assemble | JS·3 | Inverse of TY-03 | F2 |
| TY-05 | Word-by-word reveal | JS·1 | Split words, stagger opacity+Y | F2 |
| TY-06 | Staggered letter rise | JS·1 | Split chars, `translateY` + opacity | F2 |
| TY-07 | Split text reveal | JS·1 | Line `clip-path` mask + stagger (canonical) | F2 |
| TY-08 | Kinetic typography | JS·2 | Timeline-driven per-char transforms | F2 |
| TY-09 | Rolling text swap | JS·2 | Per-char `translateY` roll | F1 |
| TY-10 | Text blur-to-sharp | CSS·1 | Blur -> 0 + opacity | F1 |
| TY-11 | Text mask reveal | CSS·1 | `background-clip: text` sweep | F1 |
| TY-12 | Text flip counter | JS·2 | Per-digit `rotateX` | F1 |
| TY-13 | Variable font morph | CSS·1 | `L4-M12` note: opt-in hero display only (triggers layout); animate `font-variation-settings` | F1 |
| TY-14 | Text gradient sweep | CSS·1 | Animated `background-position` | F1 |
| TY-15 | Text liquid distortion | GL·3 | `feTurbulence` / displacement | F4 |
| TY-16 | Typewriter | JS·1 | Char reveal / `steps()` | F1 |
| TY-17 | Character cascade | JS·2 | Stagger with delay curve | F2 |
| TY-18 | Text slide replace | CSS·1 | `translateY` out/in (CSS variant of TY-09) | F1 |
| TY-19 | Number odometer | JS·2 | Digit column translate (`tabular-nums`) | F1 |
| TY-20 | Number count-up | JS·1 | Numeric interpolation (`tabular-nums`) | F0 |
| TY-21 | Split-flap counter | CSS·3 | `rotateX` halves + shading | F1 |
| TY-22 | Digit morph | JS·2 | Per-digit path/weight interpolation | F1 |
| TY-23 | Scrambled number resolve | JS·2 | Digit scramble -> settle | F1 |
| TY-24 | Animated percentage fill | JS·1 | Count-up + `scaleX`/ring fill | F0 |
| TY-25 | Animated underline tracking | CSS·1 | `L4-M12` safe: use `scaleX` pseudo-element; avoid animating `letter-spacing` | F1 |
| TY-26 | Text mask stagger | JS·2 | Per-line `clip-path` (JS variant of TY-07) | F2 |
| TY-27 | Text fragmentation | GL·3 | Per-char shatter | F4 |
| TY-28 | Text perspective reveal | CSS·2 | `rotateX` + perspective per char | F2 |

## Related nodes

- [Scroll and Velocity (`SC`)](scroll-velocity.md) — scroll-triggered text reveals (`SC-03`, `SC-15`)
- [Notifications and Feedback (`NT`)](notifications-feedback.md) — counter rolls (`NT-05`) and progress fills (`NT-12`, `NT-13`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
