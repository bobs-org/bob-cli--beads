# Bead: bob-cli-77 — Ledger-tools 🔓 glyph on pulled-in ^prj Task Links

[Bead Pages](../README.md) / bob-cli-77

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-74.land` · **Size:** medium
**Created:** 2026-10-13 02:15:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6v][1] | 6v tracks the failing unblocked-glyph tests in the same ledger-tools files |
| related | [bead:bob-cli-6y][2] | 6y adds a project pill in the same ledger-tools ledger decoration area |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6v/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6y/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

bob-ledger-tools' read-time 🔓 hand-off glyph (plugins/bob-ledger-tools/src/139-unblocked-glyph.js, 271-plugin-unblocked-glyph.js; owned by bob-cli-5w.9) should also mark a live `^prj` Task Link that a close-gesture project pull-in created. Root cause: the glyph model only marks live Task Links under today's open Pomodoros whose task had a `[dependsOn::]` prerequisite completed today; a trigger-(a) pull-in (docs/task-dependencies.md §12.10: the close emptied N, R does not depend on the closed task) has no completed prerequisite, so the pulled-in `^prj` link gets no glyph. Proposal: also glyph a live `^prj` link whose project note had a task completed today and which is EMPTY by the shared predicate (or otherwise derivable at read time without stored state), with a tooltip such as `Project emptied today by ✓ <task>`.


Proposed by bob-cli-74.6 note #3. bob-cli-74's plan listed bob-ledger-tools as out of scope; the glyph is a read-time decoration owned by the Successor Links work, and extending its model is a separate plugin change.

## Notes

[2026-10-13T21:33:37Z · bob-cli-7c.land] INTEGRATION (bob-cli-7c land agent): Successor Offers (bob-cli-7c) widens this gap. A picked project-group offer (an open resident of a project whose ^prj the close unblocked) is linked with reason unblocked, but it has no [dependsOn::] on the closed task, so the 🔓 glyph model misses it too, just like a picked project_finished ^prj. Picks also clear [unblocked::] and stamp [fresh:: today], so the glyph cannot rely on those fields. Cover both picked project-group residents and picked ^prj pull-ins.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-77: Ledger-tools 🔓 glyph on pulled-in ^prj Task Links [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-7c.land][1] | Check whether this pre-Successor-Offers task conflicts with or is superseded by bob-cli-7c | 1 |
| read-by | [agent:bob-cli-ak.2][2] | Check if bead tracks keeps or forward-promotion failures | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][4] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ak.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
