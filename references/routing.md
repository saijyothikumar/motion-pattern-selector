# Routing Model

Select patterns by intersecting the request with three kinds of evidence:

1. **Surface** — Which UI object or experience is changing?
2. **Trigger** — What causes or drives the motion?
3. **Technique** — What motion quality or implementation method is explicitly wanted or useful?

These are facets, not exclusive buckets. A task may match more than one family; select multiple only when each adds a distinct part of the behavior.

| Facet | Ask | Common pattern families |
|---|---|---|
| Surface | What element or experience changes? | `PT`, `TY`, `BT`, `CD`, `NT`, `TC`, `NV`, `IC` |
| Trigger | What starts or drives the change? | `SC`, `CU`; also surface-specific families such as `CD` for drag |
| Technique | What physical or visual quality is needed? | `PH`, `LQ`; implementation/runtime labels refine candidates |

## Route examples

- A button press feedback request starts at `BT`; consider `PH` only if a spring behavior materially changes the desired result.
- Text revealed when it enters the viewport can match both `SC` (scroll trigger) and `TY` (text treatment).
- A scroll-driven progress ring can match `SC` (progress driven by scroll) and `NT` (progress indicator surface).
- A card reorder gesture can match `CD` (card/drag behavior) and `PH` if a specific physics technique is requested or needed.
- A copy icon changing to a success state can match `IC`; add `BT` when the icon is specifically a button, and `NT` when feedback/status motion is part of the request.

## What “available” means

Count a pattern as a candidate only when the brief or inspected interface establishes its target and trigger, and the project's runtime can support the implementation. A category existing in the catalog is not evidence that the effect belongs in the design.

Use the [surface category guide](surface-categories.md) for family meanings, the [catalog](pattern-catalog.md) for actual IDs, and the [constraints](selection-constraints.md) before returning a choice.
