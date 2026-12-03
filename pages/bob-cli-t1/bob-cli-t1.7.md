# Bead: bob-cli-t1.7 — Lean task-bearing target scans for +, :, /, @, and \[\[

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.7` · **Size:** medium
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-02 13:34:24 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

link-lanes: give capture_link_tasks::discover and route completion a lean target scan that never opens record or notebook notes and takes bodies from the warm snapshot instead of rereading them. Move the [[ NoteIndex onto a vault_cache namespace. Warm/cold/bypass byte-identity tests and zero-open counters guard it.

## Notes

[2026-12-02T17:40:39Z · bob-cli-t1.7] --list

[2026-12-02T18:33:56Z · bob-cli-t1.7] Link-lanes A/B (athena debug, BOB_DIR=~/bob, 5 runs + 1 warmup, private per-binary cache): complete-plus p50 613.1->440.0ms p95 619.2->449.4ms 258003B identical; complete-colon p50 612.5->430.5ms p95 620.1->448.3ms 280501B identical; complete-slash(backslash goto) p50 612.4->435.4ms p95 615.1->478.5ms 262542B identical; complete-at(route, unchanged path) p50 499.9->495.7ms p95 512.7->498.9ms 19485B identical; complete-wikilink-note p50 8111.4->6231.0ms p95 8181.6->6629.3ms 2183B identical. Debug-profile deltas only; release A/B and Mac numbers owed to accept (roost not found).

[2026-12-02T18:34:07Z · bob-cli-t1.7] PROPOSED FOLLOW-UP: docs-check search smoke fails identically on clean base (1 of 141: query note_goto not under /reference/capture-syntax/#double-slash-picker); unrelated to link-lanes, needs its own triage.

[2026-12-02T18:34:12Z · bob-cli-t1.7] Route completion (@) keeps the full notebook-inclusive inventory on its read-only policy: its rows need record/notebook targets, so the lean scan cannot serve it; verified route_candidates unchanged. ^ ActiveTask untouched per plan (gated on a bench overage).

[2026-12-02T18:34:24Z · bob-cli-t1.7] Lean task-bearing scan + cached [[ index land with byte-identical output. +/:/ lanes take bodies from the warm snapshot (LINK_TASK_FALLBACK_READS==0 warm, no record/notebook/done opens); [[ facts live in wikilink-facts (warm parses 0 bodies, inbound derived). Guards: 2 unit tests + subprocess warm/cold/bypass parity for + : \ @ [[. Athena debug A/B: +/:/slash ~30% faster, [[ ~23% faster, @ unchanged; all bytes identical. Verified: lib 284 pass (touched modules), cli integration 110 pass, capture_cache 10 pass, fmt clean, repo clippy gate clean for touched files (remaining gate errors + 4 lib failures + 1 docs search-smoke reproduce on clean base). Release A/B + Mac numbers owed to accept.

## Dependencies

- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.6](bob-cli-t1.6.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.8](bob-cli-t1.8.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.7/README.md) | [bob-cli-t1.7](bob-cli-t1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d6bbf9b`](https://github.com/bobs-org/bob-cli/commit/d6bbf9bdbda99702ba4ca46a8a8fd067be12f1f9) | feat(capture): add link-lanes scan with cached wikilink index | [bob-cli-t1.7](bob-cli-t1.7.md) | 2026-12-02 13:35:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.7][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-tk.1][2] | Check whether complete-slash latency budget miss is already tracked | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.1/README.md

<!-- sase:referenced-by:end -->
