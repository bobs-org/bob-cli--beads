# Bead: bob-cli-1au.1.1 — Bob copies a saved task and places it in a draft

[Bead Pages](../README.md) / [bob-cli-1au.1](bob-cli-1au.1.md) / bob-cli-1au.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1au--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1au.md) · **Assignee:** `bob-cli-1au.1.1` · **Size:** medium
**Created:** 2026-12-29 21:56:32 EST · **Closed:** 2026-12-30 17:24:45 EST
**Plan:** [202612/duplicate\_task\_from\_capture\_panel.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/duplicate_task_from_capture_panel.md)

## Description

bob: let capture-draft read a saved task by picker ref, place the copy in a draft and prove nothing else changed; let capture-related leave out copied tasks. Tests, docs, timings.

## Notes

[2026-12-30T22:24:36Z · bob-cli-1au.1.1] PROPOSED FOLLOW-UP: Flaky test, already tracked by bob-cli-1af — task_merge::merge_dry_run_matches_live_except_for_writes failed once in the full check on 2026-12-30 because the dry and live runs fell in different minutes (created_at 22:15 vs 22:16). It passed 8 of 8 reruns on the same tree.

[2026-12-30T22:24:45Z · bob-cli-1au.1.1] Added capture-draft -t/--task-ref (saved note by picker ref), -a/--at placement with insert and notices, and the before/after proof; capture-related -e now repeats, works with drafts and takes NOTE:LINE:DIGEST. Verified on 525aa8ab5 plus this change: sase tool run check had clippy and fmt clean and every test pass except one unrelated minute-boundary flake (bob-cli-1af; 8/8 on rerun); just docs-check passed in full. Release timings on a static copy of the real vault (Apollo, before the rebase): saved+placed p95 36-38 ms for an empty or one-item draft, 66.7 ms for a 20-item draft (over the 50 ms target); capture-related output without -e is byte-identical and its p95 moved within the 20% gate. The Mac was not measured. Numbers are in docs/develop/capture-performance.md.

## Dependencies

- **Blocks:** [bob-cli-1au.1.2](bob-cli-1au.1.2.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1au.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1au.1.1/README.md) | [bob-cli-1au.1.1](bob-cli-1au.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`13d76bf`](https://github.com/bobs-org/bob-cli/commit/13d76bf76085fec8cefc450ec59fac566774d66a) | feat(capture): copy a saved task into the draft being typed | [bob-cli-1au.1.1](bob-cli-1au.1.1.md) | 2026-12-30 17:25:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1au.1.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1au.1.1/README.md

<!-- sase:referenced-by:end -->
