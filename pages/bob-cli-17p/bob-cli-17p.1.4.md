# Bead: bob-cli-17p.1.4 — Repaint only visible tabs and make the inbox check instant

[Bead Pages](../README.md) / [bob-cli-17p.1](bob-cli-17p.1.md) / bob-cli-17p.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-17p.plan.md) · **Assignee:** `bob-cli-17p.1.4` · **Size:** medium
**Created:** 2026-12-26 08:05:01 EST · **Closed:** 2026-12-26 09:03:06 EST
**Plan:** [202612/review\_walk\_landing\_speed\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md)

## Description

cheap-repaints: skip hidden editors when property cards refresh, catch them up when they are shown, and replace the inbox check's vault scans with direct lookups.

## Notes

[2026-12-26T14:02:57Z · bob-cli-17p.1.4] HANDOFF for landing-proof: (1) hidden-editor bookkeeping is in 240d (propertyCardHostRefreshEditors, propertyCardHostCatchUpEditors); every card host shares one pair of active-leaf-change/layout-change listeners. A catch-up is one view.dispatch whose effects array has one refresh effect per missed card type, so count dispatches and effects separately. (2) Catch-up is not queued by the landing hold: a hidden tab the walk lands on repaints once at active-leaf-change, before the queued lanes. (3) Obsidian on athena shows the tab synchronously but fires active-leaf-change from a 0 ms timer and layout-change from a 10 ms one, so one frame with the old card is possible; not checked in real Obsidian, please watch for it there. (4) A tab in Reading view has a hidden source editor, so its editor updates are now skipped until it returns to Live Preview; Reading view painting is unchanged.

[2026-12-26T14:03:06Z · bob-cli-17p.1.4] Card refreshes now update only displayed editors, hidden tabs catch up in one dispatch when shown, and isInboxNotePath uses two direct lookups instead of two vault scans (bob-ledger-tools 1.218.1, bob-navigation-hotkeys 2.137.1, on top of 57a858ab). Verified on apollo: 14,764 unit tests passed, 0 failed, 9 skipped; validate and docs:check pass; perf 65 of 66. The perf miss is the cursor CPU budget tracked by bob-cli-w5: the clean base failed that test 2 of 3 runs and this change 3 of 3, cursor misses 6.54 ms on base and 6.65-6.85 ms here, budget 6.5 ms. An earlier full run, before the rebase, also hit the flake bob-cli-12q and the cold cargo timeout noted on bob-cli-17p.1.1; both passed on rerun. Deployed to the apollo vault with bob plugins sync, bundles byte-identical. Not run in real Obsidian; landing-proof does that.

## Dependencies

- **Blocks:** [bob-cli-17p.1.5](bob-cli-17p.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-17p.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.4/README.md) | [bob-cli-17p.1.4](bob-cli-17p.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@6eae571`](https://github.com/bobs-org/bob-plugins/commit/6eae571329a200b0795b517ef8fc2d4a4d34fa2d) | perf(plugins): repaint only visible tabs and look up inbox notes directly | [bob-cli-17p.1.4](bob-cli-17p.1.4.md) | 2026-12-26 09:03:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17p.1.2][1] | Check whether the parallel phase holding the vault deploy has landed | 2 |
| read-by | [agent:bob-cli-17p.1.4][2] | Confirm the close took effect | 3 |
| read-by | [agent:bob-cli-17p.1.5][3] | Need sibling phase results before proving the landing speed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.5/README.md

<!-- sase:referenced-by:end -->
