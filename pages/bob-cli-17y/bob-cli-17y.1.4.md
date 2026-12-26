# Bead: bob-cli-17y.1.4 — The \`a\` key and the composer

[Bead Pages](../README.md) / [bob-cli-17y.1](bob-cli-17y.1.md) / bob-cli-17y.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.4` · **Size:** medium
**Created:** 2026-12-26 13:23:45 EST · **Closed:** 2026-12-26 15:29:29 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

## Description

compose: replace Delegate and `d` with Agent and `a`; build the composer and the waiting face, instant paint, queued Enter, styles and the preview gallery.

## Notes

[2026-12-26T20:28:48Z · bob-cli-17y.1.4] PROPOSED FOLLOW-UP: flaky perf test under load in bob-plugins — "cold build of 6,500 notes / 5,000 tasks fits 1.5 s in chunks of at most 16 ms" (scripts/test-block-id-prompt-task-wikilink-index-performance.cjs) failed once in npm run test:perf at load average 35 (worst chunk 21.2 ms), then passed 3 of 3 alone. block-id-prompt is untouched by this phase.

[2026-12-26T20:28:54Z · bob-cli-17y.1.4] PROPOSED FOLLOW-UP: narrow whole-line editor writes in bob-navigation-hotkeys — after the first code fence of a session Obsidian replaces the first character of the note outside the undo history (resetSyntaxHighlighting), so undoing a change that covered character 0 leaves an extra "-". The Agent stage now writes only the characters that differ. Other writers that go through planAlignedEditorChanges still replace whole lines, which matters only for a task on line 1.

[2026-12-26T20:29:01Z · bob-cli-17y.1.4] PROPOSED FOLLOW-UP: scripts/obsidian-task-reqs-e2e.cjs sometimes dies at start on athena — xvfb-run -a reports "Authorization required" and Obsidian exits before the scratch vault opens (2 of 8 runs here, all with other displays starting). A retry of the launch would fix it.

[2026-12-26T20:29:21Z · bob-cli-17y.1.4] Correction to the xvfb-run follow-up: the start failed in 2 of 11 runs, both while a second run of the same script was starting.

[2026-12-26T20:29:29Z · bob-cli-17y.1.4] Space then `a` opens the Agent stage: composer and Waiting faces, painted before any process starts, with queued Enter, Take back and Edit in note. `d` is unbound; agent_card.delegate and the #delegate anchor still work. Verified in bob-plugins: test:unit 15015 pass, 0 fail, 8 skipped; validate passes; test:perf 73 of 74, where the one failure is a block-id-prompt timing test that passed 3 of 3 alone. Real Obsidian on a scratch vault with a stand-in sase: 8 of 8 Agent and 7 of 7 TODO cases, including one-step undo. The gallery renders 60 images in light, dark, narrow and forced colors; I looked at a sample in each mode, not at all 60. The docs site builds and its links pass, but docs:check still stops at the stale bob-cli docs/develop/decisions.md recorded on .2 and .3. Deployed bob-navigation-hotkeys 2.140.0 without -F, and the vault files match. The installed sase-bob on athena has no `arming` preview field yet, so until it is upgraded a task owned by another machine shows the original refusal.

## Dependencies

- **Depends on:** [bob-cli-17y.1.2](bob-cli-17y.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [bob-cli-17y.1.3](bob-cli-17y.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-17y.1.5](bob-cli-17y.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.4/README.md) | [bob-cli-17y.1.4](bob-cli-17y.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@10bf973`](https://github.com/bobs-org/bob-plugins/commit/10bf9738afa88f21e799807599bce656174ed895) | feat(bob-navigation-hotkeys): launch agents from the Task Card with \`a\` | [bob-cli-17y.1.4](bob-cli-17y.1.4.md) | 2026-12-26 15:32:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17y.1.4][1] | Check for changes and notes before closing | 3 |
| read-by | [agent:bob-cli-17y.1.5][2] | See what sibling phases landed and noted | 1 |
| read-by | [agent:bob-cli-17y.1.6][3] | Sibling phase notes for the linked phase | 1 |
| read-by | [agent:bob-cli-17y.1.7][4] | Sibling phase notes for docs and proof phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md

<!-- sase:referenced-by:end -->
