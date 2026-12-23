# Bead: bob-cli-13r.1.10 — Open the Answer Card from every Obsidian close

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.10` · **Size:** medium
**Created:** 2026-12-22 20:33:27 EST · **Closed:** 2026-12-23 05:01:33 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

close-guard: put the card between the mail guard and the Took card, hand Accept & close to it, and refuse group closes that include an unfiled question.

## Notes

[2026-12-23T10:01:13Z · bob-cli-13r.1.10] PROPOSED FOLLOW-UP: other plugin writers may still write to a hidden Reading view editor, whose edits Obsidian never saves — bob-plugins task-status-cycler getOpenMarkdownEditor (120-plugin-dependency-ids.js, dependency ID renames) returns any open pane, and only some bob-navigation-hotkeys writers check view.getMode(). This phase fixed the close paths only (getOpenMarkdownEditors, cyclerTookCaptureViews, checkbox clicks). Seen in a real Obsidian on base a9692fd8: closing a Task Link while its note was open in Reading view struck the link and lost the Done write. The navigation-hotkeys writers are not verified; audit them and skip hidden editors with a helper like cyclerEditorIsHidden.

[2026-12-23T10:01:19Z · bob-cli-13r.1.10] PROPOSED FOLLOW-UP: scripts/obsidian-mail-close-checkbox-e2e.cjs in bob-plugins cannot run — it stops at once with "lib.waitForDebugger is not a function", the same on base a9692fd8. Its offline self-test still passes, so nothing reports it. It never caught that mail checkbox clicks in Reading view skipped the guard (fixed in this phase).

[2026-12-23T10:01:25Z · bob-cli-13r.1.10] PROPOSED FOLLOW-UP: a checkbox clicked inside Tasks or Dataview results closes a question (or a Gmail Task) without asking — the click guard leaves query results alone on purpose. Documented as a limit in bob-plugins docs/question-tasks.md and bob-cli docs/questions.md; bob questions check lists such a question later.

[2026-12-23T10:01:33Z · bob-cli-13r.1.10] Closing a question in Obsidian now runs mail guard, Answer Card, Took card, bob questions file, then the existing close; successors come last. Covered with tests: Ctrl+Enter on a task, Task Link and embed; cycling to Done; counted ranges; Pomodoro cascades; successor offer closes (with and without a block ID); checkbox clicks in Live Preview and Reading view; Accept & close; relations that complete a question. Groups refuse and name the unfiled question. Cancelling opens no card, a failed close plus retry leaves one record, walks advance once, and missing or old Ledger Tools, an old bob, mobile, and no questions: block are covered. Verified on bob-plugins aa14b614 plus this change: unit suite 0 failures (820 files), test:perf 62/62 (before merging the bob-conflicts commit), validate 15/15, docs:check and bob-cli just docs-check passed. Real Obsidian with the real bob: new obsidian-question-close-e2e 9/9 and the Answer Card e2e 8/8. Also fixed, found by that e2e: Reading view clicks skipped the mail guard, and closing a Task Link lost its write when the note was open in Reading view. Synced to the vault without -F: task-status-cycler 1.72.0, bob-ledger-tools 1.200.0, bob-navigation-hotkeys 2.127.0. Raised the task-status-cycler bundle ceiling to 2063934 bytes.

## Dependencies

- **Blocks:** [bob-cli-13r.1.12](bob-cli-13r.1.12.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.6](bob-cli-13r.1.6.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13r.1.9](bob-cli-13r.1.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.10/README.md) | [bob-cli-13r.1.10](bob-cli-13r.1.10.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`212b460`](https://github.com/bobs-org/bob-cli/commit/212b4600c06b32dedd4f702690a2823880deb52f) | docs(questions): describe how Obsidian closes a question | [bob-cli-13r.1.10](bob-cli-13r.1.10.md) | 2026-12-23 05:02:55 EST |
| bob-plugins | [`bob-plugins@d357022`](https://github.com/bobs-org/bob-plugins/commit/d35702207bc074b877a99202c80062908d6f78fd) | feat(questions): file a question's answer before it closes | [bob-cli-13r.1.10](bob-cli-13r.1.10.md) | 2026-12-23 05:03:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.10][1] | Confirm the phase is closed | 3 |
| read-by | [agent:bob-cli-13r.1.9][2] | See the boundary with the next phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.9/README.md

<!-- sase:referenced-by:end -->
