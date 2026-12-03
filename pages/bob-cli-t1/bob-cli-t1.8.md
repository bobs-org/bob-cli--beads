# Bead: bob-cli-t1.8 — capture-related back under its 50 ms gate with counter guards

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.8` · **Size:** medium
**Created:** 2026-12-02 09:13:16 EST · **Closed:** 2026-12-02 14:19:37 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

related: make capture-related reuse the lean task-bearing scan, skip the corpus for record-only drafts, and bring the archive pair census under the shared vault cache (the bob-cli-jg remedy). Replace its flaky wall-clock test gates with counter guards (the bob-cli-bo remedy).

## Notes

[2026-12-02T19:18:41Z · bob-cli-t1.8] bob-cli-jg fully resolved for cached census consumers: capture-related uses ArchivePairIndex::read_vault_cached; ref list uses read_vault_filtered_cached_with_paths; stats already builds pairs from cached stats-facts bodies. Mutating consumers (collect-done writers, highlights-ref, ref insert, migrate-tasks) keep uncached read_vault. The old 60s TTL PairCensusCache is gone; archive-pairs is schema 1 on the shared vault_cache (BOB_NO_CACHE and BuildIdentity apply).

[2026-12-02T19:18:56Z · bob-cli-t1.8] Athena warm capture-related floor on this SHA: p50 309.7 ms, p95 311.8 ms, max 311.8 ms (buy milk, 5 measured runs, 1 warmup, private per-binary cache, BOB_DIR=~/bob, release bob). Prior athena baseline was p95 342 ms. Mac was reachable for roost status (lid open, roost off) then SSH timed out on rsync/build, so Mac p95 of this SHA is left to accept. Goldens tests/fixtures/capture_related/*.json stayed byte-identical. Pair unit 25/25, capture_related unit 23/23 including warm_discover_reuses_snapshot_bodies_and_cached_census and record_only_draft_skips_the_task_corpus; CLI related goldens plus wide-vault same-title smoke passed.

[2026-12-02T19:19:08Z · bob-cli-t1.8] PROPOSED FOLLOW-UP: just lint deny-gate errors outside this phase — cargo clippy with justfile rustc_gate/clippy_gate fails on pre-existing clippy::collapsible_if in src/native/capture_drawers.rs:491 and :648 and src/native/relation_labels/scan.rs:224 and :490, plus clippy::items_after_test_module in src/native/capture_complete/cli.rs:584. None of those files are in this phase diff; our capture_related/pair/related.rs files are clean under the same gates.

[2026-12-02T19:19:09Z · bob-cli-t1.8] PROPOSED FOLLOW-UP: just docs-check search smoke fails on query note_goto (expected under /reference/capture-syntax/#double-slash-picker). Unrelated to vault-cache.md / capture-performance.md edits in this phase; lint, generated drift, Zensical, URLs, lychee, and edit-links passed.

[2026-12-02T19:19:37Z · bob-cli-t1.8] Verified lean scan + archive-pairs vault_cache + record-only skip + counter guards. Pair unit 25/25; capture_related unit 23/23 (warm zero body opens / one census walk; record-only zero corpus); CLI related goldens byte-identical plus wide-vault same-title smoke. Athena warm p95 312 ms; Mac SSH timed out after roost, left to accept. bob-cli-jg fully resolved for cached census consumers. No --epic-symbol leftovers. Pre-existing just lint and docs-check search-smoke failures recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.7](bob-cli-t1.7.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.8/README.md) | [bob-cli-t1.8](bob-cli-t1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f895e94`](https://github.com/bobs-org/bob-cli/commit/f895e94e00d0de993d08dacccf356b44bbc1d59d) | perf(capture): cache archive pairs and drop related wall-clock gates | [bob-cli-t1.8](bob-cli-t1.8.md) | 2026-12-02 14:20:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.8][1] | Need notes and design file as JSON | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.8/README.md

<!-- sase:referenced-by:end -->
