# Bead: bob-cli-16k.1.6 — Read both layouts and prove the section changes preserve tasks

[Bead Pages](../README.md) / [bob-cli-16k.1](bob-cli-16k.1.md) / bob-cli-16k.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.6` · **Size:** medium
**Created:** 2026-12-25 08:28:31 EST · **Closed:** 2026-12-25 12:13:45 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

## Description

sections_rule: add both layouts and safe repair to the pure grouping transform, update merge, capture and snapshot readers, and publish shared vectors. Keep production writers on the existing layout of each container.

## Notes

[2026-12-25T17:13:28Z · bob-cli-16k.1.6] PROPOSED FOLLOW-UP: note PDFs drop an authored topic heading that holds only lanes — the snapshot maps H3 and deeper to one level (view.rs HeadingLevel), so in prune_bob_blocks (note_snapshot/transclusion.rs) "### Kitchen" followed at once by "#### Next" or "#### Next & In Progress" looks empty and is removed, while its tasks stay under the lane. The rule ignores lane titles and this phase did not touch it. A topic with a Ready task of its own keeps its heading.

[2026-12-25T17:13:36Z · bob-cli-16k.1.6] For 16k.1.7 and 16k.1.8: task_status_groups::transform and task_settle::settle_note take a Grouping {classification, layout: LayoutChoice::{Keep, Use(Layout)}, agents: &dyn Fn(&str) -> AgentAnswer}. Every production caller passes Grouping::keep (keep the layout, agent answer Unknown). The closure gets the task line as the schedule rule left it, and is asked only about [/] roots going to a split layout. Unknown leaves a task under Review if it is there, and otherwise files it In Progress. GroupedSection.lanes has review/in_progress/next counts in the split layout; next_and_in_progress stays the total. The cfg_attr dead_code allowances on LayoutChoice::Use, AgentAnswer, lanes and LaneCounts should go once the writers use them. tests/fixtures/task_settle/vectors.json is version 2: each case may have "layout" and "agents", and its README says what an engine must check, including that a keep run after each conversion changes nothing. Tasks in a group are now in document order. A merge regroups only when both sides were grouped, so an older engine's damage goes away at the next reconcile, not in the merge.

[2026-12-25T17:13:45Z · bob-cli-16k.1.6] Both lane layouts are read and written by the pure transform; production writers keep each container on its layout. Verified: sase tool run check passed (run 7417694c5104dc77f364727cf954e5e2), just docs-check passed. 30 new shared vectors cover both conversions, keep, unknown and mixed agent answers, topics, CRLF, authored Review, nested damage and Blocked-only; keep after each is byte-identical. A property test converts generated notes back and forth without losing a block. The repair fixture is real output of the pre-change bob on a split note. Five new merge fixtures (split or joined against edits, older engine, authored Review, text written in a lane) keep every task and edit once with no spurious set-asides, also through the CLI sync, conflict and undo tests; no existing merge fixture changed. A lane now pairs only with a lane of the same title, so text written in an emptied lane stays under its heading. Capture and PDF tests cover Review, In Progress and Next inside and outside Tasks. Live vault, read-only: about 7,900 notes have no Review, In Progress or Next heading under Tasks, and a dry-run reconcile over 6,551 files prints the same JSON with the old and new bob.

## Dependencies

- **Depends on:** [bob-cli-16k.1.2](bob-cli-16k.1.2.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.7](bob-cli-16k.1.7.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.8](bob-cli-16k.1.8.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.6/README.md) | [bob-cli-16k.1.6](bob-cli-16k.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`77eacbf`](https://github.com/bobs-org/bob-cli/commit/77eacbfdef89345cd5a1751967e06281e669aa44) | feat(tasks): read separate Review, In Progress and Next sections | [bob-cli-16k.1.6](bob-cli-16k.1.6.md) | 2026-12-25 12:14:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.6][1] | Check for changes to the bead before closing it | 3 |
| read-by | [agent:bob-cli-16k.1.7][2] | Predecessor phase notes on layout and agent answers API | 1 |
| read-by | [agent:bob-cli-16k.1.8][3] | Check what neighbouring phases landed for the plugin phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.8/README.md

<!-- sase:referenced-by:end -->
