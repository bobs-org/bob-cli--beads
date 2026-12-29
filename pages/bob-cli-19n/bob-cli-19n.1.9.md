# Bead: bob-cli-19n.1.9 — Digits and gauges beside the menu bar b

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.9

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.9` · **Size:** medium
**Created:** 2026-12-28 15:50:55 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

mac_glance: widen the status item, draw one digit and gauge per machine, and keep the existing badges on the b.

## Notes

[2026-12-29T07:39:32Z · bob-cli-19n.1.9] mac_glance implemented in bob-mac-capture (uncommitted until macOS CI passes). StatusItemLayout is the single source of positions: badges are tied to the 18 pt b, proven by pixel tests against the square item and by NSButtonCell.imageRect; a hidden real NSStatusItem on the Mac places a 73 pt image at x=2 in a 77 pt item as assumed. Digits are part of the template image, so macOS tints them with the b; gauges and the blocked "!" are in the color overlay. Three machines = 77 pt, three two-digit ones stay under 90. Tooltip and VoiceOver name every machine, without an age for unknown ones because a tooltip does not tick. Setting off, no machines or an older bob = the square icon. Verified: StatusItemCapacityTests, StatusItemGlyphTests and the design renders ran on the Mac through a scratch assertion shim (0 failures); typecheck-tests and bundle passed there; portable suite 4154 tests, 0 failures on athena; docs-check passed on athena. Sheets for every state at 1x and 2x on light, dark and highlighted bars, with both badges, were looked at: every digit reads at 1x. Known limit: a blue gauge nearly vanishes on the solid systemBlue backdrop (the digit still reads); macOS 26, the minimum, is assumed to use a translucent pill there instead.

[2026-12-29T08:27:23Z · bob-cli-19n.1.9--1] Pre-landing macOS CI is green: run 52474792215 on throwaway commit 45c9f1b2, tree b8b8e05a, identical to the working tree declared for commit in bob-mac-capture. The status-item-machines-* sheets from that run (2x on all five backdrops, 1x light and dark) were looked at and match the earlier local renders. Remaining: confirm the landed commit with Scripts/macos-ci-check --landed, then close.

## Dependencies

- **Depends on:** [bob-cli-19n.1.8](bob-cli-19n.1.8.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.9.md) | [bob-cli-19n.1.9](bob-cli-19n.1.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f197abb`](https://github.com/bobs-org/bob-mac-capture/commit/f197abb14ea1bafeb1fffa3ad253303ffce5ec09) | feat(menu): show each machine's free agent room beside the menu bar b | [bob-cli-19n.1.9](bob-cli-19n.1.9.md) | 2026-12-29 03:28:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.10][1] | Align footer wording and API with sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md

<!-- sase:referenced-by:end -->
