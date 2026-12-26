# Bead: bob-cli-16k.1.9 — Turn the sections on, check the live vault, and record the decisions

[Bead Pages](../README.md) / [bob-cli-16k.1](bob-cli-16k.1.md) / bob-cli-16k.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.9` · **Size:** medium
**Created:** 2026-12-25 08:28:32 EST · **Closed:** 2026-12-26 15:47:55 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

## Description

rollout: confirm every machine can read the new sections, turn them on in chezmoi, check walk and lane counts against the live vault read-only, and make the accepted memory edits.

## Notes

[2026-12-25T22:10:16Z · bob-cli-16k.1.9] ROLLOUT STATE, 2026-12-25 17:20 EST: the switch is OFF and waiting on writers. Step 1 (bob-host-currency --commit 263377a62, markers reviewLanePlacement, OPEN_LINE_LANE_TITLES, in_review): athena bob is ba39a3ba3 (behind), and its Ledger Tools 1.213.0 and task-status-cycler 1.72.1 lack the new grouping; apollo bob is ba39a3ba3 (behind), and its three bundles are byte-identical to bob-plugins 298b48a2; the Mac is offline, so nothing there is verified. athena and apollo set neither agents.folder nor split_lane_sections. Nobody else's machine was updated. The Mac cannot get 263377a62 yet: Mac build run 51843166215 was cancelled after 15 minutes without a runner. The next push to master starts a new build.

[2026-12-25T22:10:24Z · bob-cli-16k.1.9] PREVIEW (step 2) PASSED on a scratch copy of the vault notes, never the live vault. bob a4f45e78c (pre-change) against 263377a62, same snapshot and date. At 2026-12-26 08:00: the same 49 rows, walk 49 and decide values; PENDING 14 = REVIEW 8 + PENDING 6; every other group equal. At the real time (today's review was done): 4 rows, identical. bob walks s, w and b, and bob plan output, are identical; max_review is 13. reconcile --dry-run: keep proposes 0 grouping changes; split regroups 116 sections and moves 33 tasks (19 next, 8 review, 6 in progress); only grouped_task_sections differs; 0 warnings and no title collisions. Real reconcile on the copy: 116 notes changed, all 1149 task blocks in them and every authored line unchanged; a second split pass and a keep pass change nothing; joining back restores every line, with task order changed in 4 notes. Repeat steps 1 and 2 after the wait before enabling.

[2026-12-25T22:10:32Z · bob-cli-16k.1.9] PROPOSED FOLLOW-UP: the Mac build workflow does not retry when GitHub gives it no runner — run 51843166215 (263377a62): build was cancelled after 15 minutes in the queue, and the retry job, which exists for this case, was skipped. Its condition starts with !cancelled(), which is a likely cause but was not tested. Until another push, the Mac cannot install that commit.

[2026-12-26T11:30:36Z · bob-cli-16k.1.9--1] REPEAT OF STEPS 1 AND 2 PASSED, 2026-12-26 06:30 EST, so the switch was declared for commit in chezmoi (plan.split_lane_sections: true). STEP 1: athena bob 2224ef819, apollo and Mac bob 25c268ba1, all containing 263377a62; one bob per host. Deployed main.js files are byte-identical to landed bob-plugins builds that contain 298b48a2: Ledger Tools fb6fde07 on athena and the Mac, a84da0da on apollo; Navigation a84da0da and status cycler 298b48a2 everywhere. Obsidian on the Mac started 2026-12-25 19:36, after its 19:30 deploy. No host sets agents.folder or split_lane_sections. STEP 2, on a scratch snapshot, a4f45e78c against 25c268ba1: 2026-12-26 08:00 gives the same 25 rows (PENDING already empty today); 2026-12-27 08:00 gives the same 59 rows, walk and decide, PENDING 11 = REVIEW 4 + PENDING 7; bob walks and bob plan equal, max_review 13. Dry run: keep proposes 0 groupings, split regroups 116 sections and moves 31 tasks (20 next, 7 in progress, 4 review), nothing else differs, 0 warnings, no title collisions. Real round trip on the copy: 116 notes changed, all 1080 task blocks in them and every authored line unchanged; second split and keep passes change nothing; joining back restores every line, with order changed in 3 notes. STILL TO DO: apply on apollo, wait for the Mac to pull chezmoi and finish a tasks pass, then verify a converted note.

[2026-12-26T20:47:43Z · bob-cli-16k.1.9--2] PROPOSED FOLLOW-UP: `bob tick` says "no changes" for a tasks pass that only regroups notes. Seen on the Mac on 2026-12-26 at 15:40 EST: the pass rewrote 118 notes (vault commit 73cc39e1a) and its summary was "no changes". Cause: `tasks()` in src/native/tick/adapters.rs adds up 21 result lists and leaves out `grouped_task_sections`. Fix: count that list and add a test next to `tasks_summary_counts_gap_note_moves`. Only the summary is wrong; the pass itself did its work.

[2026-12-26T20:47:55Z · bob-cli-16k.1.9--2] SWITCH IS ON, verified on the live vault read-only, 2026-12-26 15:47 EST. plan.split_lane_sections: true is chezmoi 83c0d53d, on origin/master; apollo, athena and the Mac all have it (each at b0bb3544).
CONVERSION: the Mac's config changed at 15:37:14 EST and its next scheduled tasks pass ran 15:40:08-15:40:55, ok. The vault commit is 73cc39e1a: 118 notes, one badge line changed in each, 12 new lane headings (8 Next, 4 In Progress). All 1113 task blocks are unchanged, with their children; task order changed in 2 notes; no nested or repeated lane headings.
NOTES NOW (vault 54304c80a): in all 118 notes the badge counts match the sections, and every task sits under the heading for its mark. sase_bob.md has Review, In Progress and Next. sase.md has In Progress and Next, and its badge says 0 review.
NO REPEAT: `bob task reconcile --dry-run -f json` on the Mac proposes 0 grouped_task_sections, 0 grouping_warnings, 0 marker changes. The next tasks pass (15:46) was ok.
HEALTH: vault sync on all three hosts has 0 open conflicts, 0 pending task losses and no error; no task loss is dated after the conversion. `bob plan` on the Mac: review 2/13, pending 10/13, next 20/21.
MEMORY: 9eb5d15f2 (decision records, glossary) is on master.

## Dependencies

- **Depends on:** [bob-cli-16k.1.1](bob-cli-16k.1.1.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16k.1.4](bob-cli-16k.1.4.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16k.1.5](bob-cli-16k.1.5.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16k.1.7](bob-cli-16k.1.7.md) ✓ · ⧖ 2026-12-25
- **Depends on:** [bob-cli-16k.1.8](bob-cli-16k.1.8.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.1.9.md) | [bob-cli-16k.1.9](bob-cli-16k.1.9.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9eb5d15`](https://github.com/bobs-org/bob-cli/commit/9eb5d15f2206e40c80217ea9125b79fd5178e934) | docs(memory): record the REVIEW walk group and the split lane sections | [bob-cli-16k.1.9](bob-cli-16k.1.9.md) | 2026-12-25 17:12:20 EST |
| chezmoi | [`chezmoi@83c0d53`](https://github.com/bbugyi200/dotfiles/commit/83c0d53dc740cacb8a7be67946a37f647f04ad24) | feat(bob): split the lane sections in area and project notes | [bob-cli-16k.1.9](bob-cli-16k.1.9.md) | 2026-12-26 06:31:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.8][1] | Check what neighbouring phases landed for the plugin phase | 1 |
| read-by | [agent:bob-cli-16k.1.9--1][2] | Resume rollout after the wait: need notes and scope | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.1.9.md

<!-- sase:referenced-by:end -->
