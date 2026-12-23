# Bead: bob-cli-13r.1 — Question tasks that file their answer before they close

[Bead Pages](../README.md) / [bob-cli-13r](README.md) / bob-cli-13r.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.land`
**Created:** 2026-12-22 20:33:23 EST · **Closed:** 2026-12-23 15:03:47 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/question_tasks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md

<!-- sase:links:end -->

## Description

A task typed QUESTION holds one answer bullet that Bryan or an agent can write. It becomes Done only after that answer is filed as a record in the question album, with links both ways. Agents answer with one command and cannot close the bead without it.

## Notes

[2026-12-23T09:03:52Z · sase-23l.4] DISCOVERED ISSUE: sase master fails tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget since 485c1d4aa4 (bob-cli-13r.1.14). Measured with tools/tui_import_closure: 38f68838c3 loads 11,366,689 bytes against the 11,366,949 cap, and 485c1d4aa4 loads 11,367,163, which is 214 over. That commit adds 474 bytes to modules the TUI loads at startup: sase.bead.model +337, _project_mutations_crud +81, _project_mutations_return +56. Its full test lane ran on 297536e1b4 and it was then rebased, so the test never ran on the combined tree. sase-23l.4 (f62ea16264) landed on top and adds 171 bytes, so master now loads 11,367,334, 385 over. The test's policy is to defer the growth, for example by moving the answer-receipt check out of sase.bead.model, and not to raise the cap.

[2026-12-23T14:30:15Z · bob-cli-133.1.land] DISCOVERED ISSUE: bob-plugins npm run test:unit fails 6 tests since d3570220 (bob-cli-13r.1.10), and still at f43c487b. Bisected with exported trees: scripts/test-task-status-cycler-ctrl-enter.cjs, test-task-status-cycler-reference-lifecycle.cjs and test-task-status-cycler-task-links-api.cjs give 99 pass, 0 fail at a9692fd8 and 93 pass, 6 fail at d3570220. Failing: 'Vim Ctrl+Enter dispatches task transitions and restores a reopened identity', 'non-Vim open/done command finalizes the closed task identity', and four completeTaskAtCursor or Ctrl+Enter cases in task-links-api, which throw "Cannot read properties of undefined (reading 'getAbstractFileByPath')". I did not check whether only the test harness lacks app.vault or the new close guard needs its own check. Repro in under 2 s: node --test --require ./scripts/hermetic-bob-env.cjs <those three files>. bob-plugins has no CI, so nothing else reports this. Found by the bob-cli-133.1 land agent, whose epic touches none of these files.

[2026-12-23T16:37:17Z · bob-cli-13r.1.13--3] DISCOVERED ISSUE: bob-cli's cli test question_filing::check_lists_what_filing_can_repair always fails on macOS. It came in with 37394e1d7 (bob-cli-13r.1.5). At tests/cli/question_filing.rs:723 the expected editor command uses fs::canonicalize(bob.path("asks.md")), which gives /private/var/... on a Mac, while `bob questions check` prints the vault path as it was given, /var/... (src/native/questions/check.rs:159). On Linux both paths are the same, so CI there passes. Seen in macos.yml runs 51348114020 (82b9cd186) and 51365490506 (ac4fb25e2); in the second it was the only failure among 5,706 cli tests. Impact: macos.yml cannot pass on master, and the release train runs the same macOS tests. Likely fix, not tried: build the expected path from bob.path("asks.md") without canonicalize. The other macOS failure in run 51348114020, unresolved_links::each_target_and_id_is_reported_once_in_draft_order, is already bob-cli-14e. Found while checking CI for bob-cli-13r.1.13, which touches neither file.

[2026-12-23T17:46:25Z · bob-cli-13r.1.land] LANDING REVIEW (bob-cli-13r.1.land). All 15 phases and their notes were read and checked against the code; there are no NO COMMIT notes and no epic symbols. The full flow passed in a scratch vault with bob 0.10.0+210.g0ad02d1, and bob questions check is clean on the live vault from athena, apollo and the Mac. Linux CI is green on 0ad02d157.

REMAINING EPIC WORK, planned as a tale that also closes this epic: a question loses an inherited type in CLI moves (13r.1.6 note 1); merges never adopt an answer (13r.1.3 note 1); bob questions cannot find a task whose block ID is still in the note queue, which came in with bob-cli-13q.1; questions list -t skips the archive and capture --help is out of date (13r.1.12 notes 3 and 4); the macOS test in epic note 3; bob conflicts is missing from the list of commands that write Done; the glossary's SASE Block entry says Zone 3 (13r.1.3 note 2, asked as a memory decision).

EPIC NOTES. Note 1 (sase import budget) is fixed by sase 1c129621e7: 11,365,599 bytes against a cap of 11,366,949. Note 2 (six bob-plugins tests): the tests read the real ~/.config/bob/config.yml, which now turns questions on. The plugin itself is fine; with an empty XDG_CONFIG_HOME all 14,203 unit tests pass. The fix is in the tale.

NEW TASKS. bob-cli-14s configuration.md word budget (13r.1.4 note 2). bob-cli-14t link picker footer (13r.1.8 note 1). bob-cli-14y questions on mobile (13r.1.8 note 2). bob-cli-14u link list contrast (13r.1.9 note 2). bob-cli-14v hidden Reading view editors (13r.1.10 note 1). bob-cli-14w mail checkbox e2e (13r.1.10 note 2). bob-cli-14x checkboxes in query results (13r.1.10 note 3). bob-cli-150 sase-core timing flake (13r.1.14 note 2). bob-cli-14z close a question bead after Bryan answers (13r.1.15 note 2).

ALREADY TRACKED. +1 on bob-cli-vi (13r.1.9 note 3), bob-cli-11l (13r.1.14 note 1) and bob-cli-jn (13r.1.14 note 3). No new report for 13r.1.11 note 1 and 13r.1.15 note 3: bob-cli-126, bob-cli-132, bob-cli-11q, bob-cli-11p and bob-cli-11a have them.

DECLINED OR DONE. 13r.1.7 note 1 (Neighbors lint): fixed, lint passes in CI on master. 13r.1.11 note 2 and 13r.1.15 note 1 (hosts and skill copies): athena and apollo have sase with --answer-digest, and chezmoi f61a7e8b deployed the new bob_claim text; the Mac's sase lacks the option, but the Mac does not dispatch. 13r.1.12 note 2 (mark open-pomodoro-names-follow-task-links partly superseded): declined, because that record already says MEET entries never rename, and the new record names the exception and links to it. 13r.1.12 note 5: Obsidian on the Mac was restarted at 06:58, after the plugin sync. bob-cli-11w is closed as fixed by 0fb85eef3.

[2026-12-23T20:03:47Z · bob-cli-13r.1.land--code] Landed the last gaps from plan:202612/question_tasks_landing.md. (1) A move keeps a question a question: every mover writes [type:: QUESTION] when only the old note gave it, subtasks included. (2) A question adopts the answer in bob task merge, capture > and <, and merge labels, and the merge-in picker no longer counts it as a note. (3) bob questions reads the notes with the note queue in them, so an agent can answer by its queued block ID; the answer goes straight into the file, and it joined the claim after athena -> Mac -> athena syncs with no conflict. (4) The macOS editor-path test, questions list -t for archived questions, the capture --help text, and the bob conflicts row are fixed. (5) bob-plugins tests no longer read the real config. (6) glossary:sase-block says Zone 4.
Verified: bob-cli fmt and clippy clean, the full test suite in three parts 17,800 passed and 0 failed, docs-check passed; merged with the two newer master commits the affected tests pass (806 lib, 235 cli). bob-plugins test:unit 14,196 passed and 0 failed without setting XDG_CONFIG_HOME, validate 15/15, docs:check passed. Ordinary runs without a questions: block behave as before (tests for each change). Benchmark old/new p50: capture move 1374/1297 ms, merge 953/928 ms, merge with an answer 1081/1118 ms. In a scratch vault: ask, answer as an agent, move, refused close, file, close, reopen, close, archive, check: one record and a clean check. bob questions check is clean on the live vault. The macOS fix was not run on a Mac; CI will show it. Epic symbols: none.

## Dependencies

- **Blocks:** [bob-cli-15a](../bob-cli-15a/README.md) ◇ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13r.1.land.md) | [bob-cli-13r.1](bob-cli-13r.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bb55905`](https://github.com/bobs-org/bob-cli/commit/bb559056647eca3732647fe3aa370fdecf7da206) | feat(questions): keep, adopt, and answer questions everywhere | [bob-cli-13r.1](bob-cli-13r.1.md) | 2026-12-23 15:05:39 EST |
| bob-plugins | [`bob-plugins@bc37a7d`](https://github.com/bobs-org/bob-plugins/commit/bc37a7d06d551bc41bea772a89bb8d1f44ee6579) | test: keep the user's bob config out of unit and perf tests | [bob-cli-13r.1](bob-cli-13r.1.md) | 2026-12-23 15:07:00 EST |
| bob-cli--plans | [`bob-cli--plans@4300da0`](https://github.com/bobs-org/bob-cli--plans/commit/4300da0b404f5796098df79c8baac133af35b69d) | docs(plans): mark the question tasks epic done | [bob-cli-13r.1](bob-cli-13r.1.md) | 2026-12-23 15:08:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.land][1] | Check whether the active questions epic already knows its cycler test failures | 1 |
| read-by | [agent:bob-cli-13m.1.land][2] | Check whether the question epic is active and owns the clip interaction | 1 |
| read-by | [agent:bob-cli-13p.6][3] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.2][4] | See sibling phases and notes for the question epic | 1 |
| read-by | [agent:bob-cli-13r.1.3][5] | Context for sibling phases of my phase | 1 |
| read-by | [agent:bob-cli-13r.1.4][6] | Check epic notes and siblings | 1 |
| read-by | [agent:bob-cli-13r.1.8][7] | Need epic context and phase notes | 2 |
| read-by | [agent:bob-cli-14g--code][8] | Check whether the cycler test failures from d3570220 are already recorded | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.4/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.8/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-14g.md

<!-- sase:referenced-by:end -->
