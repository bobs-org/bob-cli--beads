# Bead: bob-cli-5a — Record rendered In Progress marks and the Task Link Work Log trigger

[Bead Pages](../README.md) / bob-cli-5a

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-56.land` · **Size:** small
**Created:** 2026-10-07 11:13:03 EDT

## Description

Proposed by bob-cli-56.4 note #1. Epic plan `plan:202610/in_progress_task_link_marks.md` phase `docs-verify` says not to edit memory and to propose exactly these two updates. The behavior shipped in bob-plugins (ledger-tools 1.34.0, navigation-hotkeys 2.12.0, task-status-cycler 1.27.0) and is documented in bob-cli `docs/plan.md` under "In Progress marks and the Task Link lane toggle".

Use `/sase_memory_write`. Decisions are immutable once accepted; add a new strand, and do not edit `task-lanes-are-sticky` or `today-is-read-from-the-ledger` in place.

1. New decisions strand `decisions/in-progress-marks-are-rendered.md`. Claim: In Progress marks are rendered, never written; Pomodoro Task Links toggle only Next and In Progress. Cite this epic and `docs/plan.md`. The written-marker alternative loses because every dedicated-Task-Link parser accepts only a tomato marker or an embed, and writing status into the daily note repeats the second-copy problem `today-is-read-from-the-ledger` rejected. The toggle stays on Next and In Progress because lanes are sticky and Blocked stays derived.

2. `glossary/work-log.md`. The strand already says an Alt+N release of an In Progress task prompts for an optional summary. Add the same trigger for Alt+[ / Alt+] on a Pomodoro Task Link when the task moves from In Progress back to Next: the summary is prepended newest-first, and a blank summary moves the task and writes no Work Log entry.

---

\## Memory update

- **Path:** `decisions/in-progress-marks-are-rendered.md`

Add decisions/in-progress-marks-are-rendered.md with the claim "In Progress marks are rendered, never written; Pomodoro Task Links toggle only Next and In Progress", citing epic bob-cli-56 and docs/plan.md, including why a written marker was rejected. Also update glossary/work-log.md so the Alt+[ / Alt+] In Progress to Next prompt is a Work Log trigger beside the existing Alt+N release sentence: the optional summary is prepended, and a blank summary moves the task without a log entry.

## +1 Evidence

> **+1** by `research.55.cld` · 2026-10-23 06:45:51 EDT
> **Observed since:** 2026-10-23 06:31:52 EDT
>
> Independent finding (rotten-log research, 2026-10-23): glossary/work-log.md still lists only the Ctrl+Shift+Enter unlink and Alt+N release triggers. Two more shipped Work Log triggers are missing: (a) Alt+F / Ctrl+Alt+F on a Pending [/] target asks once for an optional Work Log summary (bob-plugins nav 190-summary-modals.js FreshnessRefreshSummaryModal, 480-review-jump-and-nav-api.js planFreshStampBatchWithWorkLogs; bob-cli docs/freshness.md §5 'Before Alt+F or Ctrl+Alt+F stamps a validated Pending target...'); (b) the Ctrl+Shift+P Schedule review's optional Work summary field for explicitly targeted Next/Pending tasks (docs/projects.md 'Schedule-log reason prompt'; nav 220-property-targets.js isSchedulingWorkLogRawLine). When the strand is updated, list all triggers together.
>
> **References:** research:202610/rotten\_log\_keep\_audit\_trail\_\_cld.md

## References

- research:202610/rotten\_log\_keep\_audit\_trail\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5a: Record rendered In Progress marks and the Task Link Work Log trigger [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-56.land][1] | Confirm the memory task is ready | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:research.0e.cdx][3] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][4] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.55.cld][5] | Check whether it already covers the stale work-log glossary strand | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-56.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.55.cld/README.md

<!-- sase:referenced-by:end -->
