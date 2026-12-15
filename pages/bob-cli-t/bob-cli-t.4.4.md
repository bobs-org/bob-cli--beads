# Bead: bob-cli-t.4.4 — Close bob-cli-t and clean its expired symbol allowances

[Bead Pages](../README.md) / [bob-cli-t.4](bob-cli-t.4.md) / bob-cli-t.4.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t.land.md) · **Assignee:** `bob-cli-t.4.4` · **Size:** small
**Created:** 2026-08-15 11:31:16 EDT · **Closed:** 2026-08-15 12:14:51 EDT
**Plan:** [202608/land\_multi\_capture.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/land_multi_capture.md)

## Description

land_original_multi_capture_epic: perform the final drift and note audit, record every follow-up outcome, close bob-cli-t, run post-close symvision cleanup, and mark plan:202608/multi_capture.md done.

## Notes

[2026-08-15T16:14:17Z · bob-cli-t.4.4] PROPOSED FOLLOW-UP: Repair pre-existing SASE plan-link validation drift — `sase plan links validate --show-warnings` fails on 57 existing prompt Markdown files left in the plans store plus one parent-unpublished warning, unrelated to bob-cli-t.4.4.

[2026-08-15T16:14:51Z · bob-cli-t.4.4] Verified final bob-cli-t.4.4 audit: bob-cli-t.1/.2/.3 and bob-cli-t.4.1/.2/.3 are closed done; bob-cli-x is closed done with macOS CI run 31894453684. Current tips after fetch are bob-cli 3beae5b and bob-mac-capture a9ffab9, both matching origin/master with no pending commits. Reviewed commit windows a8c9ad8..3beae5b and 4c22525..a9ffab9; no newer unintegrated commits remained. Ran bob-cli git diff --check and just all; ran bob-mac-capture git diff --check, bash -n Tests/Fixtures/fake-bob, swift build --target CaptureCore, and swift build --target CaptureCoreTests, with only existing bob-cli-w Swift Sendable warnings. No just symvision recipe exists in bob-cli. Marked plan:202608/multi_capture.md status done and validated the plan as a zero-warning epic plan; sase plan show resolves it. Did not close parent epic per launch instruction. Existing follow-ups remain for land-agent triage: bob-cli-v, bob-cli-w, bob-cli-t.4.3 owner-assisted installed-app UI matrix, and bob-cli-t.4.4 plan-link validation drift.

## Dependencies

- **Depends on:** [bob-cli-t.4.3](bob-cli-t.4.3.md) ✓ · ⧖ 2026-08-15
