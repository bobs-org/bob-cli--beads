# Bead: bob-cli-15n.1 — Map task TODOs to the exact draft in capture-parse

[Bead Pages](../README.md) / [bob-cli-15n](README.md) / bob-cli-15n.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15e.w0--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15e.w0.md) · **Assignee:** `bob-cli-15n.1` · **Size:** medium
**Created:** 2026-12-23 22:33:21 EST · **Closed:** 2026-12-24 05:26:03 EST
**Plan:** [202612/capture\_live\_todo\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_live_todo_marks.md)

## Description

draft-marks: Add optional whole-input TODO marks from Bob's existing editor parse and task detector. Own source mapping, parse fixtures and docs, and the parse benchmarks.

## Notes

[2026-12-24T10:25:40Z · bob-cli-15n.1] Parse benchmarks (athena, warm live vault, release builds). BASE = 380623569; CANDIDATE = 380623569 + this phase. scripts/dev/bench_capture -w 2 -r 20; p50/p95 ms, stdout bytes:
- parse-plain 8.72/9.12 -> 8.99/9.62, 178 -> 178
- parse-typed 11.36/12.30 -> 11.76/13.40, 338 -> 338
- parse-link 9.00/10.01 -> 9.07/10.66, 318 -> 318
- parse-after-commit 8.62/10.47 -> 8.90/9.84, 178 -> 178
- existing-task edit (3 marks) 12.71/15.06 -> 13.61/15.32, 743 -> 902
- 6.2 KB multiline draft (43 marks), both binary orders: 17.85/22.60 -> 19.28/20.43 and 17.37/19.72 -> 18.75/19.98, 19524 -> 22426
- contract example (2 marks) 9.36/10.71 -> 11.23/19.75, 606 -> 712. That p50 sat at the 20% limit on a loaded host, so it was rerun with the binaries alternating, 200 runs each: 8.71/10.76 -> 10.18/12.05 = +17.0% p50, +12% p95, about 1.5 ms. Same draft without the marker word: -0.3%. No lane is over 20% in the 200-run measurement.
Deviations: the bench got a private cache holding only the live themes, relations and drawers caches, because it copies the whole live cache per binary. dry-run-link refuses the %o:agent and recipe drafts for agents, and that guard was not bypassed; without them, on ada0801c9, it measured 16.0/19.2 -> 15.4/27.3 (example) and 76.1/83.9 -> 73.1/142.7 (edit), with identical bytes. This phase does not touch dry runs.

[2026-12-24T10:25:47Z · bob-cli-15n.1] PROPOSED FOLLOW-UP: scripts/dev/bench_capture stalls on a large live cache — seed_private_cache copies all of ~/.cache/bob-cli for each binary (2.4 GB with about 179k vault-cache entries on athena), so a parse-only run hit a 15-minute timeout. Seed only the caches the selected lanes read; with themes, relations and drawers (5.4 MB) the same lane took 4 seconds.

[2026-12-24T10:26:03Z · bob-cli-15n.1] capture-parse now adds optional todo_marks: the draft's unfinished TODOs as UTF-8 byte ranges of the whole input, read by the existing detector from an in-memory task block per item. Verified on 886620596 plus this change: sase tool run check passed (fmt, clippy, 18,067 tests, 0 failures) and just docs-check passed. The contract example returns exactly the planned ranges. On 380623569, base and candidate JSON matched after removing todo_marks on 13,143 drafts, 5,856 of them with marks. 24 drafts match the marks bob capture --dry-run reports; a new project note could not be compared that way because a dry run returns only its ^prj line. No parse lane regressed over 20%; the worst is the short example at +17% p50 (1.5 ms). Figures and deviations are in the notes. Versions and the grammar revision are unchanged by this phase.

## Dependencies

- **Blocks:** [bob-cli-15n.3](bob-cli-15n.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15n.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.1/README.md) | [bob-cli-15n.1](bob-cli-15n.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d3f6c2a`](https://github.com/bobs-org/bob-cli/commit/d3f6c2a63c779db0594f0681fa4a6f0b575062a8) | feat(capture): mark a draft's TODOs in capture-parse | [bob-cli-15n.1](bob-cli-15n.1.md) | 2026-12-24 05:27:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15n.1][1] | Need the phase scope and design file | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15n.1/README.md

<!-- sase:referenced-by:end -->
