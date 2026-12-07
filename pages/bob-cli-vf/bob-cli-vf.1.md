# Bead: bob-cli-vf.1 — Resolve reading-task parents lazily, once per scan

[Bead Pages](../README.md) / [bob-cli-vf](README.md) / bob-cli-vf.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8a.plan.md) · **Assignee:** `bob-cli-vf.1` · **Size:** medium
**Created:** 2026-12-06 21:42:35 EST · **Closed:** 2026-12-07 06:48:28 EST
**Plan:** [202612/highlights\_cmd\_s\_scoped\_ref\_scan.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md)

## Description

parent-once: cache read-only parent candidates per ScanContext, evaluate archive_source_open only on reopen, add a scaling guard, and measure the full-scan CPU drop.

## Notes

[2026-12-07T11:48:07Z · bob-cli-vf.1] MEASUREMENT (apollo, live ~/bob vault, 865 lib PDFs; release builds of base e0af0904 vs this phase; `bob ref scan -n -d -f json` with private XDG_CACHE_HOME/XDG_STATE_HOME per binary, one warm-up run then 2 measured runs; host load avg 6-16 from other agents). BEFORE: user 291.4/312.0 s, sys 19.3/20.4 s, wall 1:08/1:39, max RSS 587/592 MB (warm-up 291.2 s user, 1:16 wall). AFTER: user 93.4/92.5 s, sys 3.4/3.5 s, wall 0:57/0:57, max RSS 334/337 MB (warm-up 98.3 s user, 1:01 wall). ~3.1x less user CPU (report expected ~303 -> ~101), ~6x less sys CPU, ~43% less RSS. Dry-run JSON reports are identical apart from generated_at (865 pdfs, all unchanged). Dry runs no longer write snapshot-facts.json; they still persist ref-task-facts.json (RefTaskIndex) on a cache miss, which this phase did not change.

[2026-12-07T11:48:15Z · bob-cli-vf.1] PROPOSED FOLLOW-UP: Silence two test-build warnings in files this phase did not touch — duplicate #[test] attribute at src/native/capture_project_note.rs:1116 and noop .clone() on &str at src/native/records/render.rs:3544; neither fails just check today.

[2026-12-07T11:48:28Z · bob-cli-vf.1] Verified: ScanContext caches read-only parent candidates (OnceLock, fresh per build/refresh); archive_source_open is a lazy closure evaluated only on reopen; resolver uses resolve_parent_in over the cached set. New tests: reading_plan laziness (no reopen -> 0 source checks/0 resolver calls; reopen -> exactly 1), parent_once vault tests (no-reopen archived ref: consulted_parent_targets=false and 0 candidate scans; reopen into open parent; inbox fallback for closed and missing parent; scaling guard N=2 and 4N=8 archived PDFs -> <=1 candidate scan, counted thread-wide incl. uncached paths), CLI dry-run scan leaves snapshot-facts.json byte-identical. Mutation check: reverting to uncached writable resolve_parent fails the scaling guard (8 PDFs -> 4 scans) and the dry-run cache test. just check green (fmt, clippy gate, all tests; goldens unchanged, no coherence test needed edits). Live vault: user CPU 291-312 s -> 92-98 s, sys ~20 s -> ~3.5 s, RSS ~590 MB -> ~335 MB, identical dry-run reports (see measurement note).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vf.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.1/README.md) | [bob-cli-vf.1](bob-cli-vf.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`95e6968`](https://github.com/bobs-org/bob-cli/commit/95e6968999f639b7490f39cea00f998339ab31b6) | perf(ref): resolve reading-task parents lazily, once per scan | [bob-cli-vf.1](bob-cli-vf.1.md) | 2026-12-07 06:49:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vf.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vf.1/README.md

<!-- sase:referenced-by:end -->
