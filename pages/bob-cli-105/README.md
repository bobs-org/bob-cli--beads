# Bead: bob-cli-105 — Recurring tasks that keep their recipe: Bob writes the next occurrence, the steps travel, last time is one hop away

[Bead Pages](../README.md) / bob-cli-105

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9h.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9h.plan.md) · **Assignee:** `bob-cli-105.land`
**Created:** 2026-12-16 10:42:03 EST
**Plan:** [202612/recurring\_task\_continuity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/recurring_task_continuity.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recurring_task_continuity.md

<!-- sase:links:end -->

## Description

Every managed close of a recurring task (Obsidian Ctrl+Enter and the walk, Pomodoro and link-based closes, capture `!`, Mac Capture, relation complete labels, and the Task Card) goes through one Bob recurrence planner. In one write with one undo, it closes the occurrence and writes the next one, with Tasks' date math and Tasks syntax on disk. It moves the recipe (reqs, named drawers, open subtasks) forward and keeps the record (notes, logs, wires, relations) on the closed row. Where the chain scope applies, it links the new occurrence back with `recurred from`. No close path ends a series or loses its steps silently. Cancel becomes an honest Skip or Stop. The Task Card gains a Repeat stage.

## Notes

[2026-12-17T00:45:53Z · bob-cli-104.land] DISCOVERED ISSUE (resolved in passing by the bob-cli-104 landing): 7b59f485f (docs(memory): record Bob-owned recurring task semantics) changed decisions/glossary memory without regenerating docs, so just docs-check on master e9a7bb4dd failed generated drift (docs/develop/decisions.md, docs/reference/glossary.md). The bob-cli-104 landing commit includes the just docs-gen output: the 'Bob Owns Recurring Occurrence Spawn' record, the superseded-in-part status on 'Recurring Occurrences Walk When Due', and the Recipe, Record, and Occurrence Chain glossary entries. After it, just docs-check passes. If a 105 agent regenerates the same pages, the output is identical.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-105.1](bob-cli-105.1.md) | A pure recurrence rule engine pinned to Tasks 8.7.0 by golden vectors | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-105.10](bob-cli-105.10.md) | Task Card Skip and Stop and honest recurring copy across navigation hotkeys | ✓ closed | medium | 2026-12-16 | 1 | 2 |
| [bob-cli-105.11](bob-cli-105.11.md) | Date-anchored chain chips, traveling-drawer marks, and the recurrence header | ✓ closed | medium | 2026-12-16 | 1 | 2 |
| [bob-cli-105.12](bob-cli-105.12.md) | Task Card \`r\` Repeat stage with live preview and skip missed runs | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-105.13](bob-cli-105.13.md) | Cross-surface acceptance, docs, and memory as answered | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [bob-cli-105.2](bob-cli-105.2.md) | The \`recurred from\` relation pair and occurrence-dated, archive-aware IDs | ✓ closed | small | 2026-12-16 | 1 | 2 |
| [bob-cli-105.3](bob-cli-105.3.md) | The recurring close planner, where the recipe travels and the record stays | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-105.4](bob-cli-105.4.md) | Skip, Stop, and the pristine reopen reversal in the same planner | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-105.5](bob-cli-105.5.md) | Capture \`!\`, Pomodoro \`x\`, and relation complete labels spawn through the planner | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-105.6](bob-cli-105.6.md) | Recurring lints and tidy stripping of leaked per-occurrence fields | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [bob-cli-105.7](bob-cli-105.7.md) | ledger-tools api.taskRecur v1, a byte-for-byte JS twin on the shared vectors | ✓ closed | medium | 2026-12-16 | 1 | 2 |
| [bob-cli-105.8](bob-cli-105.8.md) | One-write, one-undo recurring Done in the active editor | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-105.9](bob-cli-105.9.md) | Link-based, transcluded, Pomodoro, and counted closes never end a series | ✓ closed | medium | 2026-12-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-105: Recurring tasks that keep their recipe: Bob writes the next occurrence, the steps travel, last time is one hop away [in_progress]"]
    n1["bob-cli-105.1: A pure recurrence rule engine pinned to Tasks 8.7.0 by golden vectors [closed]"]
    n2["bob-cli-105.10: Task Card Skip and Stop and honest recurring copy across navigation hotkeys [closed]"]
    n3["bob-cli-105.11: Date-anchored chain chips, traveling-drawer marks, and the recurrence header [closed]"]
    n4["bob-cli-105.12: Task Card `r` Repeat stage with live preview and skip missed runs [closed]"]
    n5["bob-cli-105.13: Cross-surface acceptance, docs, and memory as answered [closed]"]
    n6["bob-cli-105.2: The `recurred from` relation pair and occurrence-dated, archive-aware IDs [closed]"]
    n7["bob-cli-105.3: The recurring close planner, where the recipe travels and the record stays [closed]"]
    n8["bob-cli-105.4: Skip, Stop, and the pristine reopen reversal in the same planner [closed]"]
    n9["bob-cli-105.5: Capture `!`, Pomodoro `x`, and relation complete labels spawn through the planner [closed]"]
    n10["bob-cli-105.6: Recurring lints and tidy stripping of leaked per-occurrence fields [closed]"]
    n11["bob-cli-105.7: ledger-tools api.taskRecur v1, a byte-for-byte JS twin on the shared vectors [closed]"]
    n12["bob-cli-105.8: One-write, one-undo recurring Done in the active editor [closed]"]
    n13["bob-cli-105.9: Link-based, transcluded, Pomodoro, and counted closes never end a series [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n1 -.-> n7
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
    n6 -.-> n7
    n7 -.-> n8
    n7 -.-> n10
    n8 -.-> n9
    n8 -.-> n11
    n9 -.-> n5
    n10 -.-> n5
    n11 -.-> n3
    n11 -.-> n12
    n12 -.-> n2
    n12 -.-> n13
    n13 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-105.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.1/README.md) | [bob-cli-105.1](bob-cli-105.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md) | [bob-cli-105.10](bob-cli-105.10.md) | 2 |
| [bbugyi200.apollo.bob-cli-105.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.11/README.md) | [bob-cli-105.11](bob-cli-105.11.md) | 2 |
| [bbugyi200.apollo.bob-cli-105.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.12/README.md) | [bob-cli-105.12](bob-cli-105.12.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.13/README.md) | [bob-cli-105.13](bob-cli-105.13.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.2/README.md) | [bob-cli-105.2](bob-cli-105.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-105.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.3/README.md) | [bob-cli-105.3](bob-cli-105.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.4/README.md) | [bob-cli-105.4](bob-cli-105.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.5/README.md) | [bob-cli-105.5](bob-cli-105.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.6/README.md) | [bob-cli-105.6](bob-cli-105.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.7/README.md) | [bob-cli-105.7](bob-cli-105.7.md) | 2 |
| [bbugyi200.apollo.bob-cli-105.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.8/README.md) | [bob-cli-105.8](bob-cli-105.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.9/README.md) | [bob-cli-105.9](bob-cli-105.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-105.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md) | [bob-cli-105](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5f8d027`](https://github.com/bobs-org/bob-cli/commit/5f8d0271c79045aaa905c61a50a6be665704862f) | feat(relations): reserve recurring chain labels | [bob-cli-105.2](bob-cli-105.2.md) | 2026-12-16 10:47:08 EST |
| bob-cli | [`c2679e5`](https://github.com/bobs-org/bob-cli/commit/c2679e5d2c7632767a0500a682b169d82bf6d048) | feat(task-recur): add recurrence rule engine with Tasks-parity vectors and docs | [bob-cli-105.1](bob-cli-105.1.md) | 2026-12-16 12:24:59 EST |
| bob-cli | [`004d825`](https://github.com/bobs-org/bob-cli/commit/004d8253419fe6cc008db0463d6742373bed1d56) | feat(tasks): reserve dated recurring task IDs across notes and archives | [bob-cli-105.2](bob-cli-105.2.md) | 2026-12-16 12:36:27 EST |
| bob-cli | [`8f8412d`](https://github.com/bobs-org/bob-cli/commit/8f8412d15b427cff3e8c7955035323cf42662b57) | feat(task-recur): add recurring close planner | [bob-cli-105.3](bob-cli-105.3.md) | 2026-12-16 14:07:37 EST |
| bob-cli | [`7909f7d`](https://github.com/bobs-org/bob-cli/commit/7909f7d258be0998b981fc2be5e540d9698b87c7) | feat(freshness): add recurring lints and strip leaked occurrence fields | [bob-cli-105.6](bob-cli-105.6.md) | 2026-12-16 15:27:02 EST |
| bob-cli | [`2afb218`](https://github.com/bobs-org/bob-cli/commit/2afb2184fee00e191a5578d36139a98ee847cda4) | feat(task\_recur): add Skip, Stop, and pristine reopen reversal | [bob-cli-105.4](bob-cli-105.4.md) | 2026-12-16 16:25:36 EST |
| bob-cli | [`7b59f48`](https://github.com/bobs-org/bob-cli/commit/7b59f485fab93a7ad96a8559759958efb694ac22) | docs(memory): record Bob-owned recurring task semantics | [bob-cli-105.7](bob-cli-105.7.md) | 2026-12-16 18:29:24 EST |
| bob-plugins | [`bob-plugins@104d39d`](https://github.com/bobs-org/bob-plugins/commit/104d39dd3f5bdafe11433f2e8c9acea8a323c556) | feat(ledger-tools): add taskRecur v1 recurrence planner | [bob-cli-105.7](bob-cli-105.7.md) | 2026-12-16 18:30:27 EST |
| bob-cli | [`d09e0c5`](https://github.com/bobs-org/bob-cli/commit/d09e0c54adbbe18323d236451fde6ffcd88a6cca) | feat(recurring): route capture, pomodoro and merge close through recurring planner | [bob-cli-105.5](bob-cli-105.5.md) | 2026-12-16 19:47:29 EST |
| bob-cli | [`316a4f8`](https://github.com/bobs-org/bob-cli/commit/316a4f8437bd29364018c0189ccb401b5ad9dde5) | docs(blocked-marks): record the recurrence header line | [bob-cli-105.11](bob-cli-105.11.md) | 2026-12-16 20:16:53 EST |
| bob-plugins | [`bob-plugins@945ae68`](https://github.com/bobs-org/bob-plugins/commit/945ae687a85508bed3fbba0966ad25e92b539fb7) | feat(chain-display): date-anchored chain chips, drawer repeat notch, once pill, recurrence header | [bob-cli-105.11](bob-cli-105.11.md) | 2026-12-16 20:17:49 EST |
| bob-plugins | [`bob-plugins@d24453f`](https://github.com/bobs-org/bob-plugins/commit/d24453f9b68d743328492e722ced9d68da94aa2d) | feat(task-recur): close recurring tasks in one undo | [bob-cli-105.8](bob-cli-105.8.md) | 2026-12-16 20:27:13 EST |
| bob-plugins | [`bob-plugins@390e02f`](https://github.com/bobs-org/bob-plugins/commit/390e02f4e7d15e9654f3e785b7ca942e42440ff4) | feat(recurrence): route linked closes through taskRecur | [bob-cli-105.9](bob-cli-105.9.md) | 2026-12-16 21:07:07 EST |
| bob-cli | [`b928fa3`](https://github.com/bobs-org/bob-cli/commit/b928fa33885273ac8597799c1ebcd6e45e3577a8) | docs(recurring): name Task Card Skip/Stop in walk and cancel copy | [bob-cli-105.10](bob-cli-105.10.md) | 2026-12-16 21:19:10 EST |
| bob-plugins | [`bob-plugins@d678867`](https://github.com/bobs-org/bob-plugins/commit/d67886737828742c672c2e1b3d4508242520d3ed) | feat(nav): add Task Card Skip/Stop for recurring tasks | [bob-cli-105.10](bob-cli-105.10.md) | 2026-12-16 21:19:52 EST |
| bob-plugins | [`bob-plugins@bff5d71`](https://github.com/bobs-org/bob-plugins/commit/bff5d71ed0483672d675754872fc39b56bdefc94) | feat(nav): add Task Card Repeat stage with live preview and skip missed runs | [bob-cli-105.12](bob-cli-105.12.md) | 2026-12-16 22:05:31 EST |
| bob-cli | [`d7a2059`](https://github.com/bobs-org/bob-cli/commit/d7a2059d9774dd075f27e5f7d55803e914fd850c) | feat(recurring): finish recurring task completion phase | [bob-cli-105.13](bob-cli-105.13.md) | 2026-12-16 23:06:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.land][1] | Check whether the recurring-task epic owning 7b59f485f is still landing before regenerating its docs drift | 1 |
| read-by | [agent:bob-cli-105.10][2] | Need parent epic notes and phase list | 1 |
| read-by | [agent:bob-cli-105.11][3] | check epic status | 1 |
| read-by | [agent:bob-cli-105.12][4] | need epic plan context | 1 |
| read-by | [agent:bob-cli-105.5][5] | Need epic plan and children status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-104.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.10/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.11/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.12/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.5/README.md

<!-- sase:referenced-by:end -->
