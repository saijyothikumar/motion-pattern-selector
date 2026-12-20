---
type: index
aliases: [motion-pattern-selector, motion knowledge graph, root index]
tags: [motion, index, navigation]
version: "0.3.0"
source_spec: "v2.0"
---

# Motion Pattern Selector — Index

Lightweight, GitHub-compatible knowledge graph for selecting or auditing UI motion patterns. Every Markdown file is an independent node linked with standard relative Markdown links.

## Navigation

- **Skill entrypoint:** [`SKILL.md`](SKILL.md) — trigger description and **Select** / **Audit** workflows
- **Patterns (266 IDs, 12 family nodes):** [`patterns/index.md`](patterns/index.md) — surface, trigger, and technique families plus overlap rules
- **Constraints (single source of truth):** [`constraints/index.md`](constraints/index.md) — priority (`A`/`S`/`N`), tiers (`1`–`3`), runtime labels, global gates, defaults, conditional surface minimums · [`constraints/reduced-motion.md`](constraints/reduced-motion.md) — `F0`–`F5` fallback codes
- **Guides:** [`guides/routing.md`](guides/routing.md) — multi-facet routing model · [`guides/selection-checklist.md`](guides/selection-checklist.md) — selection output and 8-case probe · [`guides/audit-checklist.md`](guides/audit-checklist.md) — review/audit table and probe cases

## Conventions

- **Minimal YAML frontmatter:** `type`, `aliases`, `tags` (`version` / `source_spec` on root index and `SKILL.md` only).
- **Single source of truth:** Each fact lives in one canonical node; niche (`N`) IDs live inside their own `patterns/*.md` file and are never duplicated elsewhere.
- **Stable IDs:** Never reuse a retired pattern ID; mark retired IDs as deprecated in their family file instead of deleting them.
- **Load only what the step needs:** Follow links to the 1–2 relevant family nodes instead of loading the entire `patterns/` folder.
