# Bead: bob-cli-13q.1.2 — Merge notes by task block instead of dropping one side

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.2` · **Size:** medium
**Created:** 2026-12-22 18:33:39 EST · **Closed:** 2026-12-22 23:12:50 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

merge: Wire the planner into vault-sync, journal what was set aside in the merge commit, audit clean merges too and replay the 15 incidents.

## Notes

[2026-12-23T04:12:22Z · bob-cli-13q.1.2] Replay (read-only, git history of the vault): of 2,642 merges, 46 changed one path on both sides; all 46 merge with the new code, with notes.servers unset and again with it set. All 15 both-modified conflicts in the sync log were matched to a replayed merge by path and time: each merges with nothing set aside, and the 5 task IDs history dropped are kept. Over all 46: 19 conflicted notes merged by block, 0 refused; 5,652 expected task IDs, 0 dropped, 0 doubled; 5 events (3 whole files, 1 file deletion, 1 competing text edit). Every note Git merged cleanly came out as in history, so the audit raised no false alarm. All differences from history are in conflicted notes, where the old policy dropped one side. Two authored lines are in neither the result nor an event's text: one is the retired generated open_task_count property; the other is in a merge with a both-added file, whose set-aside version is saved whole as a copy (inferred from its event; the copy was not opened).

[2026-12-23T04:12:28Z · bob-cli-13q.1.2] For the land agent, evidence for bob-cli-130: fixtures in tests/fixtures/vault_block_merge named counts_only, counts_with_edit, capture_beside_pickup, close_past_pickup, cancel_past_pickup and daily_outline, each run through a real two-clone sync by vault_sync_merges_every_block_merge_fixture (tests/cli/vault_merge.rs). Tasks missing after a whole-note fallback: vault_sync_lists_each_task_a_whole_note_fallback_leaves_out. No double report with the loss guard: vault_sync_does_not_report_a_set_aside_task_as_lost_too.

[2026-12-23T04:12:34Z · bob-cli-13q.1.2] For record and later phases: the event schema is in docs/vault-git-sync.md, Conflict journal. `id` (c-…) is the change and stays the same when a merge is retried; `event` (e-…) is one line; `incident` (m-…) groups one merge; `supersedes` lists unpublished earlier versions that a new event replaces, so treat those as no longer open. merge_event_logs also joins .bob/note-queue/<host>.jsonl and needs an `event` or `id` string on every line. vault_merge_union.rs is gone; a refused note keeps one whole version. The status field auto_merged now means merged by block with nothing set aside.

[2026-12-23T04:12:50Z · bob-cli-13q.1.2] Verified: just lint, cargo fmt --check, the full workspace tests (10,919 lib and 5,497 cli tests plus every other test binary and doctests, 0 failed), just docs-check and just package-check all pass. Read-only replay: 46 of 46 two-sided merges in the vault's history merge, with notes.servers unset and set; the 15 logged conflicts set nothing aside and keep the 5 task IDs history dropped; no task ID dropped or doubled. Conflict policy, Lost content and Conflict journal docs are written. Fixture names for bob-cli-130 are in the notes.

## Dependencies

- **Depends on:** [bob-cli-13q.1.1](bob-cli-13q.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.3](bob-cli-13q.1.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13q.1.4](bob-cli-13q.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.2/README.md) | [bob-cli-13q.1.2](bob-cli-13q.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0fc7109`](https://github.com/bobs-org/bob-cli/commit/0fc71094bb43e8ed00ebaf6855e4d131be3b27dc) | feat(vault): merge conflicted notes by block and journal what is set aside | [bob-cli-13q.1.2](bob-cli-13q.1.2.md) | 2026-12-22 23:13:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.12][1] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.2][2] | Check notes before recording verification | 2 |
| read-by | [agent:bob-cli-13q.1.3][3] | Need prior phase's results and notes | 1 |
| read-by | [agent:bob-cli-13q.1.4][4] | See how the earlier phase closed its bead | 1 |
| read-by | [agent:bob-cli-13q.1.5][5] | Sibling phase notes for the resolve contract | 1 |
| read-by | [agent:bob-cli-13q.1.6][6] | Sibling phase notes for contracts the card draws from | 1 |
| read-by | [agent:bob-cli-13q.1.9][7] | Sibling phase notes for queue phase | 1 |
| read-by | [agent:bob-cli-13r.1.4][8] | Check whether the configuration.md word-budget failure is already tracked | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.6/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.9/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.4/README.md

<!-- sase:referenced-by:end -->
