# Bead: bob-cli-13q.1.3 — Record what sync set aside and list it with bob conflicts

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.3` · **Size:** medium
**Created:** 2026-12-22 18:33:39 EST · **Closed:** 2026-12-23 01:23:34 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

record: Fold merge, clobber and loss records into read-only `bob conflicts`, status and repeat notifications, and publish the client contract and fixtures.

## Notes

[2026-12-23T06:22:53Z · bob-cli-13q.1.3] CONTRACT for resolve, card and Mac phases: docs/conflicts.md is the contract and tests/fixtures/conflicts/*.json the shared examples (queue.json and undo.json are hand-written, so correct them when those commands print them). Write answers with conflict_journal::Reply::answered(id, heads, key, host, ts); heads come from conflicts::Change.heads, and "fixed" is reserved for sync. Never append an event whose ID is on record: two different contents under one ID stop the merge. Choice keys are restore, keep, delete, and retry/dismiss for queue holds. Report.undo is {receipt, label, at, ids}. An accepted clobber still needs the scoped commit in docs/vault-git-sync.md or the next cycle quarantines it again.

[2026-12-23T06:23:05Z · bob-cli-13q.1.3] PROPOSED FOLLOW-UP: Conflicts cannot be dismissed until phase resolve lands — sync already reminds every 2 hours while one is open, and a conflict you do not want back (a true clobber, for example) can only be closed by putting the change into the vault. If the release train ships before bob-cli-13q.1.5, either hold this phase back or expect repeating reminders.

[2026-12-23T06:23:12Z · bob-cli-13q.1.3] PROPOSED FOLLOW-UP: Text saved over conflict markers, and text on disk when an interrupted merge is aborted, is copied to _conflicts/ and notified once but never becomes an open conflict — keep_marked_copy and preserve_worktree_before_abort in src/native/vault_sync.rs write no journal event, so bob conflicts does not list it.

[2026-12-23T06:23:20Z · bob-cli-13q.1.3] PROPOSED FOLLOW-UP: just docs-check fails on the clean base tree at b1fe36502 — docs/reference/configuration.md has 6007 words against its cap of 6000. This phase does not touch that file. The strict docs build and the URL check pass when run on their own.

[2026-12-23T06:23:34Z · bob-cli-13q.1.3] Verified on the final tree: all 5,534 CLI tests, 10,961 lib tests and 989 tests in the other 50 binaries pass; cargo fmt, just lint and just package-check pass. just docs-check stops at docs/reference/configuration.md, 7 words over its cap and unchanged from the base; docs build, urls and links pass when run separately. Two-clone tests cover merge, clobber, linked and unlinked losses, manual fixes saved and not relit, an ignore-by-default vault, a second clone, malformed records, crashes before commit, disputed answers, halt at zero and surviving a failed cycle, and 2-hour reminders. Every block-merge fixture opens what it set aside and settles once that version is taken. Real vault, read-only, nothing open: bob conflicts took 8.8 ms median (optimized build). Scratch clone with 1-20 synthetic conflicts open: about 0.2 s. Not verified: macOS, and queue.json/undo.json, which are hand-written until those commands exist.

## Dependencies

- **Depends on:** [bob-cli-13q.1.2](bob-cli-13q.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.5](bob-cli-13q.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.3/README.md) | [bob-cli-13q.1.3](bob-cli-13q.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1870c87`](https://github.com/bobs-org/bob-cli/commit/1870c874791e10c481e158b65fbe8a538b08b4cc) | feat(conflicts): list what sync set aside until the vault has it again | [bob-cli-13q.1.3](bob-cli-13q.1.3.md) | 2026-12-23 02:00:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.12][1] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.3][2] | Confirm the close | 3 |
| read-by | [agent:bob-cli-13q.1.5][3] | Sibling phase notes for the resolve contract | 1 |
| read-by | [agent:bob-cli-13q.1.6][4] | Sibling phase notes for contracts the card draws from | 1 |
| read-by | [agent:bob-cli-13q.1.9][5] | Sibling phase notes for queue phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.9/README.md

<!-- sase:referenced-by:end -->
