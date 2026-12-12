# Bead: bob-cli-x9.1 — Turn master CI green again

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.1` · **Size:** small
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 10:48:26 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

master-green: update three book-birth tests to the titled born `^prj` line so CI and the release train pass (bob-cli-x3).

## Notes

[2026-12-12T15:47:56Z · bob-cli-x9.1] PROPOSED FOLLOW-UP: flaky lib test native::dataview::tasks::index::tests::warm_task_facts_rehydrate_clock_and_dependency_state (src/native/dataview/tasks/index.rs ~616, `assertion failed: !second_dependent.is_blocked`) — it failed once in my first `just check` at f28ff13b plus test-only edits, and passed in the second. It is unrelated to this phase, and bead search finds no bead tracking it. Cause: the test rewrites A.md at the same size and restores the old mtime, so only ctime can tell the vault cache the file changed. Kernel ctime here steps in 4 ms ticks, and an in-process warm run finishes inside one tick, so the fingerprint is identical and the stale facts are reused. Repro: `RUST_TEST_THREADS=1 <lib test binary> vault_cache:: tasks::index::` failed 54 of 300 runs; alone it failed 0 of 300. Suggested test-only fix: change the file size, use a different old mtime for the rewrite, or wait until ctime moves.

[2026-12-12T15:48:11Z · bob-cli-x9.1] PROPOSED FOLLOW-UP: bob-cli-x6 looks already fixed — f28ff13b regenerated docs/reference/glossary.md, and `just docs-check` passes on f28ff13b plus this phase (all implemented gates, generated drift included). Left open for its own re-check, per close_stale_beads = no.

[2026-12-12T15:48:26Z · bob-cli-x9.1] Updated the three book-birth tests to the titled born ^prj line and corrected the Reading task row in docs/books.md. All three failed at f28ff13b before the edit and pass after it. `just check` exits 0 (second run; the first hit one unrelated flaky lib test, recorded as a PROPOSED FOLLOW-UP) and `just docs-check` passes. Closed bob-cli-x3 with this evidence. Remote CI has not run on this change yet: it needs the pushed commit.

## Dependencies

- **Blocks:** [bob-cli-x9.2](bob-cli-x9.2.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.1/README.md) | [bob-cli-x9.1](bob-cli-x9.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2e0f8ce`](https://github.com/bobs-org/bob-cli/commit/2e0f8cef3e3d1cb1b4b3f5c9236ca752a13d66f1) | test(books): expect the titled born ^prj line | [bob-cli-x9.1](bob-cli-x9.1.md) | 2026-12-12 10:49:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-x9.2][2] | Predecessor phase result and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.2/README.md

<!-- sase:referenced-by:end -->
