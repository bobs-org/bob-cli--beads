# Bead: bob-cli-18s.1 — Task templates, and a task chip that adds their tasks

[Bead Pages](../README.md) / [bob-cli-18s](README.md) / bob-cli-18s.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.land`
**Created:** 2026-12-27 09:11:40 EST · **Closed:** 2026-12-28 15:31:34 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_templates_and_task_chips_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md

<!-- sase:links:end -->

## Description

One key adds a named set of tasks from Obsidian or the capture panel, with real dates, agent tags, recipes and "starts after" links already filled in. A pink task chip does the same from inside a task. Adding twice never makes a duplicate. The seven agent-prompt copy chips in gtd_daily become task chips.

## Notes

[2026-12-27T14:38:05Z · bob-dispatch] Bob task updated

\```text
~ Requirement 3
    was: As our first use-case for new task chips, we should migrate the copy chips used in the gtd_daily area note (the ones that would benefit from this change at least).
    now: As our first use-case for new task chips, we should migrate the copy chips used in the [private link] area note (the ones that would benefit from this change at least).
\```

The Bob Task section of bob-cli-18s is the current version.

[2026-12-27T18:10:07Z · bob-dispatch] Bob task updated

\```text
+ Requirement 4: As a part of this change, we should add an excellent new glossary term for "task chip" and "task template"!
\```

The Bob Task section of bob-cli-18s is the current version.

[2026-12-28T03:23:17Z · bob-cli-193--1] DISCOVERED ISSUE: On athena, npm test on bob-plugins b4bc37c6 cancelled “a config that an editor replaces is noticed” (scripts/test-task-templates-store.cjs:225, introduced in 9af38ab9 by 18s.1.5). Reproduces in isolation with node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-task-templates-store.cjs. The promise is pending when the event loop exits. TemplateConfigFile.watch uses persistent: false, so the test needs a bounded referenced timer while it waits for the rename callback. Clear the timer and stop the watcher during teardown. No Bob Chips files changed in bob-cli-193. See file:explicit:7f3cb74bf9b96063580f80f9.

[2026-12-28T05:41:25Z · bob-cli-18w.1.land] DISCOVERED ISSUE: a Mac test from 03469d57 (18s.1.4) is flaky. CaptureNamedTemplateShelfTests.testLetterFillsInTheDraftAsTextAndReturnCapturesIt failed on master 7eeaa765 (run 52197769381, the only failure of 6,589) at line 56: the log held a capture-complete call. The same tree had passed in snapshot run 52192256340. It keeps Mac master CI red. Also, three phases of bob-cli-18w.1 (.8, .9, .12) hit the watch test from note 3 on clean trees. Relayed by the bob-cli-18w.1 land agent.

[2026-12-28T15:12:50Z · bob-cli-18s.1.land] LANDING, part 1 (land agent). All eight phases are done and their notes are addressed. No phase recorded a NO COMMIT note. The landing scenarios pass in scratch vaults and in real Obsidian on athena, and the live chores and templates are clean on all three computers. The epic stays open for the remaining work, which is proposed as a tale.

REMAINING EPIC WORK, all in the tale:
- Integration bug: since f227f5576, a template whose task has a named row (a nested ^id) is refused on the second press with block_id_in_use, because the check runs before existing tasks are cut out. Bryan's four templates have no named rows.
- Notes 3 and 4 of this epic are both real and still open. The watch test is cancelled 5 of 5 times on athena. A held timer fixes it, 8 of 8. The Mac test failed on master in runs 52197769381 and 52299630108. Its log also holds the background menu refresh that follows each capture, so the assertion is too broad and the app is right.
- 18s.1.7 notes 3 and 4: the task chip e2e still races the followed link (1 of 7 runs), and the editor harness's addCommand returns nothing, so the template store never starts there.
- Requirement 4 of bob-cli-18s: glossary terms for Task Template and Task Chip. Bryan added it after the plan was approved, so the tale asks for the memory edits.

FOLLOW-UP TRIAGE, finished:
- 18s.1.1 note 4 (keep one private run out of a public agents sidecar): filed bob-cli-19h.
- 18s.1.2 note 2 and 18s.1.3 note 1 (templates check misses a home note that does not exist, and an unfinished agent TODO): filed together as bob-cli-19e.
- 18s.1.4 note 1 (q does not close the Control-T shelf): filed bob-cli-19f. It predates the epic.
- 18s.1.6 note 1 and 18s.1.7 notes 1 and 5: +1 on bob-cli-10f and bob-cli-18x.
- 18s.1.6 note 2 and 18s.1.7 notes 2 and 6: +1 on bob-cli-pg, bob-cli-w5 and bob-cli-vi.
- 18s.1.8 note 3 (bob plugins sync -p also retires plugins): declined. The help and docs/develop/deployment.md say that any sync retires the listed ids, it only deletes stamped copies, and it backs them up first.
- The plan's "Later" item (bob tick adds the summary and the week review): filed bob-cli-19g.
- Not from this epic, seen in the same CI runs: +1 on bob-cli-14e and bob-cli-16x.

[2026-12-28T17:23:58Z · bob-cli-195.1.land] DISCOVERED ISSUE: CaptureNamedTemplateShelfTests.testLetterFillsInTheDraftAsTextAndReturnCapturesIt failed again at line 56 ('a menu of notes would take the Return that captures') in bob-mac-capture master run 52299630108 on 16060aa9. The identical tree 6a4352f8 passed in snapshot run 52293208586. Same flake as note #4, and it left Mac master CI red again. Found by the bob-cli-195.1 land agent, whose epic does not touch the template shelf.

[2026-12-28T17:53:35Z · bob-cli-18s.1.land--code] PROPOSED FOLLOW-UP: add glossary:task-template and glossary:task-chip — the decisions task_template_term and task_chip_term were settled automatically as no, with no human review, so neither memory note was edited. Requirement 4 of bob-cli-18s stays unmet until Bryan allows them. The texts are in bob-cli-19m.

[2026-12-28T20:31:34Z · bob-cli-18s.1.land--2] LANDED. All eight phases are done; the landing tale (plan:202612/land_task_templates.md) fixed what the landing found. Requirement 4 of bob-cli-18s (glossary terms) is NOT met: both decisions were settled as no without human review. It waits on bob-cli-19m.

LANDING CHECKS
- Scratch vaults with Bryan's four real templates: one task per ID when pressed twice, day then week, week then day, week on a Tuesday, after archiving, across midnight and in week 53. A typo in a link is refused by check and add, and writes nothing.
- Real Obsidian on athena (bob-plugins c03be146): the Ctrl+T, chip editor and chip suites pass, including a chip in last week's completed chore.
- Live, read-only: bob templates check is clean on apollo, athena and the Mac (apollo rechecked at close). bob-host-currency passes. All seven gtd_daily chores have their chips.
- The approved decision and the Command Chip correction are in. epic-symbols lists nothing. just symvision does not exist here, so it was skipped.

WHAT THE TALE CHANGED
- bob-cli: a template with a named row works more than once. Templates no longer ask the notes about row IDs while the draft is read; only rows of tasks that will be added are checked, against each note's one cached read. A clash is block_id_in_use with the draft line and the note line, and suggests a date name. id_without_date covers rows. capture-parse uses the same lookups as before.
- bob-plugins (tests only): the config watch test holds its wait; the editor harness's addCommand returns the command, which ends five TypeErrors; the chip e2e waits for the followed link, and holds the first run until both fast presses landed.
- bob-mac-capture (test only): the template shelf test ignores the background menu probes. The app was right.

CHECKS
- Mac: ci.yml run 52359153472 passed (scripts and macos) on tree b1041b03, exactly the files to be committed. The try before it was OOM-killed on apollo and gave no result. master has since gained 18446182, which does not overlap. macos-ci-check --landed still has to run after the push.
- Mac, before the fast-forward to 1035dfcb: portable-check passed on athena (4,120 tests); bundle and typecheck-tests passed on the Mac.
- bob-cli: sase tool run check passed (run ec3013f2e4a0392b5400cb41910a5518), and just docs-check in a scratch copy on athena. master then gained b2cb57cf7, which also edits capture_parse.rs. On the merged files, on athena: all 53 test binaries passed (11,581 unit and 6,086 CLI tests), just fmt and just lint passed. docs-check was not run again.
- bob-plugins: watch test 8 of 8 and chip e2e 12 of 12 on athena; build:check, validate and docs:check passed on 1054c0df. After the fast-forward to 229b939a only the watch test (passed) and the editor CPU test were run again.
- Editor CPU test: its 12.5 ms typing budget is missed now and then under load (bob-cli-w5). In 6 alternating runs each on athena (load 22 to 35): fixed script 2 of 6 over on the new base and 1 of 6 on the old; the committed script 1 of 6 on each. The template store now really runs there; that cost about 0.4 ms in the earlier 7 pairs. Budget unchanged.
- Other bob-plugins failures, none from this work: task-tags parity (bob-cli-18x), today-links pane test (bob-cli-12q). test-navigation-prose-field-performance missed 8 ms once on loaded apollo and passed on athena.
- bob plugins sync --no-pull had nothing of ours to copy. It refused bob-ledger-tools and bob-navigation-hotkeys, which held newer unlanded builds. Not forced.

FOLLOW-UPS
- Filed: bob-cli-19h (keep a private run out of a public agents sidecar), bob-cli-19e (templates check misses a missing home note and an unfinished agent TODO), bob-cli-19f (q does not close the Control-T shelf), bob-cli-19g (bob tick adds the summary and week review), bob-cli-19m (glossary terms).
- +1: bob-cli-10f, bob-cli-18x, bob-cli-pg, bob-cli-w5, bob-cli-vi, bob-cli-14e, bob-cli-16x, bob-cli-12q.
- Declined: 18s.1.8 note 3 (sync -p also retires plugins). That is documented, only deletes stamped copies, and backs them up.
- Notes 3, 4 and 6 of this epic are fixed by the tale.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.land.md) | [bob-cli-18s.1](bob-cli-18s.1.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`02d04ed`](https://github.com/bobs-org/bob-cli/commit/02d04edd4daab24cb1300656f6c952ce00a1f1e5) | fix(templates): add a template with a named row more than once | [bob-cli-18s.1](bob-cli-18s.1.md) | 2026-12-28 15:34:17 EST |
| bob-mac-capture | [`bob-mac-capture@35805ee`](https://github.com/bobs-org/bob-mac-capture/commit/35805ee2eb812e419da6688708993eaa153cd2ec) | test(capture): ignore background menu probes in the template shelf test | [bob-cli-18s.1](bob-cli-18s.1.md) | 2026-12-28 15:35:26 EST |
| bob-plugins | [`bob-plugins@d7f49fd`](https://github.com/bobs-org/bob-plugins/commit/d7f49fdd37698c4c9129eff0977da5ad079e3bf8) | test(chips): keep the task template tests from racing | [bob-cli-18s.1](bob-cli-18s.1.md) | 2026-12-28 15:36:14 EST |
| bob-cli--plans | [`bob-cli--plans@358517c`](https://github.com/bobs-org/bob-cli--plans/commit/358517ce22a20c3181c1de52788099b0b5b54dc4) | docs(plans): mark the task template epic done | [bob-cli-18s.1](bob-cli-18s.1.md) | 2026-12-28 15:37:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.1][1] | Need epic notes and phase statuses | 1 |
| read-by | [agent:bob-cli-18w.1.land][2] | Triage follow-ups while landing bob-cli-18w.1 | 2 |
| read-by | [agent:bob-cli-193--1][3] | Identify the active epic phase responsible for the newly added config watcher | 1 |
| read-by | [agent:bob-cli-195.1.land][4] | Check whether the named template shelf test flake is recorded | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18s.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18w.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-193.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.land/README.md

<!-- sase:referenced-by:end -->
