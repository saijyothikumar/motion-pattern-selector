# Selection Checklist and Routing Test

## Checklist output

Return a short list. Include only candidates that pass the context and constraint checks.

```markdown
- Context: [surface], [trigger], [requested effect]
- Available: [runtime/framework constraints], [reduced-motion requirement]
- [ ] `PATTERN-ID` — why it matches; runtime/tier; fallback `F#`.
- Excluded: [candidate and gate, only if useful]
```

Select one primary pattern when it covers the requested behavior. Add a second ID only when it contributes a distinct facet, not just because its category also matches. If there is no appropriate available pattern, say so instead of forcing a selection.

## Small routing probe

These cases check whether the multi-facet model routes concrete requests to the catalog families. IDs are examples to verify in the [catalog](pattern-catalog.md); they are not prescriptions for every interface.

| Request | Expected family routing | Example candidate(s) | Single-family only? |
|---|---|---|---|
| Tactile press feedback on a button | `BT` | `BT-02` (canonical button squish) | Yes |
| Text reveals when it enters the viewport | `SC` + `TY` | `SC-03` + `TY-05` | No |
| Copy button's icon changes to a success check | `BT` + `IC` + optionally `NT` | `BT-09`, `IC-10`; `NT-07` only if success feedback is separately animated | No |
| Drag to reorder cards, settling with a spring | `CD` + `PH` | `CD-26` + `PH-01` when interruptible spring behavior is required | No |
| Progress ring follows scroll position | `SC` + `NT` | `SC-09` + `NT-12` | No |
| Circular reveal when switching page theme | `PT` | `PT-01` | Yes |
| A static icon draws on activation | `IC` | `IC-02` | Yes |
| A magnetic button is part of an explicitly requested cursor field affecting nearby controls | `BT` + `CU` | `BT-01` + `CU-02` | No |

### Probe result

The catalog can produce useful candidates for all eight cases. Five cases require more than one family when both target and trigger/technique matter. This supports your checklist idea **as multi-facet routing**; it fails if the checklist requires exactly one category per request. The probe is a small manual validation, not a benchmark of automatic skill activation.

## Pass criteria

For a new request, the routing is useful when it:

1. Includes the family for the actual UI surface.
2. Includes cross-cutting trigger or technique families only when the request/context supports them.
3. Returns specific IDs from the catalog, with available runtime and required fallback.
4. Excludes niche or unavailable effects rather than promoting them because their name matches.
