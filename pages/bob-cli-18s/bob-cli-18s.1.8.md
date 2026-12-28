# Bead: bob-cli-18s.1.8 — Move the gtd\_daily chores

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.8` · **Size:** small
**Created:** 2026-12-27 09:11:44 EST · **Closed:** 2026-12-28 09:49:20 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

## Description

chores: ship Bryan's four templates in chezmoi, bring each computer up to date, and move the seven chores through a gate that shows the exact diff.

## Notes

[2026-12-28T00:31:49Z · bob-cli-18s.1.8] Verified the private gtd trial in phase 1.1 and Bob Chips 0.19.0 in 1.7. Added the four templates to the linked chezmoi config. bob templates check accepted all four. Scratch capture previews passed for Monday, Tuesday and week 53. All six overlapping add orders and repeats produced four unique tasks including the year review and exactly two starts-after links. Prepared and tested seven open prompt replacements, including refusal on missing, changed, duplicate or busy cases and restoration on a forced post-write failure. No live chore edits. The task-templates probe passed on all three machines. The bob-add-chip marker was present on apollo and missing on athena and mac. Next after the config lands are the three-host rollout and verification, gated plugin sync where needed, then the separate exact-diff gate and Bryan’s ⌘↵ check.

[2026-12-28T01:02:45Z · bob-cli-18s.1.8--1] Verified chezmoi 655bec12 landed on origin/master. Monitor z1rd52530t6b applied chezmoi on athena, apollo and mac, exit 0. A fresh bob templates check on each confirmed the four d/w/r/y templates, seven gtd_daily task entries, three starts-after links and no warnings. All three pass the task-templates probe. Apollo and mac now pass the bob-add-chip marker. Only athena still needs Bob Chips (inventory reports 0.16.0). Preparing its gated sync with a preview guard against unrelated removals. No note changes.

[2026-12-28T01:03:01Z · bob-cli-18s.1.8--1] PROPOSED FOLLOW-UP: Check retirement scope for bob plugins sync -p ID — src/native/plugins/sync.rs filters copies by options.only but passes all retired specs to retire_plugins, which can remove unrelated stamped folders and community-plugins.json entries. The phase gate previews first and refuses any such removal.

[2026-12-28T01:20:12Z · bob-cli-18s.1.8--2] Athena’s Bob Chips sync was approved and returned synced (custom-f6ae3f07-48d1-4cc1-b1a3-323b722984d7). Re-ran scripts/dev/bob-host-currency --probe task-templates --plugin bob-chips=bob-add-chip and bob templates check -f json. All three hosts passed both probes with four clean d/w/r/y templates, seven gtd_daily entries and three starts-after links. Independently matched all seven unique open spans to the private diff and its command, including four preserved completion clauses, three fallbacks and unchanged Ack. No live edits or agent requests. The exact-diff gate and Bryan’s live ⌘↵ verification remain.

[2026-12-28T01:27:13Z · bob-cli-18s.1.8--3] Bryan approved the exact-diff gate custom-db0ae4f6-0453-43f5-baca-06edcf113159. Its command returned applied, changed 7. Read-only bob capture-tasks on athena, apollo and mac found identical text on all eight open rows, seven unique intended task chips, four completion clauses, three fallbacks, the quarter-before-year reminder and the intact Ack copy command. Bob query found schedules and repeat rules on all eight. All three hosts passed bob templates check (four clean templates, seven gtd_daily entries, three starts-after links) and the task-templates and bob-add-chip probes. Day summary was missing and ready to add on all three at verification. No epic symbols. No agent requested. Forever tasks stays open for repeat counts and red badges. Awaiting Bryan’s confirmation of pink chips and a successful ⌘↵ add.

[2026-12-28T01:42:28Z · bob-cli-18s.1.8--4] Manual gate custom-ce9d47e7-adea-4413-b73d-7e7a8af0766c was answered verified with no qualification. Bryan confirmed all seven pink chips and the ⌘↵ add. The gate reported day_summary missing. Read-only checks on the Mac first, then Apollo and Athena still showed one missing task after multiple successful syncs and eight minutes. All three used 2026-12-27 for today. Adjacent dates on the Mac were also missing. The earlier summary content predates this test. Mac Obsidian has Bob Chips 0.19.0 loaded and the ⌘↵ binding enabled. Its read-only targetAt reports ready to add one, its index has no matching task, and Command Mode has no recorded add in the test window. Asking whether it was added then removed or the shortcut did not complete. No notes changed and no agent requested.

[2026-12-28T02:36:02Z · bob-cli-18s.1.8--5] Gate custom-9bf07366-e5f2-4eb6-8abe-c7805f791977 supersedes the add portion of the first confirmation. Bryan selected no add, error or unsure with no further details. Pink chips remain confirmed. All hosts still pass bob templates check with 4 templates, 7 entries and 3 starts-after links. Bob local Dec 27 shows the Dec 26 task missing. Mac Command Mode has zero template-add run records since the migration, so no recorded CLI failure or success. The loaded Bob dispatcher precedes the built-in binding, targetAt on the open row from the line start, title, chip and end returns ready for one agent task, catalog policy is run and Command Mode read of templates show with the chip destination also reports one missing. The shortcut needs a focused editing view. The earlier view and keypress cannot be reconstructed. A read-only cursor and run receipt diagnostic can distinguish targeting issues from an actual run. No agent request, note change or source edit. Manual ⌘↵ success remains unverified.

[2026-12-28T14:49:20Z · bob-cli-18s.1.8--6] Shipped day-summary, week-review, quarter-review and year-review (d/w/r/y) in chezmoi 655bec12. Monitor z1rd52530t6b applied the config on Athena, Apollo and the Mac. After the gated Athena Bob Chips sync all three passed the task-templates probe and bob-add-chip marker. The approved exact-diff gate custom-db0ae4f6-0453-43f5-baca-06edcf113159 replaced seven open prompt spans with one day, two week, two quarter and two year chips. Verified completion clauses, fallback prompts, quarterly reminder, dates, recurrence and unchanged Ack on all hosts. Bryan confirmed seven pink chips and selected after his manual ⌘↵ in custom-582ab95b-9ee9-44d8-96c7-20ee72c6bb22. The Mac Command Mode API receipt at 2026-12-28 14:29:14 UTC recorded added_one into gtd_daily. All three synced afterward and read-only templates show agreed on the Dec 27 task open with zero missing and an empty draft for local Dec 28. The earlier Dec 26 target remains missing and was a different date. Fresh bob templates check was clean on all three with four templates, seven entries and three starts-after links. No epic symbols. Forever tasks remains open for counts and red badges, with on-demand adds covered by templates.

## Dependencies

- **Depends on:** [bob-cli-18s.1.1](bob-cli-18s.1.1.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18s.1.7](bob-cli-18s.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.8.md) | [bob-cli-18s.1.8](bob-cli-18s.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@655bec1`](https://github.com/bbugyi200/dotfiles/commit/655bec128c1c6c74c49c58dafd177be60fbec7a1) | feat(bob): add dated task templates for day summaries and period reviews | [bob-cli-18s.1.8](bob-cli-18s.1.8.md) | 2026-12-27 19:34:52 EST |
