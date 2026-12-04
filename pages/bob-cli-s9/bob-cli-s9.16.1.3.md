# Bead: bob-cli-s9.16.1.3 — Replace navigation recovery and picker scans

[Bead Pages](../README.md) / [bob-cli-s9.16.1](bob-cli-s9.16.1.md) / bob-cli-s9.16.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.16](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.md) · **Assignee:** `bob-cli-s9.16.1.3` · **Size:** medium
**Created:** 2026-12-01 16:45:28 EST · **Closed:** 2026-12-01 21:02:23 EST
**Plan:** [202612/dependency\_gestures\_incremental\_freshness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md)

## Description

navigation: integrate warm candidates into dependency recovery and dependency and relation stage fallbacks, preserving gesture writes and tightening the performance gate.

## Notes

[2026-12-02T02:02:06Z · bob-cli-s9.16.1.3] PROPOSED FOLLOW-UP: test-ledger-tools-daily-context-incremental.cjs fails identically on the clean base tree (verified via stash); pre-existing, unrelated to navigation warm integration

[2026-12-02T02:02:15Z · bob-cli-s9.16.1.3] PROPOSED FOLLOW-UP: test-editor-update-cpu-performance.cjs fails identically on the clean base tree (missing codemirror state module); already tracked per bob-cli-s9.16.1.2 notes, pre-existing and unrelated to navigation warm integration

[2026-12-02T02:02:23Z · bob-cli-s9.16.1.3] Warm candidates integrated into navigation: recovery helper tries the warm inventory first with legacy full-scan fallback; dependency/relation/linked-from refreshes use warm snapshots with generation-guarded abort and buffer re-overlay. Verified: new test-navigation-warm-integration (6 tests, byte-identical warm vs legacy incl. stale-metadata content-only target, hidden duplicate, archived prereqs, link-only note, all 8 caller families, write-guard preservation); performance suite 12/12 (zero reads on verified warm, one read per dirty note, bounded concurrency, search causes no reads, cancellation stops batches); benchmark navigation firstAccess 27->26 (buffered owner skips disk); npm run validate exit 0; deployed via bob plugins sync after documented catch-up merge. Two pre-existing clean-tree failures recorded as PROPOSED FOLLOW-UPs.

## Dependencies

- **Depends on:** [bob-cli-s9.16.1.2](bob-cli-s9.16.1.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.16.1.6](bob-cli-s9.16.1.6.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.16.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.3/README.md) | [bob-cli-s9.16.1.3](bob-cli-s9.16.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ddcd116`](https://github.com/bobs-org/bob-plugins/commit/ddcd116b2b14871132b25b96dabd3828efaf6fbd) | feat(nav): integrate warm candidates into dependency recovery and stage fallbacks | [bob-cli-s9.16.1.3](bob-cli-s9.16.1.3.md) | 2026-12-01 21:03:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.16.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-s9.16.1.6--1][2] | Need navigation phase notes on candidate-proportional reads | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.6.md

<!-- sase:referenced-by:end -->
