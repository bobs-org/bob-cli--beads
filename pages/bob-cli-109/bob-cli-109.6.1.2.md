# Bead: bob-cli-109.6.1.2 — Build the Took card and its keyboard interaction

[Bead Pages](../README.md) / [bob-cli-109.6.1](bob-cli-109.6.1.md) / bob-cli-109.6.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.md) · **Assignee:** `bob-cli-109.6.1.2` · **Size:** medium
**Created:** 2026-12-17 10:05:49 EST
**Plan:** [202612/mac\_took\_step.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_took_step.md)

## Description

card: implement the standalone selection state, key mapping, raw editor, accessible card and reusable ribbon with fixture and interaction tests. Run the shared Swift and exact-SHA gates.

## Notes

[2026-12-17T16:27:19Z · bob-cli-109.6.1.2] Athena CaptureTook* 45/45 green; Mac scratch bundle + typecheck-tests PASS (BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, RefsCoreTests). epic-symbols clean. Starting Scripts/macos-ci-check before close.

[2026-12-17T16:49:24Z · bob-cli-109.6.1.2--1] macos-ci-check run 50101346625 (snapshot d707d97d) failed: GitHub hosted macOS runner was not acquired — job cancelled with empty logs and no Lint/Build/Test steps. Fast-forwarded onto origin/master 04bcfa73 (submission landed). Retrying Scripts/macos-ci-check; 9 Took card files remain uncommitted.

[2026-12-17T17:11:22Z · bob-cli-109.6.1.2--2] macos-ci-check retry 50106033231 (snapshot 09f8edd2) failed the same way: hosted macos-26 runner not acquired, job cancelled with empty logs, required Lint/Build/Test/Bundle/plist/launch/install steps never ran. Annotation: 'The job was not acquired by Runner of type hosted even after multiple attempts'. Took files still uncommitted on 04bcfa73. Retrying Scripts/macos-ci-check again.

[2026-12-17T17:35:00Z · bob-cli-109.6.1.2--3] macos-ci-check retry 50111110209 (snapshot d13d0111) failed the same way: hosted macos-26 runner not acquired, job cancelled with empty logs, required Lint/Build/Test/Bundle/plist/launch/install steps never ran. Annotation: 'The job was not acquired by Runner of type hosted even after multiple attempts'. Concurrent run 50110835712 (snapshot 96fe765a) is a different tree: it acquired a runner and failed Build in CapturePanelModel.swift (later-phase live-model WIP); our 9 Took card files are still uncommitted on 04bcfa73 with CapturePanelModel unchanged. Retrying Scripts/macos-ci-check again.

[2026-12-17T17:58:02Z · bob-cli-109.6.1.2--4] macos-ci-check retry 50116052104 (snapshot faade208) failed the same way: hosted macos-26 runner not acquired, job cancelled with empty logs, required Lint/Build/Test/Bundle/plist/launch/install steps never ran. Annotation: 'The job was not acquired by Runner of type hosted even after multiple attempts'. Fast-forwarded onto origin/master 441d8812 (install-build fix from another phase; CapturePanelModel still untouched by this phase). Nine Took card files remain uncommitted. Concurrent snapshot 50116457807 acquired a runner then cancelled during Build on a different tree. Master run 50119161365 (441d8812) had acquired a runner and was in Build, so the next retry waits for that job to release capacity before Scripts/macos-ci-check.

[2026-12-17T18:37:15Z · bob-cli-109.6.1.2--5] macos-ci-check retry 50124302643 (snapshot ab4c4ce8) failed the same way: hosted macos-26 runner not acquired, job cancelled with empty logs, required Lint/Build/Test/Bundle/plist/launch/install steps never ran. Annotation: 'The job was not acquired by Runner of type hosted even after multiple attempts'. Nine Took card files remain uncommitted on origin/master 441d8812; CapturePanelModel still untouched by this phase. Concurrent snapshot 50124713876 (SHA 820d6100) is a different tree (CapturePanelModel + Took submission WIP, likely bob-cli-109.6.1.4); it acquired a runner, passed Lint and Build, and was in Test, so the next retry waits for that job to release capacity before Scripts/macos-ci-check. Master run 50119161365 (441d8812) acquired a runner, passed Lint and Build, then failed Test on that other-phase tree — do not treat as this phase's failure.

[2026-12-17T19:20:29Z · bob-cli-109.6.1.2--6] macos-ci-check retry 50129965349 (snapshot cb31d1fda658b3a2b49601cbcafc3e5d2db7efc9) acquired a hosted macos-26 runner. Lint Swift formatting and Build passed. Test failed after 6534 tests / 6 assertions. All CaptureTook* suites on this snapshot passed (CardDesign, KeyMapper, RibbonLayout, Selection, plus already-landed Submission/Took). Required later steps (Bundle, plist/signature, launch smoke, install/reinstall) were skipped because Test failed.

Failed tests are hosted CapturePanelModel/Controller cases from f9e0fe51, not the nine Took card files:
- CaptureHashAliasTests.testItemStartBackslashPreservesSeparatedTitleSuffix: waitUntil timeout; draft stayed "\ stranded" instead of "# stranded" (fake-bob fixture capture-rewrite-backslash-alias-item-start-separated-suffix.json exists).
- CaptureTypeExpansionHostedTests.testSeparatedSuffixBackspaceRestoresParkedMarkerCaret: after peeling the lead, second Backspace produced "# stranded" caret 1 instead of "#f stranded" caret 2.

This phase did not edit CapturePanelModel. Nine Took card files remain staged on origin/master 441d8812. Not retrying the same tree: both failures look deterministic. Bead stays in_progress until macos-ci-check is green.

PROPOSED FOLLOW-UP: separated-suffix hosted tests fail on hosted macos-26 — CaptureHashAliasTests.testItemStartBackslashPreservesSeparatedTitleSuffix never applies Bob's `\ stranded` → `# stranded` rewrite; CaptureTypeExpansionHostedTests.testSeparatedSuffixBackspaceRestoresParkedMarkerCaret peels `#fix stranded` to `# stranded` instead of `#f stranded`. Live in CapturePanelModel/CapturePanelController from f9e0fe51; card phase must not edit them. Evidence: https://github.com/bobs-org/bob-mac-capture/actions/runs/50129965349 SHA cb31d1fd. Blocks landing the standalone Took card until master Test is green.

## Dependencies

- **Depends on:** [bob-cli-109.6.1.1](bob-cli-109.6.1.1.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-109.6.1.4](bob-cli-109.6.1.4.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.6.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.2.md) | [bob-cli-109.6.1.2](bob-cli-109.6.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@db82e77`](https://github.com/bobs-org/bob-mac-capture/commit/db82e77f51d650649d56f4fcc48df2781b7390f9) | feat(capture): add standalone Took card and keyboard interaction | [bob-cli-109.6.1.2](bob-cli-109.6.1.2.md) | 2026-12-17 14:22:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.6.1.2--6][1] | Inspect phase state after macos-ci-check Test failure on snapshot cb31d1fd | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.2.md

<!-- sase:referenced-by:end -->
