# Bead: bob-cli-w6.2 — Bob Mac Capture parent picker that never offers or defaults to an inbox

[Bead Pages](../README.md) / [bob-cli-w6](README.md) / bob-cli-w6.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8t.plan.md) · **Assignee:** `bob-cli-w6.2` · **Size:** medium
**Created:** 2026-12-09 09:34:13 EST · **Closed:** 2026-12-09 14:46:06 EST
**Plan:** [202612/require\_ref\_capture\_parent\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)

## Description

mac-picker: replace the auto-opening File under list with a parent picker opened on Return, from either an old bob's queued-default dry run or a new bob's `ref_parent_required` refusal. It hides `is_inbox` rows, never remembers an inbox parent, treats Esc as dismiss-only, splices at bob's `insert_at` offsets for multi-URL drafts, and updates the Mac docs and tests.

## Notes

[2026-12-09T16:50:35Z · bob-cli-w6.2--1] macos-ci-check run 48349853205 cancelled: macos-26 job never got a runner (15m queue, 0 billable ms, empty logs). Workflow conclusion=failure so the gate exited 1. Retrying Scripts/macos-ci-check; no Swift repair.

[2026-12-09T17:10:05Z · bob-cli-w6.2--2] macos-ci-check retry 48354316107 also cancelled: macos-26 job never acquired a hosted runner (~15m queue, runner_name empty, steps=[], billable 0ms, empty logs). Check-run annotation: "The job was not acquired by Runner of type hosted even after multiple attempts" plus macOS arm64 capacity notice. Workflow conclusion=failure so the gate exited 1. Snapshot SHA dfe5764cb6d12cdedca1d624bda81343bfb51b27. Retrying Scripts/macos-ci-check again; no Swift repair.

[2026-12-09T17:10:12Z · bob-cli-w6.2--2] PROPOSED FOLLOW-UP: macos-ci-check evaluate_run maps GitHub hosted-runner acquisition cancel (job conclusion=cancelled, no steps, workflow conclusion=failure, annotation "not acquired by Runner of type hosted") to exit 1. Help text says cancellation is exit 2 (verification could not finish). Two File-under pre-land retries on 2026-12-09 (runs 48349853205 and 48354316107) hit this, so a real Swift failure is indistinguishable from GitHub macos-26 capacity until logs are inspected by hand.

[2026-12-09T17:30:34Z · bob-cli-w6.2--3] macos-ci-check retry 48358530671 also cancelled: macos-26 job never acquired a hosted runner (~15m queue, runner_name empty, steps=[], billable 0ms, empty logs). Check-run annotation: "The job was not acquired by Runner of type hosted even after multiple attempts" plus macOS arm64 capacity notice. Workflow conclusion=failure so the gate exited 1. Snapshot SHA 6f8099a1b48a597aaa2b2466b070f081ecb23ce5. Third consecutive GitHub hosted-runner miss; retrying Scripts/macos-ci-check; no Swift repair.

[2026-12-09T17:50:33Z · bob-cli-w6.2--4] macos-ci-check retry 48362824346 also cancelled: macos-26 job never acquired a hosted runner (~15m queue, runner_name empty, steps=[], billable 0ms, empty logs). Check-run annotation: "The job was not acquired by Runner of type hosted even after multiple attempts" plus macOS arm64 capacity notice. Workflow conclusion=failure so the gate exited 1. Snapshot SHA e1643aa132c91f5ded10b4fe00155906dbf9fd32. Fourth consecutive GitHub hosted-runner miss; retrying Scripts/macos-ci-check; no Swift repair.

[2026-12-09T18:31:13Z · bob-cli-w6.2--5] macos-ci-check run 48366908466 (snapshot be7b923a8d65b9850534b7f6add0a61371e982a8) acquired macos-26 and ran steps. Lint and Build passed. Test failed two CaptureFileUnderPanelTests assertions: testInboxRowsAbsentWithAndWithoutIsInbox expected ["sase","health","gmail_inbox"] but orderedTargets correctly kept bob from defaultTargets (["sase","bob","health","gmail_inbox"]); testSubmitRefusalOpensPickerWithoutPreview expected needsHomeStatus after a write-refusal open, but openRefParentPicker announces picker.contextLine ("example.com/essay"). Production code unchanged. Assertions repaired in CaptureFileUnderPanelTests.swift. Restaging Scripts/macos-ci-check.

