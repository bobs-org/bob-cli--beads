# Bead: bob-cli-18w.1 — Name any row under a task, and keep that name when it becomes a task and back

[Bead Pages](../README.md) / [bob-cli-18w](README.md) / bob-cli-18w.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.land`
**Created:** 2026-12-27 13:49:15 EST · **Closed:** 2026-12-28 00:46:12 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/nested_block_ids.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md

<!-- sase:links:end -->

## Description

A requirement or nested note can carry an ordinary ^id that capture, promote, demote, recurrence, and moves all keep intact, so a link such as [[db#^empty-input]] keeps opening the same work while it changes from requirement to task and back.

## Notes

[2026-12-28T02:17:36Z · sase-25r.1.land] DISCOVERED ISSUE: bob-cli CI is red on every commit since 97863cafc (bob-cli-18w.1.6). The package job fails with: test-only file included; exclude it in Cargo.toml: src/native/task_demote/round_trip.rs. Still red on f46f69ceb. Fix: add that file to the exclude list in Cargo.toml, then run just package-check. Found by the sase-25r.1 land agent.

[2026-12-28T05:46:12Z · bob-cli-18w.1.land] Landed. I read the plan, all 12 phases and their notes, the demote and recurrence code, and the commits. There are no NO COMMIT notes and no epic symbols. The decisions were followed: dropped fields are removed and reported, a Pomodoro link on any day refuses, and only the authorized memory notes changed.

"Done when", run with the bob built from this tree on scratch vaults:
1. Promote then demote gives the same bytes in every note, and reconcile changes nothing.
2. Demoting into a note that already uses both names leaves each link on one row.
3. Capture refuses a clash in any case, and a repeated ID refuses the split.
4. LF and CRLF recurrence keeps its line breaks (fixed further below).
5. A Pomodoro link today, or a struck one on an old day, refuses and writes nothing.
6. Real Obsidian: relied on the report of phase 12 and did not rerun it.

Fixed while landing:
- CI's package job, red since 97863cafc: Cargo.toml now leaves out task_demote/round_trip.rs (note 1). just package-check passes.
- Closing a recurring task in a note with no final newline glued the closed task onto the row above, or failed when the task stood alone on the last line. The plugin was already right; Rust now matches it, with three shared vectors.

Checks: sase tool run check 8470090126c9fcb06881baa96f41b63f passed. bob-plugins unit suite: 15,400 of 15,410 passed. Of the three misses, two are known (bob-cli-18x, and the template watch test on bob-cli-18s.1) and one was an old bob in my setup, which passes with the current one. I did not run the plugin performance suite, because only two fixture files changed there.

Integration: the other commits since the epic began (templates, chips, text keys, agent notes, Keep, refs) need no change.

Follow-ups filed: bob-cli-198 (reopen a recurring task), 199 (links in another case), 19a (capture in a fence), 19b (fields in inline code), 19c (summary_digest), 19d (agent-mark timing).
Added to existing beads: bob-cli-18x, 14o, ge, np, w5, vi, 141, ga; notes on ta and 10u, which this epic seems to have fixed; two flaky template tests on bob-cli-18s.1. macOS CI stays red from bob-cli-14e, which is older.
Declined: split gluing the next heading (1.1 note 1) no longer happens in nine layouts; the .build scratch copies (1.11 note 1) are one agent's leftovers and no script makes them; promoting a deeper note and requirements in the (( picker, because nobody has asked for them.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.land/README.md) | [bob-cli-18w.1](bob-cli-18w.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8b028c5`](https://github.com/bobs-org/bob-cli/commit/8b028c5616de42b734ee9ea098e71fe1cc706306) | fix(tasks): keep rows apart when a recurring task closes at the end of a note | [bob-cli-18w.1](bob-cli-18w.1.md) | 2026-12-28 00:49:09 EST |
| bob-plugins | [`bob-plugins@cd4eb98`](https://github.com/bobs-org/bob-plugins/commit/cd4eb98ff1c8a4f71935067bb14af6e96325ecf0) | test(ledger-tools): copy the recurrence vectors for notes with no final newline | [bob-cli-18w.1](bob-cli-18w.1.md) | 2026-12-28 00:49:53 EST |
| bob-cli--plans | [`bob-cli--plans@cea868b`](https://github.com/bobs-org/bob-cli--plans/commit/cea868b42e9f351a16d3f62b1b409baa1296cac0) | docs(plans): mark the nested block ID plan done | [bob-cli-18w.1](bob-cli-18w.1.md) | 2026-12-28 00:50:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.10][1] | See epic phases, order and notes | 1 |
| read-by | [agent:bob-cli-18w.1.3][2] | Epic notes | 1 |
| read-by | [agent:bob-cli-196][3] | Confirm the package-check blocker is tracked and owned | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-196/README.md

<!-- sase:referenced-by:end -->
