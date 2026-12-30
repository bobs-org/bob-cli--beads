# Bead: bob-cli-1ax.1.1 — Task marks in bob and in the agenda JSON

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.1` · **Size:** medium
**Created:** 2026-12-29 23:10:15 EST · **Closed:** 2026-12-30 01:22:06 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

core: write the marks contract, catalog, and vectors, build the one module in bob that computes a task's marks, and add them to the agenda JSON.

## Notes

[2026-12-30T06:21:37Z · bob-cli-1ax.1.1] PROPOSED FOLLOW-UP: bench_capture copies the whole live Bob cache for each binary — with a 1 GB cache on apollo a one-lane run did not finish in 60-90 s; skip or limit the copy. Workaround (documented in docs/develop/capture-performance.md): set XDG_CACHE_HOME to an empty folder.

[2026-12-30T06:21:55Z · bob-cli-1ax.1.1] PROPOSED FOLLOW-UP: agenda lane has no Mac or athena numbers yet — this phase ran on apollo only (largest p95 rise 6%, control copy of the baseline 7%); run scripts/dev/bench_capture -o agenda on the Mac before accepting the epic.

[2026-12-30T06:22:06Z · bob-cli-1ax.1.1] Marks contract (docs/task-link-marks.md#capture-panel), catalog, 76 vectors, src/native/task_link_marks, and marks on agenda items, subtask lines and Snoozed rows. sase tool run check passed (52909671ef2bce2aeef68570d4e15897); docs-check passed; bench_capture tests passed. agenda-task-marks.json covers every agent state and was read by eye. On the real vault, 2026-12-29's machines and states match the agent notes. Release A/B on apollo: agenda p95 rises at most 6% (baseline control 7%), unmarked output byte-identical. Mac and athena not measured.

## Dependencies

- **Blocks:** [bob-cli-1ax.1.2](bob-cli-1ax.1.2.md) ◐ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.3](bob-cli-1ax.1.3.md) ◐ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.4](bob-cli-1ax.1.4.md) ◐ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.5](bob-cli-1ax.1.5.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.1/README.md) | [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c7e9051`](https://github.com/bobs-org/bob-cli/commit/c7e905110f46af2058e2d5504382f0ed25ad60f6) | feat(capture): send Obsidian's task marks with the agenda | [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) | 2026-12-30 01:23:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ax.1.1][1] | Check notes before closing | 2 |
| read-by | [agent:bob-cli-1ax.1.5--1][2] | Check how completed sibling phase bead recorded verification note and close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.5.md

<!-- sase:referenced-by:end -->
