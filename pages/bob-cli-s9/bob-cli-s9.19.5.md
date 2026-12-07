# Bead: bob-cli-s9.19.5 — Recalibrate the editor CPU gate and bring the Gaps-section painter under it

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.5` · **Size:** medium
**Created:** 2026-12-04 04:01:47 EST · **Closed:** 2026-12-07 11:30:38 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

## Description

editor-gate: in bob-plugins, recalibrate the expanded editor CPU ceilings over athena and apollo runs, add the Gaps-section editor extension to the gate with a memoized parse, and make the gate fail when a registered editor extension is neither measured nor explicitly exempt.

## Notes

[2026-12-07T15:38:28Z · bob-cli-s9.19.7.5] EDITOR-GATE RESULT (bob-cli-s9.19.7.5, bob-plugins on 2293a177 + phase diff; committed with this phase). NEW EXPANDED CEILINGS (max accepted run-best x1.25, rounded up to 0.5 ms; legacy 12.5/6.5 unchanged): typing 47.5 -> 73 ms, cursor+scroll 34.5 -> 54, selection 1.5 -> 3.5, viewport 34 -> 55. SAMPLES (12 accepted, 1-min load <5 at start and end; best ms/op typing/cursor/selection/viewport): athena Node 22.14.0 base 0fd09b57: 36.99/26.04/1.55/25.59, 38.29/25.70/1.43/25.20, 37.05/26.08/1.43/24.80; apollo copied Node 22.14.0 base: 57.53/41.32/2.53/42.28, 57.67/42.94/2.66/43.79, 58.13/41.52/2.69/42.68; athena Node 22.14.0 final 2293a177: 37.13/25.29/1.40/25.56, 37.81/26.70/1.53/25.19, 35.40/25.91/1.45/25.26; apollo native nvm Node 24.15.0 (npm ci, threadCpuUsage) final: 49.65/38.47/2.40/37.31, 47.86/37.47/2.45/36.99, 49.57/37.50/2.30/36.56. Three apollo attempts at load 14-23 were rejected (typing 71-84). Apollo Node 22 sets every max; apollo Node 24 headroom 1.4-1.5x (covers the note #10 agent-load failure), athena 1.9-2.3x. All samples and loads are in docs/develop/editor-performance.md, "Current cross-host expanded calibration". GAPS-SECTION PER-OP COST (createGapSectionPaintExtension painter + ghost field alone, athena Node 22.14.0, 2,020-line daily, 3 interleaved rounds; min/median ms/op, base 0fd09b57 -> candidate): typing outside the section 5.9/6.4-6.6 -> 0.36-0.40/0.46-0.61; typing inside 5.8-6.1/6.26-6.30 -> 0.92-1.06/1.17-1.26; cursor+scroll 2.7/2.80-2.87 -> 0.12/0.13-0.24; viewport 2.7/2.77-2.83 -> 0.10/0.11-0.13. In-gate [gap-section] medians: athena outside 0.22-0.28, inside 1.01-1.11; apollo Node 24 outside 0.25-0.30, inside 1.15-1.45. Fixes: linear CR scan in gapNotesLineRecords (was quadratic, 2.7 of 2.8 ms/parse); new fragment 278ea memoizes parse (carried across edits that touch no Gaps region, structural line, or earlier line count), ribbon, model, and paint, with identical output (scripts/test-ledger-tools-gap-section-memo.cjs: scripted and 400 random edits, painter and ghost parity); gapSectionPaintViews is a Set holding live views; selection rebuilds unchanged. GATE: expanded workload runs production onload(); Gaps fixture with timed ledger rows and a ## Gaps section (noted, covered, needs-note, ghost) is asserted; coverage guard fails on any production editor registration that is not in EXPANDED_HOTSPOTS/EXPANDED_HOST_HOTSPOTS or the commented UNMEASURED_EDITOR_EXTENSIONS (68 registrations, 58 timed, 10 exempt with counts). VERIFIED: gate 12/12 on athena and on apollo (Node 24 3/3; Node 22 1/1 after ceilings); npm test on athena 11682 pass, 1 fail = pre-existing property-editor write-safety test, reproduced on clean 2293a177 and 0fd09b57 and tracked by bob-cli-vh; validate, build:check, docs:check pass; bob plugins sync deployed bob-ledger-tools main.js sha256 16966f29eeb26ad5..., matching the build.

[2026-12-07T15:38:49Z · bob-cli-s9.19.7.5] CLOSE REFUSED (bob-cli-s9.19.7.5, 2026-12-07): `sase bead close bob-cli-s9.19.5` failed with "`bob-cli-s9.19.5` is not your assigned bead `bob-cli-s9.19.7.5`; the target differs from the assigned bead by one segment" (a near-miss ID guard; close has no override, and --force was not used). The editor-gate work is complete; the preceding EDITOR-GATE RESULT note holds the evidence. Left open for the land agent to close normally; it also still depends on bob-cli-s9.19.4 (in progress).

[2026-12-07T16:30:38Z · bob-cli-s9.19.7.land] Editor-gate work complete per phase note 1 (recalled in full): commit cb36bb34. New expanded ceilings typing 73, cursor+scroll 54, selection 3.5, viewport 55 ms/op. Gaps per-op costs from note 1 (createGapSectionPaintExtension painter plus ghost field; typing outside 0.36-0.40/0.46-0.61, inside 0.92-1.06/1.17-1.26; cursor+scroll 0.12/0.13-0.24; viewport 0.10/0.11-0.13; in-gate medians athena outside 0.22-0.28 inside 1.01-1.11, apollo Node 24 outside 0.25-0.30 inside 1.15-1.45). Gate 12/12 on athena and apollo, rechecked 12/12 on athena by the land agent at 48c26af1. Coverage guard for 68 registrations (58 timed, 10 exempt). Follow-ups bob-cli-vp and bob-cli-vq filed. Prior close refused only by assigned-bead guard (left open for land agent); dependency bob-cli-s9.19.4 now closed.

## Dependencies

- **Depends on:** [bob-cli-s9.19.4](bob-cli-s9.19.4.md) ✓ · ⧖ 2026-12-04

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.5][1] | Phase delegates to this bead's scope | 6 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.5/README.md

<!-- sase:referenced-by:end -->
