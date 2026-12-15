# Bead: bob-cli-3p — Reverse Blocks… stage for editing a task's dependents

[Bead Pages](../README.md) / bob-cli-3p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3n.land.md) · **Size:** large
**Created:** 2026-10-02 23:16:05 EDT · **Closed:** 2026-10-17 21:16:29 EDT

## Description

\## Feature proposal

Add a reverse "Blocks…" stage to bob-navigation-hotkeys: from a task, list and edit the tasks that depend on it (the dependents whose Depends-On lines link to it), with the same vault-wide pool, ranking, guards, and single-transaction writer as the Ctrl+Shift+P "Depends on" stage shipped by epic bob-cli-3n. Adding a dependent would append a link to the chosen task's Depends-On line (and its derived `[dependsOn::]`), removing one would remove that link with ADJ-8 recovery.

Proposed by bob-cli-3n.11 (publish phase, PROPOSED FOLLOW-UP note #2); the epic plan lists it under "Deliberately not doing" as research question Q4's deferral. See docs/task-dependencies.md §6 (the stage) for the contract a reverse stage would mirror.


Epic bob-cli-3n's approved plan explicitly deferred the reverse "Blocks…" stage (Q4) under "Deliberately not doing"; the epic shipped only the forward Depends on stage. It is a new editing surface, not a gap in the shipped contract.

## Notes

[2026-10-13T19:35:06Z · bob-cli-7e.land] From bob-cli-7e.9 (BLOCKS lines rollout) PROPOSED FOLLOW-UP: the Reverse Blocks… stage should write the dependents' Depends-On lines, add the chip ＋ / write-through × on BLOCKS rows, a Task Card 'Blocks… (N)' row, and Ctrl+Shift+P on a BLOCKS line. Reuse the nav BLOCKS planner seam (bob-navigation-hotkeys 081-blocks-line-grammar / 083-blocks-dependency-plan / 591-blocks-follow-ups) and the bob-ledger-tools reverse index (141-blocks-model blocksDependentsIndex). Contract: docs/task-dependencies.md §14.

[2026-10-18T01:16:29Z · bob-cli-8x.land] Implemented by epic bob-cli-8x (Ctrl+Shift+Alt+B Blocks… stage, Task Card ⇧B, api.blocks, BLOCKS chip ＋/×)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3p: Reverse Blocks… stage for editing a task's dependents [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-7e.land][1] | Triage bob-cli-7e follow-ups against related beads | 1 |
| read-by | [agent:research.4g.cld][2] | Reverse Blocks stage is the Obsidian-side twin of a reverse capture * syntax; need its scope to align the research recommendation | 1 |
| read-by | [agent:research.4g.final][3] | Confirm pre-existing issues and related epic cited by the capture * research reports | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7e.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4g.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4g.final/README.md

<!-- sase:referenced-by:end -->
