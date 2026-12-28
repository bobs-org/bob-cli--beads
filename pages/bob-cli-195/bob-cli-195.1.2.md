# Bead: bob-cli-195.1.2 — Capture and bob task close-after finish waiting tasks

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.2` · **Size:** medium
**Created:** 2026-12-27 23:04:02 EST · **Closed:** 2026-12-28 04:36:16 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

close: run the planner once at the end of every capture batch and in bob task relate, add the bob task close-after command with a dry run and JSON, and show closed and held tasks in the preview, with before-and-after bench numbers.

## Notes

[2026-12-28T09:14:25Z · bob-cli-195.1.2] PROPOSED FOLLOW-UP: Stabilize completion::vault::deadline_override_keeps_working under full-suite load — in check 942cb112a4d36b1b2ac6a8d886533a59 the deadline abc case returned no cash route. The exact test passed immediately on the same CLI test binary and passed in the previous full check.

[2026-12-28T09:36:16Z · bob-cli-195.1.2] Verified capture, Pomodoro, labels, offer verdicts, move/free replacements, dependent recovery, cancellation, rollback and guarded dry/live idempotent task close-after. RUST_TEST_THREADS=6 sase tool run check 7a3c58d3677b8660ee3d9bedb31626f3 passed on the unchanged final tree (18,689 passed, six ignored). Docs check with BOB_BIN passed all gates and 450 tests. Apollo debug, 120 paired previews, p50/p95 ms before to after: plain 55.5/70.3 to 53.8/66.1, !work:ship 158.5/201.3 to 189.1/226.5. No epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-195.1.1](bob-cli-195.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.5](bob-cli-195.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.7](bob-cli-195.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.2/README.md) | [bob-cli-195.1.2](bob-cli-195.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`dfed65d`](https://github.com/bobs-org/bob-cli/commit/dfed65d120f8c1395891d9d7aee7747150918c8e) | feat(tasks): close waiting tasks after capture and repair missed finishes | [bob-cli-195.1.2](bob-cli-195.1.2.md) | 2026-12-28 06:22:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-195.1.6--2][2] | Check whether previous full-suite runs captured verification on the same base and compare retry strategy | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.6.md

<!-- sase:referenced-by:end -->
