---
type: guide
aliases: [checklist, selection checklist, output format, routing probe]
tags: [motion, guide, output, validation]
---

# Selection Checklist and Routing Probe

## Output format

Return a short list containing only candidates that pass context and [constraint gates](../constraints/index.md).

```markdown
- Context: [surface], [trigger], [requested effect]
- Available: [runtime/framework constraints], [reduced-motion requirement]
- [ ] `PATTERN-ID` — why it matches; runtime/tier; fallback `F#`.
- Excluded: [candidate and gate, only if useful]
```

Pick one primary pattern when it covers the request. Add a second ID only when it contributes a distinct facet. If no available pattern fits, say so instead of forcing a match.

## Eight-case routing probe

Manual checks confirming multi-facet routing across [`patterns/`](../patterns/index.md). Verify exact IDs in the linked family file before recommending.

| Request | Family routing | Example candidate(s) | Single-family? |
|---|---|---|---|
| Tactile press feedback on a button | [`BT`](../patterns/buttons.md) | `BT-02` (canonical button squish) | Yes |
| Text reveals on viewport entry | [`SC`](../patterns/scroll-velocity.md) + [`TY`](../patterns/text-typography.md) | `SC-03` + `TY-05` | No |
| Copy button icon changes to success check | [`BT`](../patterns/buttons.md) + [`IC`](../patterns/icons.md) (+ optional [`NT`](../patterns/notifications-feedback.md)) | `BT-09`, `IC-10`; `NT-07` only if separately animated | No |
| Drag to reorder cards, spring settle | [`CD`](../patterns/cards-drag.md) + [`PH`](../patterns/physics-techniques.md) | `CD-26` + `PH-01` | No |
| Progress ring follows scroll position | [`SC`](../patterns/scroll-velocity.md) + [`NT`](../patterns/notifications-feedback.md) | `SC-09` + `NT-12` | No |
| Circular reveal switching page theme | [`PT`](../patterns/page-theme-transitions.md) | `PT-01` | Yes |
| Static icon draws on activation | [`IC`](../patterns/icons.md) | `IC-02` | Yes |
| Magnetic button with explicit cursor field | [`BT`](../patterns/buttons.md) + [`CU`](../patterns/cursor-experimental.md) | `BT-01` + `CU-02` | No |

## Pass criteria

Routing is working when it:

1. Includes the family for the actual UI surface.
2. Adds trigger or technique families only when the request/context supports them.
3. Returns verified IDs from [`patterns/`](../patterns/index.md) with compatible runtime and required [`F0`–`F5`](../constraints/reduced-motion.md) fallback.
4. Excludes niche or unavailable effects instead of promoting them on name match alone.

---

Back to [routing guide](routing.md) · [root index](../index.md)
