# Bead: bob-cli-we.3 — Scoped route candidates in capture-complete

[Bead Pages](../README.md) / [bob-cli-we](README.md) / bob-cli-we.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8u.plan` · **Assignee:** `bob-cli-we.3` · **Size:** medium
**Created:** 2026-12-09 15:39:00 EST · **Closed:** 2026-12-10 07:59:30 EST
**Plan:** [202612/capture\_digit\_route\_scopes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_digit_route_scopes.md)

## Description

scope-menus: bob-cli album, notebook, and prose scoped domains from the warm route scan, rule-B ranking tiers, album dir/ and prose stem# replacements with continuations, route_scope response object.

## Notes

[2026-12-10T02:51:34Z · bob-cli-we.3] PROPOSED FOLLOW-UP: Mac capture-complete p95 floors (≤50 ms keystroke / ≤100 ms picker) for @ @1 @1z @2py @3s — apollo process-spawn p95 is ~650 ms unscoped / ~617-660 ms scoped; Mac CI is the named gate.

[2026-12-10T02:52:14Z · bob-cli-we.3] Verified scoped menus: album/notebook/prose domains from the warm inventory; Rule-B ranking; album dir/ and prose stem# continuations; additive route_scope; 18 lib tests; docs-check; apollo complete-at p95 634.9ms; epic-symbols empty.

[2026-12-10T12:57:29Z · bob-cli-we.3] PROPOSED FOLLOW-UP: CLI test ref_library::rename::book_rename_moves_the_project_pair_and_rewrites_chapter_ids fails on clean master 7f47361e — `bob ref rename` refuses with not_in_sync ("reference note and PDF are not in sync: ref/books/ideas.md"); reproduced identically in a clean worktree of HEAD, unrelated to capture; no existing bead tracks it.

[2026-12-10T12:58:04Z · bob-cli-we.3] Verified (recovery run): restored the prior run's dropped "we.3 scoped menus" stash onto master 7f47361e; prose pass now runs only for prose scopes. 35 route_scope/capture_targets lib tests pass; just check green except the pre-existing ref_library rename CLI test (reproduced on clean HEAD); docs-check green; live-vault worked examples (@1 8 albums, @1s, @1sa, @2py, @2vim, @3s, @10) match the plan; release A/B complete-at p50 539 vs 531 ms base (noise); scoped @1/@1z/@2py/@3s p50 525-549 ms vs unscoped @ 522-543 ms; epic-symbols empty.

[2026-12-10T12:59:30Z · bob-cli-we.3] Closed by explicit `sase stitch create -B close` after create_commit landed 983b5134 ("feat(capture): offer scoped album, notebook, and prose route menus"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-we.3` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-we.2](bob-cli-we.2.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-we.4](bob-cli-we.4.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-we.5](bob-cli-we.5.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-we.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.3/README.md) | [bob-cli-we.3](bob-cli-we.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`983b513`](https://github.com/bobs-org/bob-cli/commit/983b51340c0c3fb1dacaf095f7d7e2dc84780661) | feat(capture): offer scoped album, notebook, and prose route menus | [bob-cli-we.3](bob-cli-we.3.md) | 2026-12-10 07:58:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-we.4][2] | see what scope-menus delivered | 1 |
| read-by | [agent:bob-cli-we.5][3] | Check sibling/dependency status and notes (grammar revision, wire contract) | 1 |
| read-by | [agent:bob-cli-we.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:research.8w.grk][5] | Need landed scoped-candidate contract before extending kinds | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.grk/README.md

<!-- sase:referenced-by:end -->
