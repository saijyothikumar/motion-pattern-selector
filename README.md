# Motion Pattern Selector

`v0.3.0` (pattern catalog snapshot from spec `v2.0`).

A self-contained, GitHub-compatible skill and knowledge graph for **selecting** or **auditing** UI motion-pattern IDs based on UI surface, trigger, runtime, performance limits, and reduced-motion fallbacks. Skip it for static UI work with no motion requested or present.

- Agents: start with [`SKILL.md`](SKILL.md).
- Browsing the graph: start with [`index.md`](index.md).

## Structure

- [`patterns/`](patterns/index.md) — 12 independent family nodes (266 patterns total) with niche (`N`) flags inline per family.
- [`constraints/`](constraints/index.md) — priority, motion tiers, runtime labels, global gates, baseline defaults, and [`F0`–`F5` reduced-motion fallbacks](constraints/reduced-motion.md).
- [`guides/`](guides/routing.md) — multi-facet routing model, [`selection-checklist.md`](guides/selection-checklist.md) (select mode), and [`audit-checklist.md`](guides/audit-checklist.md) (review/audit mode).

## License

Released under the MIT License. See [`LICENSE`](LICENSE).
