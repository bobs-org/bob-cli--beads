# Bead: bob-cli-s9.19.3.1.1 — Keep the freshness per-note cache incremental for undated Tasks dates

[Bead Pages](../README.md) / [bob-cli-s9.19.3.1](bob-cli-s9.19.3.1.md) / bob-cli-s9.19.3.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) · **Assignee:** `bob-cli-s9.19.3.1.1` · **Size:** small
**Created:** 2026-12-04 12:33:16 EST · **Closed:** 2026-12-04 12:53:59 EST
**Plan:** [202612/burst\_long\_task\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md)

## Description

freshness-snapshot: in bob-plugins, make freshnessSnapshotDateField represent a Tasks 8.x TasksDate wrapper with a null moment, so freshnessBuildMemo stops clearing its per-note cache and re-evaluating every task on each Tasks cache update, with unit tests and a deploy.

## Notes

[2026-12-04T17:53:44Z · bob-cli-s9.19.3.1.1] freshness-snapshot result (bob-plugins, uncommitted at note time; deployed with `bob plugins sync -p bob-ledger-tools` from upstream e8fb1e62 + this change; vault main.js byte-identical to the checkout). Fix in src/225-plugin-freshness-note-cache.js: (1) a Tasks 8.x TasksDate wrapper (`task.due/start/scheduled/created`) snapshots as its moment; a null/undefined moment = ["n"], a valid one = ["date", local YYYY-MM-DD]; a throwing `moment` getter stays unrepresentable. Audit found two more fallbacks a normal Tasks task reaches, both fixed: (2) `task.recurrence` is a Tasks Recurrence object, which freshnessSnapshotAtom rejected, so any recurring task disabled the cache; it now snapshots as ["recurrence", toText()] (the row reads only its truthiness). (3) An invalid moment (Tasks keeps one for a malformed date like 2026-02-30) now snapshots as ["date","invalid"]; the row adapter already reads it as no date. status/tags/dependsOn/lineNumber/path/done getters were already representable. planCoerceDate is unchanged. Tests: 5 new cases in scripts/test-ledger-tools-freshness-incremental.cjs (already in test:unit) with MomentStub/TasksDateStub/RecurrenceStub/TasksTaskStub; 4 of them fail on the pre-fix bundle. They cover representable dated and undated signatures, a due date added or removed changing only that note signature, an edit re-evaluating only its note while an identity change re-evaluates exactly that note plus its dependent (counted freshnessEvaluateNoteTasks calls), and memo queue/counts/lints/ranks equal to a cold full rebuild. An unreadable moment still falls back to a full re-evaluation. `npm test` exit 0: 11,264 unit tests passed with 0 failures, 47/47 perf. MEASUREMENT (one-off uncommitted script, node on athena): 5,000 Tasks-shaped tasks across 250 notes, with 75% undated due, every 7th recurring, and inline [fresh::] fields. Each rebuild edits one task; 35 rebuilds after 5 warmups, 3 runs per build. BEFORE (2d01b203 bundle): 250/250 notes re-evaluated every rebuild, memo build median 108.9/106.9/104.5 ms (p95 126.3/115.9/116.8). AFTER: 1 note re-evaluated (max 1), build median 75.8/75.1/75.6 ms (p95 92.3/88.7/84.9). Cold first build is slower after: 268-308 ms vs 183-202 ms, because the signature pass no longer bails at the first unrepresentable note. CPU profile of the after run (41 builds): freshnessNoteInputSignature is 2127 of 2962 ms of freshnessBuildMemo inclusive time (about 72%; JSON.stringify self time 786 ms, date fields 451 ms); note evaluation is only 167 ms.

[2026-12-04T17:53:50Z · bob-cli-s9.19.3.1.1] PROPOSED FOLLOW-UP: Cut the freshness per-note signature pass below the Long Task line — with the cache now incremental, freshnessBuildMemo still costs about 75 ms per Tasks cache update at 5,000 tasks, about 52 ms of it in the O(all tasks) freshnessNoteInputSignature pass (labelled field arrays per task + JSON.stringify per note + 12 date getters per task). That is still above 50 ms, so the freshness-status-bar lane may still register lane-attributed idle Long Tasks in burst-acceptance. Candidates: a flat string key instead of JSON over labelled arrays, skipping date getters that mirror an already-snapshotted *Date field, or other cheaper equality checks; keep evaluation read-time (decisions:ready-is-freshness-gated) and keep memo/queue/counts/lints identical to a full rebuild. Measured in this bead's previous note.

[2026-12-04T17:53:59Z · bob-cli-s9.19.3.1.1] TasksDate wrappers (null moment -> ["n"]), Tasks Recurrence objects, and invalid moments are now representable in the freshness note signature, so freshnessBuildMemo stays incremental. 5 new incremental tests (4 fail on the pre-fix bundle). npm test exit 0 (11,264 unit passed / 0 failed, 47/47 perf). Deployed via bob plugins sync (vault main.js matches the checkout). 5,000-task/250-note one-note-change rebuild: 250 -> 1 note re-evaluated, memo build median ~107 -> ~75 ms. The remaining cost is the signature pass (PROPOSED FOLLOW-UP noted).

## Dependencies

- **Blocks:** [bob-cli-s9.19.3.1.3](bob-cli-s9.19.3.1.3.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.1/README.md) | [bob-cli-s9.19.3.1.1](bob-cli-s9.19.3.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7df35a6`](https://github.com/bobs-org/bob-plugins/commit/7df35a6309898b8b0ff71ad77128f45d94d90335) | perf(ledger): keep the freshness note cache incremental for Tasks dates | [bob-cli-s9.19.3.1.1](bob-cli-s9.19.3.1.1.md) | 2026-12-04 12:54:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.3.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-s9.19.3.1.2][2] | Compare freshness-snapshot phase results with the lane-trace sample showing freshness-status-bar still slow | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md

<!-- sase:referenced-by:end -->
