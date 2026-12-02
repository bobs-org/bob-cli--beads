# Bead: bob-cli-t1.1 — Capture lane benchmark, baseline, and performance runbook

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.1` · **Size:** medium
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-02 09:42:27 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:3e7c8382ada5351168a964ac | attached via sase artifact create --bead |
| related | file:explicit:b98e4f7433c8bb695489356f | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

bench: add a stdlib-Python capture-lane benchmark (fixed drafts per lane; p50/p95, peak RSS, and payload bytes; A/B across binaries; read-only on the vault; runs on athena and on the Mac over SSH). Record the athena and Mac baselines as artifacts, and start docs/develop/capture-performance.md with the provisional budgets.

## Notes

[2026-12-02T14:42:06Z · bob-cli-t1.1] Baselines recorded 2026-12-02. roost is not installed on athena; Mac was reached with `ssh mac`. DATE unset, private per-binary cache, 5 runs + 1 warmup, BOB_DIR=~/bob, installed bob 0.6.0.

Artifacts: file:explicit:b98e4f7433c8bb695489356f (athena), file:explicit:3e7c8382ada5351168a964ac (Mac).

Drafts: plain `buy milk`; typed `#build buy milk`; routed `@bob new task`; start `=build`; link `@bob:gap-notes`; rewrite `/`; star `buy milk *`. Go To sigil: athena `/`, Mac `\`.

Mac p50/p95 ms, bytes, rows:
rewrite-alias 16.1/17.5, 247 B, 0
parse-plain 21.3/25.9, 178 B, 0
parse-typed 28.7/32.9, 338 B, 0
parse-link 22.3/28.2, 284 B, 0
parse-after-commit 3188/3702, 178 B, 0
complete-hash 26.3/48.2, 2674 B, 7
complete-eq 24.4/48.7, 2552 B, 7
complete-caret 52.2/60.0, 4805 B, 15
complete-at 280/288, 19485 B, 109
complete-colon 309/320, 279234 B, 614
complete-slash 316/330, 262533 B, 614
complete-plus 293/347, 256787 B, 614
complete-bang 499/547, 277176 B, 616
complete-wikilink-task 562/609, 2817214 B, 5709
complete-star 742/804, 261313 B, 615
complete-tilde 787/810, 2546561 B, 5709
complete-amp 1312/1618, 2435997 B, 5709
complete-wikilink-note 1568/1648, 2183 B, 20
dry-run-plain 15.1/24.7, 898 B, 0
dry-run-typed 54.7/63.2, 1302 B, 0
dry-run-link 123/140, 1789 B, 0
dry-run-start 227/262, 1739 B, 0
dry-run-routed 1554/1729, 877 B, 0
capture-related 349/370, 184 B, 0
capture-targets 210/319, 26641 B, 109

athena p50/p95 ms:
rewrite-alias 5.2/5.4; parse-plain 9.7/10.5; parse-typed 11.9/12.1; parse-link 9.8/14.3; parse-after-commit 2474/2484; complete-hash 9.9/10.1; complete-eq 9.7/10.2; complete-caret 22.6/25.4; complete-at 184/201; complete-plus 200/211; complete-slash 201/216; complete-colon 203/225; complete-wikilink-task 219/224; complete-amp 224/230; complete-bang 200/204; complete-star 345/347; complete-tilde 368/374; capture-targets 198/212; capture-related 325/342; dry-run-plain 10.0/10.9; dry-run-typed 38.4/43.4; dry-run-link 92.4/433; dry-run-start 170/184; dry-run-routed 1209/1226; complete-wikilink-note 1367/1385.

Verified: python3 -B scripts/dev/test_bench_capture.py (9 tests); just check-scripts. just docs-check fails on unmodified docs/reference/capture-syntax.md (6056 words, cap 6000).

[2026-12-02T14:42:11Z · bob-cli-t1.1] PROPOSED FOLLOW-UP: just docs-check fails on unmodified docs/reference/capture-syntax.md (6056 words, cap 6000 for reference/); reproduces on the clean base tree at a5d1823b and is unrelated to this phase.

[2026-12-02T14:42:27Z · bob-cli-t1.1] Added scripts/dev/bench_capture (stdlib, A/B, p50/p95/RSS/bytes, vault git-status, DATE unset, private cache). Self-test in just check-scripts. Recorded athena and Mac baselines as file:explicit:b98e4f7433c8bb695489356f and file:explicit:3e7c8382ada5351168a964ac. Started docs/develop/capture-performance.md with re-settled provisional Mac budgets. python3 -B scripts/dev/test_bench_capture.py and just check-scripts passed. just docs-check fails on pre-existing capture-syntax.md over-budget (proposed follow-up).

## Dependencies

- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.3](bob-cli-t1.3.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.4](bob-cli-t1.4.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.1/README.md) | [bob-cli-t1.1](bob-cli-t1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5b575c3`](https://github.com/bobs-org/bob-cli/commit/5b575c3d37c702768918772c970297542a8a66e9) | feat(dev): add capture-lane benchmark and Mac/athena baselines | [bob-cli-t1.1](bob-cli-t1.1.md) | 2026-12-02 09:44:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.1][1] | Need the phase scope, notes, design file, and epic DECISIONS | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.1/README.md

<!-- sase:referenced-by:end -->
