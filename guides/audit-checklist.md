---
type: guide
aliases: [audit, audit checklist, review mode, motion review]
tags: [motion, guide, audit, review, output]
---

# Audit Checklist (Review Mode)

Use when reviewing a UI diff or component that **already contains motion** (CSS transitions/keyframes, WAAPI, View Transitions, scroll timelines, or gesture/spring animations) or when checking an implementation against an explicit motion brief. Skip for static UI with no motion requested or present.

## Workflow

1. Inventory every animated behavior in the diff or component (surface, trigger, properties animated, duration/easing, runtime, reduced-motion handling).
2. Route each animated behavior to its matching family file via [`routing.md`](routing.md) and [`patterns/index.md`](../patterns/index.md) — load only the matching family file(s).
3. Check each matched pattern against:
   - [Conditional audit minimums by surface](../constraints/index.md#conditional-audit-minimums-by-surface)
   - [Global gates & baseline defaults](../constraints/index.md#global-gates)
   - Required [reduced-motion fallback (`F0`–`F5`)](../constraints/reduced-motion.md)
4. Report findings using the table below.

## Applicability rule

- Flag **gates and fallbacks missing on motion that exists** (or a motion requirement stated in the brief that was omitted).
- Do **not** flag un-animated static controls for "missing" motion. Adding motion where none was requested violates this skill's core rule.
- Non-motion checks (`focus-visible`, contrast, accessible names, copy) belong in a general UI/a11y review, not here.

## Output format

```markdown
| Pattern ID | Present? | Gate passed? | Fallback present? | Finding |
|---|---|---|---|---|
| `ID` or `unmatched` | yes / partial / no | yes / no | yes (`F#`) / no | concise issue + fix, or `OK` |
```

## Audit probe cases

Manual checks verifying review behavior against [`patterns/`](../patterns/index.md) and [`constraints/`](../constraints/index.md).

| Diff / component snippet | Matched ID(s) | Expected audit result |
|---|---|---|
| Button `:active` scales to `0.96` (100 ms) with no `prefers-reduced-motion` rule | `BT-02` ([`BT`](../patterns/buttons.md)) | Present: `yes`; Gate: `yes`; Fallback: `no` — add `F1` instant swap under reduced motion |
| Popover animates `width` over `350 ms` from center instead of `scale(0.95)` at trigger | `NV-10` ([`NV`](../patterns/navigation-menus.md)) | Present: `partial`; Gate: `no` — exceeds `150–250 ms`, animates layout `width`, wrong origin; use compositor `transform` + `F2` |
| Scroll-triggered text reveal uses `IntersectionObserver` + stagger without reduced-motion fade | `SC-03` + `TY-05` ([`SC`](../patterns/scroll-velocity.md), [`TY`](../patterns/text-typography.md)) | Present: `yes`; Gate: `yes`; Fallback: `no` — add `F2` opacity-only crossfade (`150–200 ms`) |
| Unrequested WebGL liquid wipe between routes with no Tier-1 fallback | `PT-12` ([`PT`](../patterns/page-theme-transitions.md)) | Present: `yes`; Gate: `no` — niche `N` / Tier-3 `GL` lacks explicit request & budget; keep Tier-1 alternative + `F2` |
| Infinite live-dot pulse with no off-screen pause or reduced-motion handling | `NT-20` ([`NT`](../patterns/notifications-feedback.md)) | Present: `yes`; Gate: `no` — pause animation when off-screen; add `F2` fallback |
| Drag-to-reorder card list settles with non-interruptible fixed keyframes | `CD-26` + `PH-01` ([`CD`](../patterns/cards-drag.md), [`PH`](../patterns/physics-techniques.md)) | Present: `partial`; Gate: `no` — retarget springs instead of queuing/fixed tween; add `F1`/`F2` |

## Pass criteria

An audit is complete when it:

1. Covers every animated behavior in scope with verified IDs (or `unmatched` if none fits).
2. Flags compositor violations, duration/easing/origin violations, unapproved `N`/Tier-3 effects, unpaused off-screen loops, and missing `F1`–`F5` fallbacks.
3. Never invents motion findings on static, non-animated controls.

---

Back to [root index](../index.md) · [selection checklist](selection-checklist.md) · [constraints](../constraints/index.md)
