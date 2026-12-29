# Bead: bob-cli-19n.1.8 — The Mac app reads capacity and lists it in its menu

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.8` · **Size:** medium
**Created:** 2026-12-28 15:50:55 EST · **Closed:** 2026-12-29 02:01:46 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

mac_store: decode bob's capacity JSON, refresh it at the right moments, add the menu rows and the setting that turns it off.

## Notes

[2026-12-29T04:28:45Z · bob-cli-19n.1.8] mac_store implemented in bob-mac-capture (uncommitted until macOS CI passes). MachineCapacity.swift decodes Contract B; MachineCapacityStore refreshes (launch, panel, wake, unlock, Recheck, 60 s poll; only the menu passes -r) and expires each row at stale_at by itself; MachineCapacityMenu draws the rows (custom views, tag capacityRowTag, below both warnings); Settings > Agents toggle machineCapacityInMenuBar. For mac_glance: subscribe to MachineCapacityStore.$rows (face.glance/fill/tone, hue, spoken(at:)), CaptureEditorPalette.taskTagInk gives the NSColor. Fixtures in Tests/Fixtures/capacity are real bob output. Verified: 10/10 core capacity tests and the portable suite on athena apart from one load flake, all four targets type-check on the Mac, rows rendered on the Mac in light and dark and looked at, docs-check all gates passed on athena.

[2026-12-29T04:28:54Z · bob-cli-19n.1.8] PROPOSED FOLLOW-UP: two bob-mac-capture tests flake under host load — GateTests.test_sigint_after_push (Scripts/test_macos_ci_check.py, a 3.7 s gh timeout; failed once on apollo at load ~20, then 3/3 alone) and RefsReparentFetchingTests.testCapabilityProbesTheCatalogOnceAndRemembersSupport (first probe "unknown" once in the full suite on athena, then 5/5 alone). Neither touches the capacity change.

[2026-12-29T05:20:32Z · bob-cli-19n.1.8--1] macOS gate run 52449145395 failed only on the known flake bob-cli-171 (CaptureRangeSelectionHostedTests.testShiftLeftExtendsRangeWithoutCollapse, line 55); +1 recorded there. Every MachineCapacity test passed on hosted macOS, as did build, lint, bundle, launch and install. The capacity-menu renders from CI look right in light and dark. No code changed; the gate is being run again on the same files.

[2026-12-29T07:01:46Z · bob-cli-19n.1.8--3] Landed in bob-mac-capture as 0be6f3cfffa59871996e74754d89af55ab389cf1 (feat(menu): list each machine's free agent room in the status menu), on top of c3fe8f14. macOS CI run 52462838730 (push, attempt 1) passed on that exact SHA; Scripts/macos-ci-check --landed exited 0 (monitor ae975ffdd904). The pre-landing gate passed too (monitor 513f9bey9v93). No epic symbols were left for this phase.

## Dependencies

- **Depends on:** [bob-cli-19n.1.5](bob-cli-19n.1.5.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19n.1.9](bob-cli-19n.1.9.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.8.md) | [bob-cli-19n.1.8](bob-cli-19n.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@0be6f3c`](https://github.com/bobs-org/bob-mac-capture/commit/0be6f3cfffa59871996e74754d89af55ab389cf1) | feat(menu): list each machine's free agent room in the status menu | [bob-cli-19n.1.8](bob-cli-19n.1.8.md) | 2026-12-29 01:15:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.10][1] | Align footer wording and API with sibling phases | 1 |
| read-by | [agent:bob-cli-19n.1.8--2][2] | Confirm the phase scope and notes before landing the capacity menu | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.8.md

<!-- sase:referenced-by:end -->
