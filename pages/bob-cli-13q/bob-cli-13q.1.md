# Bead: bob-cli-13q.1 — Make sync conflicts rare, impossible to miss, and one key to fix from the card

[Bead Pages](../README.md) / [bob-cli-13q](README.md) / bob-cli-13q.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.land`
**Created:** 2026-12-22 18:33:39 EST · **Closed:** 2026-12-23 16:03:04 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/conflict_recovery.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md

<!-- sase:links:end -->

## Description

Sync keeps Bryan's tasks and edits through harmless overlaps. Servers queue dispatch and reading-task changes for the Mac. Anything sync still sets aside stays red in Obsidian and Mac Capture, with ]c and one key to restore a missing task.

## Notes

[2026-12-23T09:20:21Z · bob-cli-13p.land] DISCOVERED ISSUE: master does not pass just lint since d9e410f80 (bob-cli-13q.1.5). src/native/vault_block_merge/mod.rs:56 re-exports Neighbors, which only find.rs uses, so -D unused-imports stops the build. CI lint failed on d9e410f80 (run 51290234951) and b3e11428b (run 51293811021), and it reproduces locally on b3e11428b. Fix: drop Neighbors from that use list. The bob-cli-13p closeout will make the fix if it is still there.

[2026-12-23T12:40:26Z · bob-cli-13b.land] DISCOVERED ISSUE, repaired in the bob-cli-13b landing edits. The joint result of 20db131b and 8e0b92f7 exceeded the Mac docs/keyboard.md and docs/protocol.md caps by one and two words. I kept both sets of additions, trimmed earlier prose and verified the combined docs-check passes. No separate fix requested.

[2026-12-23T18:53:51Z · bob-cli-13q.1.land] LANDING REVIEW (bob-cli-13q.1.land). All 12 phases are closed and their code does what the notes say, except for the gap below. There are no NO COMMIT notes and no epic symbols. The four accepted memory decisions are applied and nothing else under sase/memory was edited for this epic.

Checked on 0ad02d157: cargo fmt, clippy with the lint gate, every workspace test and just docs-check pass, and Linux CI is green. bob-plugins at 13428ea7: validate passes and 14,195 of 14,203 unit tests pass. The 6 failures read the live config, are owned by bob-cli-13r.1, and pass with a clean XDG_CONFIG_HOME. bob-mac-capture master CI is green on 7f81b07d. The shared conflict fixtures are identical in all three repositories. macOS CI for bob-cli is red for two reasons that are tracked elsewhere: jobs without a runner (bob-cli-13f) and a questions test (note 3 on bob-cli-13r.1).

Drift since the epic started: the merge planner already knows the answer row that landed beside it, conflict warnings count TODOs (bob-cli-13p), and the Mac key for conflicts is still free of the new Go To keys. bob questions cannot find a task whose ID is still queued; the landing tale of bob-cli-13r.1 fixes that.

STILL EPIC WORK, going into the closing tale: text rescued from an unfinished merge is copied and announced once but never listed (bob-cli-13q.1.3 note 3), and the Mac is not enrolled yet.

FILED: bob-cli-154 rename crash (1.4 note 1), 155 Property Card in a table cell (1.7 note 2), 156 Vim cursor offset (1.7 note 3), 157 clip lock flake (1.10 note 3), 15a name the servers and verify the first queued change (1.12 note 6, which replaces note 3; waits for bob-cli-13r.1). NOTED on bob-cli-9x: stale delivery is only visible in vault-sync status (1.9 note 3).
DECLINED, already resolved: conflicts could not be dismissed (1.3 note 2, fixed by d9e410f80); docs word caps (1.3 note 4 and 1.10 note 4, docs-check passes; headroom is bob-cli-14s); the Neighbors lint (epic note 1 and 1.9 note 4, fixed by c96707448).

bob-cli-130 is closed with the fixture evidence. The two historical candidates were rechecked read-only: neither task is lost, so nothing is left to restore.

[2026-12-23T21:03:04Z · bob-cli-13q.1.land--code] Landed the closing tale plan:202612/conflict_recovery_landing.md. The landing review is note 3 on this bead.

PART 1, rescued text is a conflict. Text typed into an unfinished merge, rebase, or cherry-pick used to be copied and announced once. It is now an ordinary `opened` journal event with cause `interrupted`, a complete copy, and a committed journal, so it stays listed until answered. It offers only `keep`, and closes by itself when the note already says everything the text does. Text Git itself can have written is no longer copied. New journal lines survive the abort, also when sync is killed on the way. The one-time "Sync replaced" notice is gone. Docs: conflicts.md and vault-git-sync.md.

PART 2, the Mac is enrolled as kellys-macbook-pro-local and pushed. `bob vault-sync status` says active on the Mac, athena, and apollo, with 0 pending and no warnings. `notes.servers` was not touched, so queueing stays off until bob-cli-15a.

CHECKED on f4227af1c plus this change: cargo fmt, clippy with the lint gate, 5,736 CLI tests, 11,095 unit tests, 45 more integration binaries (989 tests), doctests, and just docs-check. Turning off each of six safety steps in a scratch copy made exactly the matching new test fail. No epic symbols, and no symvision recipe.

ALSO: docs/reference/glossary.md is regenerated, because bb5590566 changed a glossary note without it and docs-check failed on master.

FILED: bob-cli-15c. A merge fix that was staged with `git add` but not committed is still dropped. It predates this epic and the docs name it.

## Dependencies

- **Blocks:** [bob-cli-15a](../bob-cli-15a/README.md) ◇ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.land.md) | [bob-cli-13q.1](bob-cli-13q.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`13b4cd9`](https://github.com/bobs-org/bob-cli/commit/13b4cd9f40c55849d66fd4d20080394ee9164d35) | fix(vault-sync): keep text typed into an unfinished merge listed as a conflict | [bob-cli-13q.1](bob-cli-13q.1.md) | 2026-12-23 16:04:46 EST |
| bob-cli--plans | [`bob-cli--plans@0a9734b`](https://github.com/bobs-org/bob-cli--plans/commit/0a9734b003518a30b6eb16daebc1307ed1842588) | docs(plans): mark the conflict recovery epic done | [bob-cli-13q.1](bob-cli-13q.1.md) | 2026-12-23 16:05:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Verify overlapping 20db131b docs changes for landing integration | 1 |
| read-by | [agent:bob-cli-13q.1.2][2] | Need epic notes and decisions | 1 |
| read-by | [agent:bob-cli-13q.1.3][3] | Need epic notes | 1 |
| read-by | [agent:bob-cli-13q.1.9][4] | Sibling phase status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.9/README.md

<!-- sase:referenced-by:end -->
