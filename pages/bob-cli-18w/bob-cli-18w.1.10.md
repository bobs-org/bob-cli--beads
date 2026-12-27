# Bead: bob-cli-18w.1.10 — A diamond on links to requirements

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.10` · **Size:** small
**Created:** 2026-12-27 13:49:19 EST · **Closed:** 2026-12-27 15:01:48 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

req-marks: draw the requirement diamond in front of a link whose target is a requirement, with the same states and limits as the task link ring.

## Notes

[2026-12-27T20:00:55Z · bob-cli-18w.1.10] PROPOSED FOLLOW-UP: close or re-check bob-cli-ta, whose four failures no longer reproduce — cross-note-reading-updates, cross-note-ready-becomes-done, cross-note-swap-once and swap-rerender-rings-done failed the same way on the clean base tree. Cause: in a split window, bob-navigation-hotkeys puts bob-wp-active-split on the .workspace-tabs pane, and taskLinkMarkReadingIsExcluded (285-plugin-task-link-marks-reading.js) read any bob-* ancestor as a Bob card, so each refresh removed every Reading view ring. A note with a property card was affected the same way. This phase ends that climb at the view and adds a unit test; scripts/obsidian-task-link-marks-e2e.cjs now reports no failed check.

[2026-12-27T20:01:07Z · bob-cli-18w.1.10] Known failure, not from this phase: the bob-plugins unit suite has one failing test, the task-tags fallback parity test, because bob-cli changed the #agent description. Already tracked by bob-cli-18x.

[2026-12-27T20:01:48Z · bob-cli-18w.1.10] A link to a requirement now wears its diamond in Live Preview and Reading view: hollow when open, slashed when dropped, an arrow when moved out, filled when met. Links to notes stay plain. Contract: docs/task-link-marks.md, "Links to requirements", vectors TQ1-TQ16, TT8, TG7-TG10. Plugin: bob-ledger-tools 1.229.0, deployed to the vault. Verified: 13 new unit tests; the real Obsidian check has no failed check in either view; light and dark previews; sase tool run check and docs-check pass; bob-plugins perf suite, validate and docs:check pass; unit suite passes except the parity test tracked by bob-cli-18x. Cost, for a 1,000-line note with 2,000 links to 20 notes: the same 20 file reads as before and an unchanged first paint. When each of those notes has 30 named requirements, about 40 ms of extra work in total runs after the reads, outside rendering. Also fixed: Reading view lost its rings after a refresh in a split window or a note with a property card.

## Dependencies

- **Blocks:** [bob-cli-18w.1.12](bob-cli-18w.1.12.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.10/README.md) | [bob-cli-18w.1.10](bob-cli-18w.1.10.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`df8dd29`](https://github.com/bobs-org/bob-cli/commit/df8dd29c3c27d867623ce3ff6d8bd912194835e1) | docs(task-link-marks): give links to requirements their diamond | [bob-cli-18w.1.10](bob-cli-18w.1.10.md) | 2026-12-27 15:08:54 EST |
| bob-plugins | [`bob-plugins@22a1c79`](https://github.com/bobs-org/bob-plugins/commit/22a1c79a5c220ceb4d01cbebd81cd4a290ae037f) | feat(ledger-tools): draw a diamond on links to requirements | [bob-cli-18w.1.10](bob-cli-18w.1.10.md) | 2026-12-27 15:11:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.10][1] | Review bead scope and notes before declaring the plugin commit | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.10/README.md

<!-- sase:referenced-by:end -->