[2026-12-09T19:46:06Z · bob-cli-w6.2--7] macos-ci-check SHA 149394f83bf851335ba69ca97af6c79d12224bc0 (run 48381100904) required macOS steps passed: Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall. Prior Athena just portable-check (3258 tests), Mac scratch just typecheck-tests after CaptureFileUnderPanelTests assertion repairs, just docs-check, sase bead epic-symbols bob-cli-w6.2 with no leftovers.

[2026-12-09T20:07:42Z · bob-cli-w6.2--8] Post-push exact-SHA ci.yml run 48390264875 for da24d7626effa03bde620ebb92549e4e2a887c21 cancelled: macos-26 never acquired a hosted runner (~15m queue, runner_name empty, steps=[], billable 0ms, empty logs). Annotation: The job was not acquired by Runner of type hosted even after multiple attempts plus macOS arm64 capacity notice. First master-push miss after green pre-land macos-ci-check 48381100904; sixth consecutive GitHub hosted-runner miss counting the five pre-land snapshots. Retrying watch of the same SHA via gh run rerun; no Swift repair. Phase stays closed.

[2026-12-09T20:55:10Z · bob-cli-w6.2--9] PROPOSED FOLLOW-UP: Add a File-under panel test that Return while live preview is still in flight still opens the parent picker (hold dry-run with FAKE_BOB_CAPTURE_DRY_RUN_DELAY_SECONDS), so the submitAfterLivePreview wait is locked independently of CaptureAliasTipPanelTests.testSubmitBeforeReplyRetiresTipDisplay.

[2026-12-09T20:57:19Z · bob-cli-w6.2--9] Post-push exact-SHA ci.yml run 48390264875 attempt 2 (job 148625480452, runner GitHub Actions 1000010277) failed Test: CaptureAliasTipPanelTests.testSubmitBeforeReplyRetiresTipDisplay XCTAssertTrue at line 275. Lint and Build passed; 6151 tests, 1 failure. File-under submitAfterLivePreview waits for an in-flight live preview so queued-default / ref_parent_required dry-runs can open the picker; the alias-tip test asserted isSubmitting synchronously. Repair retires the alias tip when Return commits to submit and the test awaits submit/inbox. Mac scratch typecheck and Athena portable-check (3258 tests, 0 failures) passed. Staging Scripts/macos-ci-check. Phase stays closed.

[2026-12-09T21:43:44Z · bob-cli-w6.2--a] macos-ci-check run 48403790112 (snapshot 04e092a1319f6c77e317984ea78a892b12158c9b, same tree as 4030655904234a155619c5a8e22e0b1a6c6fb5e4) required macOS steps passed: Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall. Alias-tip repair already on origin/master. Master ci.yml run 48403680148 cancelled: macos-26 never acquired a hosted runner (runner_name empty, steps=[], billable 0ms, annotation "not acquired by Runner of type hosted"). Watching exact-SHA with gh run rerun loop. Phase stays closed.

[2026-12-09T22:24:14Z · bob-cli-w6.2--b] Exact-SHA origin/master ci.yml run 48403680148 for 4030655904234a155619c5a8e22e0b1a6c6fb5e4 (fix(mac-capture): retire alias tip while File-under waits for live preview) succeeded after gh run rerun of the hosted-runner cancel. Job 148692014485 macOS 26 SwiftPM 31m13s on GitHub Actions: Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall all passed. Watch e6cr3esx7khq exited 0. SHA remains an ancestor of origin/master (HEAD now a063192196b761b50f1a1f61c490cf396ea7d7fd). File-under picker plus alias-tip repair are landed and green. Phase stays closed. Parent bob-cli-w6 stays open.

## Dependencies

- **Depends on:** [bob-cli-w6.1](bob-cli-w6.1.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-w6.3](bob-cli-w6.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md) | [bob-cli-w6.2](bob-cli-w6.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@da24d76`](https://github.com/bobs-org/bob-mac-capture/commit/da24d7626effa03bde620ebb92549e4e2a887c21) | feat(mac-capture): File-under parent picker card that never offers inbox | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 14:48:33 EST |
| bob-mac-capture | [`bob-mac-capture@4030655`](https://github.com/bobs-org/bob-mac-capture/commit/4030655904234a155619c5a8e22e0b1a6c6fb5e4) | fix(mac-capture): retire alias tip while File-under waits for live preview | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 15:57:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w6.2--7][1] | Confirm phase status before close after green macos-ci-check | 2 |
| read-by | [agent:bob-cli-w6.2--9][1] | Confirm phase stays done and check proposed follow-up notes before declaring commit | 1 |
| read-by | [agent:bob-cli-w6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.land.md

<!-- sase:referenced-by:end -->
