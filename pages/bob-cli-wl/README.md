# Bead: bob-cli-wl — Investigate single-letter daily-note renames after creation

[Bead Pages](../README.md) / bob-cli-wl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1lx--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1lx.md) · **Size:** large
**Created:** 2026-12-10 08:08:02 EST

## Description

Investigate the unexplained Obsidian title rename behavior from these events and reproduce the triggering creation path.

---

\## Bug

- **Location:** `Obsidian daily-note creation and inline title focus behavior`

Review vault history: Dec 9 2026/k.md rename sequence 8633f90c1 → 2f229597a → 379ce0727; Dec 10 2026/j.md sequence d0197a432 → 728b8f5a1. Determine which creation path focused the title and whether a vim j or k keypress renamed the new note.

Obsidian rewrote inbound day links after each transient rename; the plugin fix tolerates the bare forms, but the rename trigger remains unknown.

## References

- [plan:202612/day\_nav\_bare\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/day_nav_bare_links.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wl: Investigate single-letter daily-note renames after creation [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1lx--code][1] | Verify the approved rename follow-up has correct evidence, required fields, and plan reference | 2 |
| read-by | [agent:research.6i.cdx][2] | Compare candidate impact, known evidence, and scope for ranked bug research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1lx.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
