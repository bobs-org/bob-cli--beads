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

## Dependencies

- **Depends on:** [bob-cli-w6.1](bob-cli-w6.1.md) ✓ · ⧖ 2026-12-09
- **Blocks:** [bob-cli-w6.3](bob-cli-w6.3.md) ◐ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md) | [bob-cli-w6.2](bob-cli-w6.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@da24d76`](https://github.com/bobs-org/bob-mac-capture/commit/da24d7626effa03bde620ebb92549e4e2a887c21) | feat(mac-capture): File-under parent picker card that never offers inbox | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 14:48:33 EST |
