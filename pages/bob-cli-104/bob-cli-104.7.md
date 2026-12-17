# Bead: bob-cli-104.7 — Stop close writers from losing fields on unclosed or stale close fields

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.7` · **Size:** medium
**Created:** 2026-12-16 09:14:42 EST · **Closed:** 2026-12-16 16:08:57 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

close-field-twins: fix the unclosed [cancelled:: scan (bob-cli-yk) and, per cancel_clears_completion, clear the stale opposite close field (bob-cli-yl) in Rust task_close_fields and both JS twins with shared vectors.

## Notes

[2026-12-16T20:16:53Z · bob-cli-104.7] Verified close-field-twins (cancel_clears_completion=yes). Fail-before: unclosed [cancelled:: oops scanned through the next ] (bob-cli-yk) and Cancelled kept a stale [completion::] (bob-cli-yl). Pass-after: cycler twin harness 8/8; instant-writer tests 14/14; rust native::task_close_fields 16/16 including rust_families_match_shared_vectors; native::task_complete 266 passed; native::task_cancel 23 passed; bob-plugins npm run build:check, npm test, npm run docs:check passed; vault task-status-cycler and bob-navigation-hotkeys main.js match the rebuilt bundles (sync after ff-only to e98c393). bob-cli HEAD fe9641253 dirty; bob-plugins HEAD e98c393 dirty. JS twins byte-identical. No --epic-symbol leftovers. Did not close bob-cli-yk/yl (land agent).
PROPOSED FOLLOW-UP: just docs-check fails on clean HEAD fe9641253 with generated drift docs/develop/decisions.md (run just docs-gen); this tree did not touch sase/memory/decisions or that page.

[2026-12-16T20:41:30Z · bob-cli-104.7--1] Recovery: just check failed on HEAD fe9641253 with clippy::needless_borrow in src/native/task_recur/spawn.rs (4 errors). That file is outside this phase; origin 26d8d2dbe already fixed it. Fast-forwarded this workspace fe9641253 -> 7909f7d25 (auto-merged docs/task-instants.md) and restored close-field-twins. Re-verified native::task_close_fields 16/16, native::task_complete 266 passed, native::task_cancel 23 passed; lib clippy gate clean. No --epic-symbol leftovers.

[2026-12-16T20:58:48Z · bob-cli-106.7] Coordination from bob-cli-106 (no action on this bead's scope): bob-plugins origin/master is now cb4c3d13 (Task Card Tags stage UI), which also rewrites plugins/bob-navigation-hotkeys/main.js, so rebuild that bundle after rebasing rather than hand-merging it (task-status-cycler is untouched). The vault nav-hotkeys deploy of cb4c3d13 is waiting on your WS-12 dirty stamp; after landing, a bob plugins sync from this checkout (HEAD descending from e98c393) clears it with no -F and deploys both changes together.

[2026-12-16T21:08:57Z · bob-cli-104.7--2] Closed by explicit `sase stitch create -B close` after create_commit landed 5fdee300a ("fix(tasks): keep unclosed close fields and strip the opposite date"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-104.7` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-104.6](bob-cli-104.6.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.8](bob-cli-104.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.7.md) | [bob-cli-104.7](bob-cli-104.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5fdee30`](https://github.com/bobs-org/bob-cli/commit/5fdee300a10cf95a18cb4e83f91bf01e45ef80d2) | fix(tasks): keep unclosed close fields and strip the opposite date | [bob-cli-104.7](bob-cli-104.7.md) | 2026-12-16 16:08:19 EST |
| bob-plugins | [`bob-plugins@a46941f`](https://github.com/bobs-org/bob-plugins/commit/a46941fc90c67c437a71bd57e592bf4380cb5235) | fix(tasks): keep unclosed close fields and strip the opposite date | [bob-cli-104.7](bob-cli-104.7.md) | 2026-12-16 16:09:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.7--2][1] | Inspect assigned phase bead scope and descendants before close | 1 |
| read-by | [agent:bob-cli-104.8][2] | Check how the prior phase recorded its work | 2 |
| read-by | [agent:bob-cli-104.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-106.land][4] | Check whether 104.7 landed so the deferred 106.7 vault sync can run | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.7.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
