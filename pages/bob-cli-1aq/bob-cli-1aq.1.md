# Bead: bob-cli-1aq.1 — Find a task by its bead, everywhere

[Bead Pages](../README.md) / [bob-cli-1aq](README.md) / bob-cli-1aq.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.md) · **Assignee:** `bob-cli-1aq.1.land`
**Created:** 2026-12-30 01:12:40 EST · **Closed:** 2026-12-30 17:16:13 EST
**Plan:** [202612/bead\_task\_search.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bead_task_search.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bead_task_search.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bead_task_search.md

<!-- sase:links:end -->

## Description

Typing a bead ID such as sase-281 in any task search, in Obsidian or the capture panel, puts that bead's Bob task first and shows the ID on the row.

## Notes

[2026-12-30T22:16:13Z · bob-cli-1aq.1.land] Landed. All four phases are closed and every child note was reviewed. No phase filed a NO COMMIT note.

VERIFIED
- Code: read bob-cli 3e40f4ec4 and e3eda07ca, bob-plugins 441694a1, bob-mac-capture 2a588094 and 84acdfee. The three copies of the vectors are identical, and the two plugin twins are byte-identical.
- Real vault, read-only, bob built from 525aa8ab5: the three tasks from the plan (sase-281, bob-cli-1ai, fleet-4v) have closed since then, and the Closed search lists each one first. Open tasks, child beads, --review names, a pasted robot, a dropped run (sase-29h), for_bead IDs (dev-4i, sase-279, bob-cli-17a, fleet-4f) and an archived task (bob-cli-12a) all come first in ((. :, +, ^, !, &, ~, ~~, *, @note+, @note:, Go To Tasks and prose (( all find an open bead's task.
- Parity: for 4,440 real tasks (298 with IDs) both deployed plugins compute exactly bob's agent_ids. The deployed bundles match master.
- bob-plugins: 15,753 unit tests pass and only bob-cli-18x fails; 74 of 75 perf tests pass and only bob-cli-w5 fails; docs check passes.
- CI: bob-cli CI passed on 525aa8ab5. Its macOS run fails only on bob-cli-14e. Mac Capture CI passed on 2a588094 and 84acdfee.
- Decision: decisions:task-search-finds-agent-ids is the only memory note written, as approved.

INTEGRATION
Nothing needed changing. bob-cli 7e1173acd extended the same agent note cache and kept agent_ids. da0cc5ce4, 18778a709, 00fa9166f and 525aa8ab5 add no task search. bob-plugins 4386d105 is a test. Mac a219a1d1 follows this epic's rule: a matched ID replaces @machine, with one robot, and the label is searched only without agent_ids. Its CI is still running and bob-cli-1ax.1.7 owns it.

FOLLOW-UPS
- Filed: bob-cli-1b1 (slow Move card preview), bob-cli-1b2 (^ with a dotted bead; the Mac picker is not affected), bob-cli-1b3 (slow Closed filtering on the Mac), bob-cli-1b4 (two tasks joined to a note bullet in sase.md, found here, so sase-27o finds no task).
- Corroborated: bob-cli-12i (300 KB payload), bob-cli-16x (clipboard test), bob-cli-18x, bob-cli-14e, bob-cli-w5, bob-cli-tq (first paint and settled preview on the installed app).
- Declined: finding merge offers by agent ID in the successor picker. Every offer there is the same merge target, so an ID could not tell them apart.

NOT VERIFIED
The Mac was offline, so nobody tried the search in the installed app. It was not typed in a live Obsidian window either; the deployed plugin code ran against the real vault's files instead. First paint and settled preview on the Mac are not measured.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1aq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md) | [bob-cli-1aq.1](bob-cli-1aq.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@bca0920`](https://github.com/bobs-org/bob-cli--plans/commit/bca09203f625b78a964be20f7b730e99c682463e) | docs(plans): mark the bead task search plan done | [bob-cli-1aq.1](bob-cli-1aq.1.md) | 2026-12-30 17:17:50 EST |
