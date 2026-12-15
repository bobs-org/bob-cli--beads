# Bead: bob-cli-v7 — Offer to cancel leftover open residents when a project is closed as Done

[Bead Pages](../README.md) / bob-cli-v7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ux.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md) · **Size:** large
**Created:** 2026-12-06 15:52:01 EST

## Description

\## Feature proposal

Offer to cancel leftover open residents when a project is closed as Done. Under decisions:project-cancel-takes-its-work, Done on a ^prj never cascades: residents and sub-projects stay open ("its N open tasks stay open"), and `note_ready_in_terminal_project` lint keeps nagging until they move. Proposal: when a gesture finishes a ^prj that still owns open work (Task Card x→Done, cycler, capture offer ✓ verdicts, `bob projects` gestures), offer "cancel the N leftovers too?" that routes the leftovers through the same `bob projects` cascade machinery (📁 entries, restorable on reopen) rather than a second implementation.


Proposed by bob-cli-ux.9 (PROPOSED FOLLOW-UP note #2) and explicitly out of scope in plan:202612/project_cancel_takes_its_work.md ("Done never cascades"); it needs its own UX and probably its own decision record because it changes the Done contract the epic deliberately kept. Triaged by the bob-cli-ux land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v7: Offer to cancel leftover open residents when a project is closed as Done [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.land][1] | Check status and links after the timed-out link/update command | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
