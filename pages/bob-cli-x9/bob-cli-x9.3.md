# Bead: bob-cli-x9.3 — Period briefs read only the Rotten Log, newest entry first

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.3` · **Size:** small
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 12:01:49 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

rotten-log-bounds: bound the two Rotten Log readers in `bob periods brief` and report the newest reason (bob-cli-rx).

## Notes

[2026-12-12T17:01:25Z · bob-cli-x9.3] PROPOSED FOLLOW-UP: bob periods brief panics on a Work Log row with a multi-byte character early in italic text — dated_entry_text (src/native/periods/brief.rs) slices stamp[..4] by byte, so a row such as "- *the—italic lead* then prose" under a WORK LOG header panics with "end byte index 4 is not a char boundary" and the whole brief fails. Reproduced on the pre-fix base c137627b in a one-note vault. Reached through work_log_entries/stamped_entry, not the Rotten Log reader, which now checks the stamp with parse_task_log_stamp first. Likely fix: parse the stamp with parse_task_log_stamp there too.

[2026-12-12T17:01:31Z · bob-cli-x9.3] PROPOSED FOLLOW-UP: closed-period briefs count Rotten Log step, stay, and drop rows as keeps — docs/periods.md says ended periods count every dated Rotten Log entry, so "🍂 Next → Ready · after 2 keeps" adds one to "kept N×" (bob.md ^intention-rollovers shows 5 for 2026-W49 with 4 counted keeps). This is documented behavior and was left unchanged here; decide whether the count should use only "kept N×" rows.

[2026-12-12T17:01:49Z · bob-cli-x9.3] Verified: the new CLI regression test failed on base c137627b and passes now; 6 unit tests in src/native/periods/rotten_log.rs pass; just check exits 0 (9559 lib + 4914 cli tests). Old and new binaries compared on the real vault for 7 periods: only still_open.kept changed, apart from one live-vault Created count. ^intention-rollovers and ^ref-plugin-sync-unblocking match their logs by hand for W49. Freshness and decay code untouched. bob-cli-rx closed.

## Dependencies

- **Depends on:** [bob-cli-x9.2](bob-cli-x9.2.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [bob-cli-x9.4](bob-cli-x9.4.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.3/README.md) | [bob-cli-x9.3](bob-cli-x9.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9a68035`](https://github.com/bobs-org/bob-cli/commit/9a68035d77861c19a384e2d39f55e204a61598a8) | fix(periods): read only the Rotten Log for kept tasks in briefs | [bob-cli-x9.3](bob-cli-x9.3.md) | 2026-12-12 12:02:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.3/README.md

<!-- sase:referenced-by:end -->
