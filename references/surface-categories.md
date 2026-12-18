# Surface Categories

The source catalog groups many entries by the UI surface or experience they affect. These categories provide a first routing hint, not a rule that forbids matching other facets.

| Prefix | Source category | Route here when… |
|---|---|---|
| `PT` | Page and theme transitions | A route, page, or theme changes as a whole. |
| `TY` | Text and typography | Text or numerals themselves reveal, change, or animate. |
| `BT` | Buttons and magnetic interactions | A button's press, hover, or button-specific response is animated. For magnetic button movement, also inspect `CU` if the cursor field itself matters. |
| `CD` | Cards and drag | A card moves, responds to a drag, or changes layout. |
| `NT` | Notifications and feedback | A toast, status, loading, success, error, or progress response changes. |
| `TC` | Toggles, pills, controls | A switch, selection pill, segmented control, slider, or related control changes. |
| `NV` | Navigation and menus | A menu, navigation item, drawer, dock, or command palette changes. |
| `IC` | Icons and illustrative motion | An icon or small illustration changes shape, draws, or animates. |

## Interpret category overlaps

- **Target plus trigger:** “reveal this text while scrolling” is `TY` plus `SC`, not a choice between them.
- **Control plus feedback:** A copy button that turns into a success check can involve `BT`, `IC`, and `NT`. Choose the most specific pattern; include another only if it represents a distinct state or effect.
- **Input plus target:** A magnetic button can be `BT`; use `CU` as well only when cursor-field behavior is part of the requested effect.
- **Surface plus technique:** A dragged card can be `CD`; `PH` is an additional facet only if physics meaningfully shapes the motion.

Catalog categories are not mutually exclusive and should not be used as checklist sections that all trigger automatically. Route from the request and actual UI context.

The original headings mix classification dimensions: `SC` is primarily a trigger, `CU` is a pointer-input family with some experimental entries, `LQ` describes an effect style, and `PH` describes motion technique. Treat niche status as a constraint, not as a reason to route to `CU`. This is why [routing](routing.md) uses facets instead of a single-category tree.

For cross-cutting pattern families such as scroll, cursor, liquid, and physics, see [routing](routing.md) and [the catalog](pattern-catalog.md).
