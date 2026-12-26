# Bead: bob-cli-16l.1 — File a task as a note with Ctrl+Shift+M

[Bead Pages](../README.md) / [bob-cli-16l](README.md) / bob-cli-16l.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.land`
**Created:** 2026-12-25 09:40:11 EST · **Closed:** 2026-12-25 20:51:22 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/send_task_from_obsidian_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md

<!-- sase:links:end -->

## Description

Ctrl+Shift+M in Obsidian still moves a task instantly, and can now also file it as a note bullet under any H2 in this note or another one, creating the heading when it is missing. The original is cancelled with a link to its new home, the cursor lands on the new bullet, and Undo restores every file that changed.

## Notes

[2026-12-26T00:29:47Z · bob-cli-16l.1.land] LANDING (bob-cli-16l.1.land). Checked with a bob built from bob-cli 96d30e761 and bob-plugins a84da0da, in scratch vaults only.
(1) Real Obsidian on athena: npm run test:e2e:send-task passes all 10 scenarios and reports no renderer exceptions. It covers a new heading with #, Undo of every note with Today included, a task with no ID, a refusal, tasks, drawers, a move without bob, and a ^prj task.
(2) CLI: 18 cases, each with split_lane_sections on, off, and unset, 54 runs, 0 failed. planned_paths and write_images match the files that changed and their hashes; landing, retired, and target.line are right; the task leaves Today; bob task reconcile then changes nothing; a second run is unchanged; no temporary ID leaks; refusals write nothing.
(3) 124 send-task and task-merge unit tests pass. They cover the unchanged top row for every prefix, a second Enter during Filing, an older bob, mobile, and an Undo that names a changed file. Build check, inventory, and validate pass.
(4) bob's replies re-recorded with the new build match the committed fixtures, so the commits that landed meanwhile (REVIEW walk group, split lane sections, agent signals) broke nothing. The task_settle fixture test is green again since 298b48a2. The deployed plugin files match the repo.
(5) No epic symbols, and no NO COMMIT notes. bob-cli-161 is closed, citing 2b756907c.
REMAINING, caused by phase repair and now in a proposed tale: a bullet filed right above or after tight text runs into it, and bob task restore reopens a task merged under a custom merge label.

[2026-12-26T00:29:54Z · bob-cli-16l.1.land] FOLLOW-UPS (bob-cli-16l.1.land). Every PROPOSED FOLLOW-UP of the phases:
.1 #1 custom merge labels, and .1 #2 bullet above prose: epic work, in the proposed tale.
.2 #2 quoted section with a plus: bob-cli-173. .2 #3 notebook create row: bob-cli-174.
.3 #1 capture target.line: bob-cli-175.
.4 #2 task_settle README copy: declined, fixed by 298b48a2 (bob-cli-16k.1.8), and the test passes. .4 #3 TODO marks timing: bob-cli-176.
.5 #2 capture advice in a merge warning: bob-cli-177. .5 #3 cold cargo run: +1 on bob-cli-10f. .5 #4 gap in matched text: bob-cli-178.
.6 #2 focus ring and tooltip: bob-cli-179. .6 #3 slow build check: bob-cli-17a. .6 #4 docs:check compile wait: +1 on bob-cli-141.
.7 #2 quoted drawer name: bob-cli-17b. .7 #3 #prj on a requirement: bob-cli-17c.
.8 #1 sase_beads.md lags the template: declined. SASE writes that file itself, and the next sase memory init refreshes it.
Found while landing: task capture into ## Tasks swallows tight text, older than this epic: bob-cli-17d.

[2026-12-26T01:51:22Z · bob-cli-16l.1.land--code] Verified by the land agent (note #1, bob-cli 96d30e761 and bob-plugins a84da0da, scratch vaults): the real-Obsidian e2e passes all 10 send-task scenarios, 54 CLI runs over 18 cases had 0 failures, 124 send-task and task-merge unit tests pass, and re-recorded bob replies match the fixtures. The two remaining problems are now fixed in bob-cli by plan:202612/finish_send_task_landing.md. (1) A filed or captured bullet no longer runs into text on the next line, in areas, projects, and prose notes. A CommonMark parser compared 500 random sections before and after a capture: 174 swallowed text with the old bob, 10 with the new one, and in all 10 the first line below the heading is indented, which a blank line cannot fix. Tests: a_filed_bullet_stays_apart_from_the_text_beside_it, a_bullet_stays_apart_from_the_text_beside_it, a_bullet_above_a_block_of_its_own_adds_nothing. (2) bob task restore refuses a task merged under any relations.merge_labels entry, and capture asks no email question about it. Tests: a_task_merged_under_a_configured_label_is_never_restored, restore_refuses_every_configured_merge_label, a_merge_under_a_configured_label_is_exempt. The three CLI tests fail on the old bob. sase tool run check (run ffde0ea1789aca8a4331f7d52ec25073) and just docs-check pass. No epic symbols. bob-cli has no just symvision recipe, so that step was skipped. This work's own commit, push, and CI come after this close. Follow-ups are in note #2; bob-cli-146 and bob-cli-17d have new notes.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16l.1.land.md) | [bob-cli-16l.1](bob-cli-16l.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`25c268b`](https://github.com/bobs-org/bob-cli/commit/25c268ba109efc9ad276a78a226e8e40e9335e0f) | fix(capture): keep a filed bullet apart from the text beside it | [bob-cli-16l.1](bob-cli-16l.1.md) | 2026-12-25 20:52:57 EST |
| bob-cli--plans | [`bob-cli--plans@ddf95f7`](https://github.com/bobs-org/bob-cli--plans/commit/ddf95f7da2c0b58570d9cbdba747fc889f1ed520) | chore(plans): mark the send-task epic plan done | [bob-cli-16l.1](bob-cli-16l.1.md) | 2026-12-25 20:53:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.2][1] | Need epic context and sibling phases | 1 |
| read-by | [agent:bob-cli-16l.1.3][2] | Confirm the parent epic stayed open | 1 |
| read-by | [agent:bob-cli-16l.1.4][3] | Parent epic notes | 1 |
| read-by | [agent:bob-cli-16l.1.5][4] | Need prior phase results and notes for the picker phase | 1 |
| read-by | [agent:bob-cli-16l.1.7][5] | Need epic notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md

<!-- sase:referenced-by:end -->
