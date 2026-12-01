# Bead: bob-cli-s9.10.1.7 — Reuse note facts in capture targets and interactive capture readers

[Bead Pages](../README.md) / [bob-cli-s9.10.1](bob-cli-s9.10.1.md) / bob-cli-s9.10.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.7` · **Size:** medium
**Created:** 2026-11-30 18:30:00 EST · **Closed:** 2026-12-01 07:10:29 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-sl][1] | Proposing phase: capture-facts measured task-link completion at ~200 ms and deferred it pending a populating-writer decision |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sl/README.md

<!-- sase:links:end -->

## Description

capture-facts: migrate capture target discovery and remaining measured capture readers to shared facts, preserving record-registry failure and notebook policies; measure capture-pomodoros, completion, and the related-lane budget.

## Notes

[2026-12-01T12:10:00Z · bob-cli-s9.10.1.7] PROPOSED FOLLOW-UP: capture-related breaks the 50 ms Mac related-lane gate (decisions:similar-tasks-are-a-settled-heads-up reopen trigger) — Mac (Apple M1, same 7,628-note vault, installed Dec-1 06:21 build) p95 251.5 ms / median 236.6 over 30 runs; athena (Linux, 64 cores, load ~16) warm p95 370-389 ms, bypass p95 423-460 ms. Predates this phase: the pre-phase athena binary measured p95 413 ms warm; the cost arrived with the Nov records/notebook/album-registry target scan plus the done-archive pair census. Warm athena profile (temporary instrumentation, reverted): snapshot load 135 ms (walk 28, namespace stat+JSON decode 75, fact rebuild 32), AlbumRegistry::from_snapshot 55 ms CPU over all headers, archive pair census 88 ms, done-archive reads 24 ms, routable-note reads 12 ms, process ~25 ms. Reaching 50 ms needs Bryan to decide between the decision-named in-app index and a task-only related corpus that skips record/notebook/album work while preserving registry warnings; partial trims cannot close a 5x gap.

[2026-12-01T12:10:05Z · bob-cli-s9.10.1.7] PROPOSED FOLLOW-UP: cache capture_dependency_tasks::discover for ((, & and * completion — each task-link completion re-reads and task-scans ~6,000 notes (athena ~200 ms; cold, warm, bypass and pre-phase all equal). capture-complete is read-only for the vault cache by policy (d3bb205c, c207dda5), so a dependency-task-facts namespace also needs a decision on which writable reader populates it; capture writes (capture/dependencies.rs, capture_task_id.rs) must keep fresh reads.

[2026-12-01T12:10:10Z · bob-cli-s9.10.1.7] PROPOSED FOLLOW-UP: bring the done-archive pair census under the shared vault cache — collect_done/pair.rs archive-pairs cache ignores BOB_NO_CACHE and the build-identity guard, and after its 60 s TTL it re-walks and stats the whole vault (~88 ms of every capture-related call on athena, identical with BOB_NO_CACHE=1).

[2026-12-01T12:10:15Z · bob-cli-s9.10.1.7] PROPOSED FOLLOW-UP: skip re-serializing unchanged warm envelopes — load_namespace_lenient_at serializes the full envelope (6.9 MB snapshot-facts on the real vault) on every warm writable load only to prove it is unchanged; tracking hit/miss/removal would skip that work for every lenient namespace (cost unmeasured, inside the 75 ms warm namespace load).

[2026-12-01T12:10:29Z · bob-cli-s9.10.1.7] capture-facts verified complete. Landed earlier: e7d91c19/ac7ebee9 (capture targets, notebook policy and album/record inputs reuse cached snapshot-facts; one snapshot load per command, confirmed by strace), 05944905 (calibrator skips record/notebook routes). This turn: (1) fixed a completion regression in vault_cache read-only lenient loads, which digested, double-stat-ed, cloned and twice-serialized a ~7 MB envelope they never persist. Route completion on an unpopulated or invalidated cache went 365 -> 282 ms median (bypass 287, pre-phase 265), and on a warm cache 226 -> 190 ms (pre-phase 265). Writable loads now serialize once. (2) Added the missing matrix tests in tests/capture_cache.rs (alias conflict/shadowing from the current aggregate, partial registry on warm input hides records then recovers, task-only edit, clock change on warm facts, ledger-only agenda edit), all comparing warm with BOB_NO_CACHE byte for byte, plus a vault_cache unit test for the read-only path. Athena release medians, warm/bypass: capture-targets 223/289 ms, capture-pomodoros --tasks 4.9/4.9 (near the 3 ms spawn floor, no namespace needed), section completion 6.3/6.5, task-link completion 202/198 (uncached, follow-up), capture-related 370/436 with p95 389 vs the 50 ms budget. Mac M1 related p95 251.5 ms, so the gate is broken on Mac; this predates the phase (pre-phase athena p95 413) and is recorded as a decision-reopen follow-up. just check: exit 0, 13,847 tests passed, 0 failed, 6 ignored; capture_cache 8/8; vault_cache 12/12. epic-symbols: none.

## Dependencies

- **Depends on:** [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.10.1.4](bob-cli-s9.10.1.4.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.7/README.md) | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e7d91c1`](https://github.com/bobs-org/bob-cli/commit/e7d91c19fa7f9f2017906f727e604fbfeb1fac1f) | feat(capture): reuse cached snapshot facts for targets | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 00:52:15 EST |
| bob-cli | [`ac7ebee`](https://github.com/bobs-org/bob-cli/commit/ac7ebee994f5cea6c60356ee2c663a230af06dd2) | test(capture): fix notebook policy test arguments | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 01:15:06 EST |
| bob-cli | [`0594490`](https://github.com/bobs-org/bob-cli/commit/059449053911a6788875a5e9e5bd9657ff1fceab) | fix(capture): skip non-task routes in related calibration | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 02:41:54 EST |
| bob-cli | [`7932d53`](https://github.com/bobs-org/bob-cli/commit/7932d5318a29971ae348a5c0cd48e8b3303337ab) | perf(cache): parse read-only cache misses like bypass | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 07:11:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.8--7][1] | Assess whether the reconcile clock-boundary test flake is causally part of the capture-target cache phase | 1 |
| read-by | [agent:bob-cli-s9.10.1.7][2] | Check notes left by prior agents on this phase | 2 |
| read-by | [agent:bob-cli-s9.10.1.7--2][2] | Review phase progress notes before appending verification and closing after regression work | 2 |
| read-by | [agent:bob-cli-s9.10.1.7--6][2] | Need assigned epic scope and current closeout evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.8.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.7.md

<!-- sase:referenced-by:end -->
