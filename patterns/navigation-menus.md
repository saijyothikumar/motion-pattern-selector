---
type: pattern-family
aliases: [NV, navigation, menus, drawer, dock, command palette]
tags: [motion, surface, navigation, menu]
---

# Navigation and Menus (NV)

Menus, nav indicators, drawers, docks, popovers, and command palettes.

- Facet: `surface` | Count: 18 | Constraints: [priority, tiers & gates](../constraints/index.md) · [reduced motion (`F0`–`F5`)](../constraints/reduced-motion.md)
- Niche (priority `N`): none listed in this family

| ID | Name | T·Tier | Implementation | F |
|---|---|---|---|---|
| NV-01 | Floating dock magnification | JS·2 | Proximity scale curve (canonical) | F3 |
| NV-02 | Dynamic Island expansion | API·2 | Shared-element shell resize | F1 |
| NV-03 | Menu radial reveal | JS·2 | Polar stagger | F2 |
| NV-04 | Menu stagger cascade | JS·1 | Stagger translate/opacity | F2 |
| NV-05 | Navigation pill follow | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| NV-06 | Underline draw | CSS·1 | `scaleX` origin-aware | F1 |
| NV-07 | Cursor-aware navigation | GES·2 | Directional hover translate | F2 |
| NV-08 | Floating tab bar | CSS·1 | Translate + backdrop filter | F1 |
| NV-09 | Dock icon bounce | JS·1 | `[S: expressive only]` Spring bounce | F1 |
| NV-10 | Context menu expansion | API·2 | Scale from 0.95 at trigger origin | F2 |
| NV-11 | Bottom sheet spring | GES·2 | Drag + spring snap (variant of TC-25) | F2 |
| NV-12 | Drawer perspective reveal | CSS·2 | `rotateY` + `translateX` | F2 |
| NV-13 | Command palette morph | API·2 | Shared-element palette | F2 |
| NV-14 | Breadcrumb collapse | JS·2 | FLIP collapse to ellipsis | F1 |
| NV-15 | Navigation indicator glide | JS·1 | FLIP indicator (variant of TC-07) | F1 |
| NV-16 | Expandable navigation | CSS·2 | `L4-M12` note: `grid-template-rows` is isolated accordion exception; prefer `clip-path` + `opacity` | F1 |
| NV-17 | Radial menu rotation | JS·2 | Rotate + stagger | F2 |
| NV-18 | Navigation shared element | API·2 | `view-transition-name` | F2 |

## Related nodes

- [Toggles and Controls (`TC`)](toggles-controls.md) — shared pill/indicator glide (`TC-07`) and sheet drag (`TC-25`)
- [Page and Theme Transitions (`PT`)](page-theme-transitions.md) — route transitions (`PT-16`, `PT-19`, `PT-21`)
- [Cards and Drag (`CD`)](cards-drag.md) — floating card dock (`CD-24`)
- [Pattern family index](index.md)
- [Multi-facet routing guide](../guides/routing.md)
