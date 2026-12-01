# Bead: bob-cli-sq — Task anatomy marks: only note bullets wear the dot

[Bead Pages](../README.md) / bob-cli-sq

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.71.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.71.linker.w0.md) · **Assignee:** `bob-cli-sq.land`
**Created:** 2026-12-01 11:51:30 EST
**Plan:** [202612/task\_anatomy\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_anatomy_marks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_anatomy_marks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_anatomy_marks.md

<!-- sase:links:end -->

## Description

Inside every task block, Obsidian's default bullet dot appears only on note bullets. Every other sub-bullet (managed link lines, Gmail wires, log headers, and log rows) wears a quiet mark from the same stroke family as the req diamond and the drawer tray, so a task's anatomy reads at a glance. One bob-cli classifier decides each row's role, and every plugin reader is pinned to it by shared vectors. The marks are display-only, reversible, and fast. Bryan's two requested memory strands record the result.

## Notes

[2026-12-01T21:35:27Z · bob-cli-s9.13.1.land--3] DISCOVERED ISSUE (from bob-cli-s9.13.1 landing, 2026-12-01): the task-anatomy Live Preview extension added in bob-plugins b3c3bfc3 (log-marks, bob-cli-sq.5) has no editor CPU budget. scripts/test-editor-update-cpu-performance.cjs builds its workload from a hard-coded LEDGER_HOTSPOTS list (createBlockMarkExtension ... createEventLinkTimesExtension) and explicit setup* calls (setupTaskReqMarks ... setupGcalEvents); it neither lists createTaskAnatomyMarkExtension nor calls setupTaskAnatomyMarks, and its fixture has no task-block log/link rows to decorate. Evidence: on bob-plugins 52934af1 the gate passes (typing best 8.37 ms, cursor best 10.23 ms vs 14 ms, load 10.6) but its coverage list has no task-anatomy label. The live-vault profiler baseline published on bob-cli-s9.13.1 was measured at plugin source 4518975a, before b3c3bfc3, so the extension also has no live-profile evidence. Impact: the epic promises display-only, reversible and fast marks, and link-marks (bob-cli-sq.6) extends the same extension; a per-update rescan or per-row read regression in it would pass CI. Suggested remediation for this epic: add createTaskAnatomyMarkExtension to LEDGER_HOTSPOTS, call setupTaskAnatomyMarks() in buildWorkload, and add task blocks with log, link and wire rows to the synthetic fixture so its decoration count is nonzero, keeping the 14 ms typing/cursor budget.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sq.1](bob-cli-sq.1.md) | Rust classifier knows REOPEN LOG and Gmail wire bullets | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sq.2](bob-cli-sq.2.md) | Plugin twins learn REOPEN LOG and wire bullets | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sq.3](bob-cli-sq.3.md) | Task anatomy role model, TA vectors, and contract page | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sq.4](bob-cli-sq.4.md) | Ledger-tools anatomy forest pinned to the TA vectors | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-sq.5](bob-cli-sq.5.md) | Anatomy marks infrastructure and log marks | ✓ closed | medium | 2026-12-01 | 1 | 2 |
| [bob-cli-sq.6](bob-cli-sq.6.md) | Link-line and wire marks plus the relation wrap fix | ✓ closed | medium | 2026-12-01 | 1 | 2 |
| [bob-cli-sq.7](bob-cli-sq.7.md) | Publish the note bullet glossary term and task anatomy decision | ◐ in_progress | small | 2026-12-01 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sq: Task anatomy marks: only note bullets wear the dot [in_progress]"]
    n1["bob-cli-sq.1: Rust classifier knows REOPEN LOG and Gmail wire bullets [closed]"]
    n2["bob-cli-sq.2: Plugin twins learn REOPEN LOG and wire bullets [closed]"]
    n3["bob-cli-sq.3: Task anatomy role model, TA vectors, and contract page [closed]"]
    n4["bob-cli-sq.4: Ledger-tools anatomy forest pinned to the TA vectors [closed]"]
    n5["bob-cli-sq.5: Anatomy marks infrastructure and log marks [closed]"]
    n6["bob-cli-sq.6: Link-line and wire marks plus the relation wrap fix [closed]"]
    n7["bob-cli-sq.7: Publish the note bullet glossary term and task anatomy decision [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sq.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sq.1.md) | [bob-cli-sq.1](bob-cli-sq.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-sq.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.2/README.md) | [bob-cli-sq.2](bob-cli-sq.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-sq.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sq.3.md) | [bob-cli-sq.3](bob-cli-sq.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-sq.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.4/README.md) | [bob-cli-sq.4](bob-cli-sq.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-sq.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sq.5.md) | [bob-cli-sq.5](bob-cli-sq.5.md) | 2 |
| [bbugyi200.apollo.bob-cli-sq.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.6/README.md) | [bob-cli-sq.6](bob-cli-sq.6.md) | 2 |
| [bbugyi200.apollo.bob-cli-sq.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.7/README.md) | [bob-cli-sq.7](bob-cli-sq.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-sq.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.land/README.md) | [bob-cli-sq](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ca6cc4f`](https://github.com/bobs-org/bob-cli/commit/ca6cc4f12200176eb0d695d6f7b7ff9d4ec951b1) | fix(tasks): classify reopen logs and Gmail wires | [bob-cli-sq.1](bob-cli-sq.1.md) | 2026-12-01 12:36:50 EST |
| bob-plugins | [`bob-plugins@6ed82c0`](https://github.com/bobs-org/bob-plugins/commit/6ed82c08c3d0ddff527344fee8d987442d112491) | fix(tasks): teach plugin twins REOPEN LOG and Gmail wires | [bob-cli-sq.2](bob-cli-sq.2.md) | 2026-12-01 13:10:20 EST |
| bob-cli | [`48f51a6`](https://github.com/bobs-org/bob-cli/commit/48f51a6b35956c67917626472043cc0dbc32e84b) | feat(tasks): add pure task-anatomy role model and TA vectors | [bob-cli-sq.3](bob-cli-sq.3.md) | 2026-12-01 14:18:09 EST |
| bob-plugins | [`bob-plugins@c239fe9`](https://github.com/bobs-org/bob-plugins/commit/c239fe987165a1fac8a30f3141d7d56c34653a3f) | feat(bob-ledger-tools): add task anatomy forest model with vector fixtures | [bob-cli-sq.4](bob-cli-sq.4.md) | 2026-12-01 14:44:38 EST |
| bob-cli | [`895b74e`](https://github.com/bobs-org/bob-cli/commit/895b74e0987c9b1ab6bf64b128c2c6d5ec2e39da) | docs(task-anatomy): document log mark geometry | [bob-cli-sq.5](bob-cli-sq.5.md) | 2026-12-01 15:49:59 EST |
| bob-plugins | [`bob-plugins@b3c3bfc`](https://github.com/bobs-org/bob-plugins/commit/b3c3bfc3b9457eac8a692822b1ea94ab17ef477c) | feat(bob-ledger-tools): add task anatomy log marks | [bob-cli-sq.5](bob-cli-sq.5.md) | 2026-12-01 15:50:38 EST |
| bob-cli | [`c1cc6eb`](https://github.com/bobs-org/bob-cli/commit/c1cc6eb30e48a838f1240d8f1c3cc41a9cc16172) | docs(task-anatomy): document link and wire mark geometry | [bob-cli-sq.6](bob-cli-sq.6.md) | 2026-12-01 16:55:15 EST |
| bob-plugins | [`bob-plugins@38f5880`](https://github.com/bobs-org/bob-plugins/commit/38f5880cc97ed1a9e78156d02d27dce680fd9dbd) | feat(bob-ledger-tools): add task anatomy link and wire marks | [bob-cli-sq.6](bob-cli-sq.6.md) | 2026-12-01 16:56:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.13.1.land--3][1] | Check whether the task-anatomy epic already budgets its CodeMirror extension in the editor CPU gate | 1 |
| read-by | [agent:bob-cli-sq.2][2] | Need epic scope for phase sq.2 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s9.13.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.2/README.md

<!-- sase:referenced-by:end -->
