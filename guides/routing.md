---
type: guide
aliases: [routing, multi-facet routing, facets]
tags: [motion, guide, routing]
---

# Routing Model

Select patterns by intersecting the request with three facets:

1. **Surface** — Which UI object or experience changes?
2. **Trigger** — What starts or drives the change?
3. **Technique** — What physical or visual quality is wanted or useful?

Facets overlap; do not force a single category. Add a second family only when each adds a distinct part of the behavior.

| Facet | Ask | Pattern families |
|---|---|---|
| Surface | What element or experience changes? | [`PT`](../patterns/page-theme-transitions.md), [`TY`](../patterns/text-typography.md), [`BT`](../patterns/buttons.md), [`CD`](../patterns/cards-drag.md), [`NT`](../patterns/notifications-feedback.md), [`TC`](../patterns/toggles-controls.md), [`NV`](../patterns/navigation-menus.md), [`IC`](../patterns/icons.md) |
| Trigger | What starts or drives the change? | [`SC`](../patterns/scroll-velocity.md), [`CU`](../patterns/cursor-experimental.md); also surface families like [`CD`](../patterns/cards-drag.md) for drag |
| Technique | What physical or visual quality is needed? | [`PH`](../patterns/physics-techniques.md), [`LQ`](../patterns/liquid-organic.md) |

## Route examples

- Tactile button press starts at [`BT`](../patterns/buttons.md); add [`PH`](../patterns/physics-techniques.md) only if spring behavior materially changes the result.
- Text revealed on viewport entry matches [`SC`](../patterns/scroll-velocity.md) + [`TY`](../patterns/text-typography.md).
- Scroll-driven progress ring matches [`SC`](../patterns/scroll-velocity.md) + [`NT`](../patterns/notifications-feedback.md).
- Card reorder gesture matches [`CD`](../patterns/cards-drag.md), plus [`PH`](../patterns/physics-techniques.md) when interruptible spring settle is required.
- Copy icon changing to a success check matches [`IC`](../patterns/icons.md); add [`BT`](../patterns/buttons.md) when the icon is a button, and [`NT`](../patterns/notifications-feedback.md) when status feedback is separately animated.

## What "available" means

Treat a pattern as a candidate only when the brief or inspected interface establishes its target and trigger, and the project's runtime supports it. A pattern existing in [`patterns/`](../patterns/index.md) is not evidence that the effect belongs in the UI.

## Next step

Check every candidate against [selection constraints](../constraints/index.md) and return the format in [selection checklist](selection-checklist.md).
