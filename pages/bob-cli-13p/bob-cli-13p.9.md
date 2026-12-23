# Bead: bob-cli-13p.9 — Ask before Mac Capture arms a task with TODOs

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.9` · **Size:** medium
**Created:** 2026-12-22 16:25:57 EST · **Closed:** 2026-12-23 02:07:38 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

mac: show bob's agent_todo report as a preview banner and a confirm card, and resubmit once with its digest.

## Notes

[2026-12-23T04:35:01Z · bob-cli-13p.9] Mac Capture work is done in the bob-mac-capture checkout and not landed yet; next steps are Scripts/macos-ci-check, commit, Scripts/macos-ci-check --landed, then close. Verified so far: 3808 portable tests pass on athena; the app bundle builds and all test targets typecheck on the Mac; just docs-check and just check-scripts pass. A throwaway probe on the Mac ran the 9 new panel tests plus the Took, clip and well-surface suites (39 pass) and drove the panel model against the Mac's real bob 0fb85ee on a scratch vault: banner, card, cancel, a TODO changed under the card, Y, and email-close plus TODOs in one write. Edit-to-settled-preview on the Mac, 8 balanced rounds of 40 edits per case, debug builds, base vs changed: median p95 22.3 vs 23.1 ms (plain task), 26.2 vs 25.0 (arm, no TODO), 25.1 vs 26.2 (arm, asks); budget 150 ms. Scripts/capture-perf-report itself found no spans in the last 12 h, so there is no in-app before/after from it. Also changed: the email-close card now keeps successor picks, inbox answers and the clipboard guard when it resubmits; before, only a Took close kept them. User docs moved to a new page, docs/agent-todos.md, because capture-previews.md and protocol.md are at the docs word cap.

[2026-12-23T04:35:22Z · bob-cli-13p.9] PROPOSED FOLLOW-UP: The Mac email-close card ignores Y and q while Caps Lock is on — mailCloseCommand in Sources/BobMacCapture/CaptureKeyCommandRouter.swift compares modifiers without removing .capsLock. Found by reading the code, not reproduced; the new TODO card handles it.

[2026-12-23T06:02:34Z · bob-cli-13p.9--1] Scripts/macos-ci-check passed on the pre-merge files (Actions run 51248664049, macos and scripts jobs green). Then merged upstream 1f8ff799 and 7ea8cb49 by hand: only conflict was CapturePanelWellSurfaceTests.swift, which upstream deleted, so the TODO card outline check moved to CapturePanelWellHairlineTests.swift. On the merged files: 3829 portable tests pass (athena), bundle.sh and typecheck-tests pass (Mac), docs-check passes with BOB_BIN set to the installed bob, check-scripts passes. The merged files have not been through macOS XCTest yet; Scripts/macos-ci-check --landed covers that.

[2026-12-23T07:07:38Z · bob-cli-13p.9--2] Landed as bob-mac-capture 35aa318b on origin/master. Scripts/macos-ci-check --landed is green on that exact SHA (Actions run 51262110328): the macos job passed Build, both XCTest shards, formatting, bundle, signature, launch smoke test and install/reinstall, and the scripts job passed. This run covers the merged files that note 3 said had not been through macOS XCTest. Earlier checks: 3829 portable tests, docs-check and check-scripts passed before the last two upstream commits (f271eb54, 790c7073) were pulled in; the panel model was driven against a real bob on a scratch vault (note 1). Not done: nobody has clicked through the card in the installed app. Note 2's Caps Lock follow-up is still open.

## Dependencies

- **Blocks:** [bob-cli-13p.11](bob-cli-13p.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13p.2](bob-cli-13p.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13p.9.md) | [bob-cli-13p.9](bob-cli-13p.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@35aa318`](https://github.com/bobs-org/bob-mac-capture/commit/35aa318b2c53bfbea8f9ff767dcc75a771c1fca5) | feat(capture): ask before arming a task that has TODOs | [bob-cli-13p.9](bob-cli-13p.9.md) | 2026-12-23 01:04:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.9--1][2] | Confirm status and notes before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13p.9.md

<!-- sase:referenced-by:end -->
