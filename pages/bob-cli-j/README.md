# Bead: bob-cli-j — Native Bob Mac Capture app

[Bead Pages](../README.md) / bob-cli-j

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.005](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.005.md) · **Assignee:** `bob-cli-j.land`
**Created:** 2026-08-13 20:32:34 EDT · **Closed:** 2026-08-14 08:17:42 EDT
**Plan:** [202608/bob\_mac\_capture.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/bob_mac_capture.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/bob_mac_capture.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/bob_mac_capture.md

<!-- sase:links:end -->

## Description

A signed native macOS 26 menu-bar app in bobs-org/bob-mac-capture replaces the Hammerspoon capture pop-up with a pre-warmed global-hotkey panel that supports multi-line editing, authoritative marker highlighting and completion, exact live preview, lossless failure handling, and reliable inline and system feedback, while bob-cli remains the only implementation of capture grammar and vault mutation.

## Notes

[2026-08-14T12:17:42Z · bob-cli-j.land] VERIFIED (step 1). Read all 7 child beads and every note, then checked the claims against source and commits rather than taking them at face value.

bob-cli (2 epic commits: 8b04200 j.1, f548183 j.2). Confirmed src/native/capture_language.rs is a single shared span-aware grammar consumed by both the bob capture executor and the editor path — no shadow grammar. Exercised the real binaries: capture-parse returns schema_version 1 JSON with correct spans/modes/needs across terminal markers, incomplete states (bare '@', '@route:'), sub-bullet, clipboard '%', and diagnostics; capture-complete returns cursor-aware route candidates with replacement ranges against the live ~/bob vault; capture --dry-run --no-clip and BOB_PRIORITY_ROLL_SEED both exist and behave as the app assumes. just all (fmt + clippy + full test suite) passes green. README documents both commands.

bob-mac-capture (j.3-j.7). Verified the JSON contracts the Swift side depends on against the Rust source field-by-field: CaptureParseResponse, CaptureCompletionResponse/Candidate, CaptureTargetsResponse/CaptureTarget, and CaptureCommandSuccess/Failure all match real bob output, including bob's schema_version-less capture responses. CapturePanelModel routes highlighting, completion, and preview through captureParse/captureComplete/captureLivePreview — the app implements no capture grammar of its own.

chezmoi. Cutover commit 95369559 removed the TaskCapture/WebView block, task_capture.lua, and its spec while preserving the Pomodoro and screenshot runtimes; README documents rollback to 3d841c1e9c6dac9f558709a6ba6ef36082c2c4d4 plus the Control-Shift-Command-O fallback. The remaining task_capture.lua mentions are inside that rollback command and are correct.

RESOLVED FOLLOW-UPS. j.4's capture-targets schema mismatch was fixed in j.5 — CaptureTarget now carries route/name/label/kind/is_default/status/relative_path and schema_version decodes as optional, matching capture_targets.rs. j.3's and j.4's 'run the macOS CI gate' proposals are satisfied: CI exists and runs on every push.

INTEGRATED (step 2). bob-cli had no non-epic commits during the epic beyond the repo-link chore, so nothing there needed rewiring. bob-mac-capture, however, took 8 commits from four separate fix plans after the phase work, and the last of them left master RED — including the epic's own final commit df7df60 (j.7 cutover). Root cause: a3e620b's new settings-presenter test constructs AppDelegate(), whose stored property eagerly built NotificationService(); its default UNUserNotificationCenter.current() raises NSInternalInconsistencyException ('bundleProxyForCurrentProcess is nil') in a process with no app bundle, aborting the whole xctest process with signal 6. The trigger was a non-epic commit, but the fragility was the epic's own AppDelegate/NotificationService design, and the plan's hardening release gate requires green macOS CI from a clean revision. Fixed in f59ab74 by making the property lazy, which preserves j.4's invariant that the delegate and categories are assigned before any authorization request, since every real touch is at or after applicationWillFinishLaunching. macOS CI (swift-format lint, swift build, swift test, bundle, plutil, codesign verify, install/reinstall) is now green at f59ab74. All three repos are clean and pushed.

FOLLOW-UPS RECORDED (step 3). j.1's Pomodoro block-ID wording defect duplicates closed task bob-cli-c; reproduced on a tree containing its close and recorded as +1 --verified-after-close, which reopened it to ready — that close fixed SUB_BULLET_BLOCK_ID_ERROR but missed POMODORO_BLOCK_ID_ERROR, still claiming '_' is legal at capture_language.rs:625 while is_block_id_byte rejects it. j.6's release gate and j.7's target-Mac cutover both need the same person at the same Mac, so they became one sized task, bob-cli-k (medium, ready). j.4's retired agent-hood publication requests became bob-cli-l (small, ready); left unrun rather than declined, because a flagless sase agent sync also publishes and pushes across projects, which is outside a land agent's remit. Nothing was declined.

NOT DONE, deliberately. Every physical-Mac check in the plan's hardening gate remains unrun — no SASE agent on this epic had Mac hardware. That is bob-cli-k, not a silent gap: the app is shipped, installed, and in use (the post-phase crash, settings, and completion fixes came from real usage), but the formal latency, IME, VoiceOver, Spaces, multi-display, and secure-input measurements were never recorded.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-j.1](bob-cli-j.1.md) | Authoritative capture parser endpoint | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [bob-cli-j.2](bob-cli-j.2.md) | Cursor-aware capture completion endpoint | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [bob-cli-j.3](bob-cli-j.3.md) | Signed app foundation and macOS CI | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [bob-cli-j.4](bob-cli-j.4.md) | Capture execution and reliable feedback | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [bob-cli-j.5](bob-cli-j.5.md) | Highlighting, completion, and live preview | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [bob-cli-j.6](bob-cli-j.6.md) | Integrated macOS validation and release hardening | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [bob-cli-j.7](bob-cli-j.7.md) | Hammerspoon cutover and migration cleanup | ✓ closed | small | 2026-08-13 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-j: Native Bob Mac Capture app [closed]"]
    n1["bob-cli-j.1: Authoritative capture parser endpoint [closed]"]
    n2["bob-cli-j.2: Cursor-aware capture completion endpoint [closed]"]
    n3["bob-cli-j.3: Signed app foundation and macOS CI [closed]"]
    n4["bob-cli-j.4: Capture execution and reliable feedback [closed]"]
    n5["bob-cli-j.5: Highlighting, completion, and live preview [closed]"]
    n6["bob-cli-j.6: Integrated macOS validation and release hardening [closed]"]
    n7["bob-cli-j.7: Hammerspoon cutover and migration cleanup [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-j.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.1/README.md) | [bob-cli-j.1](bob-cli-j.1.md) | 1 |
| [bbugyi200.athena.bob-cli-j.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.2/README.md) | [bob-cli-j.2](bob-cli-j.2.md) | 1 |
| [bbugyi200.athena.bob-cli-j.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.3/README.md) | [bob-cli-j.3](bob-cli-j.3.md) | 1 |
| [bbugyi200.athena.bob-cli-j.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.4/README.md) | [bob-cli-j.4](bob-cli-j.4.md) | 1 |
| [bbugyi200.athena.bob-cli-j.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.5/README.md) | [bob-cli-j.5](bob-cli-j.5.md) | 1 |
| [bbugyi200.athena.bob-cli-j.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.6/README.md) | [bob-cli-j.6](bob-cli-j.6.md) | 1 |
| [bbugyi200.athena.bob-cli-j.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j.land/README.md) | [bob-cli-j](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8b04200`](https://github.com/bobs-org/bob-cli/commit/8b0420004ca5ac0a57617c1d131ac04777c5c511) | feat(capture): add capture-parse command and shared capture grammar module | [bob-cli-j.1](bob-cli-j.1.md) | 2026-08-13 21:17:22 EDT |
| bob-mac-capture | [`bob-mac-capture@9030832`](https://github.com/bobs-org/bob-mac-capture/commit/9030832550926893eaebabda513dfa44f493f886) | feat: add macOS capture app foundation | [bob-cli-j.3](bob-cli-j.3.md) | 2026-08-13 21:34:23 EDT |
| bob-cli | [`f548183`](https://github.com/bobs-org/bob-cli/commit/f548183568474812b5e7c28b2f7bc5c0cb092364) | feat(capture): add capture-complete cursor-aware completion command | [bob-cli-j.2](bob-cli-j.2.md) | 2026-08-13 21:42:24 EDT |
| bob-mac-capture | [`bob-mac-capture@792fca6`](https://github.com/bobs-org/bob-mac-capture/commit/792fca695c84fd949a83579bbc105515195b6a0a) | feat: add capture editor intelligence | [bob-cli-j.5](bob-cli-j.5.md) | 2026-08-13 22:01:10 EDT |
| bob-mac-capture | [`bob-mac-capture@fba0ffe`](https://github.com/bobs-org/bob-mac-capture/commit/fba0ffeacf8e4603494dec2d842256581cfc424f) | feat(capture): wire capture submission through bob process with retry and notifications | [bob-cli-j.4](bob-cli-j.4.md) | 2026-08-13 22:25:49 EDT |
| bob-mac-capture | [`bob-mac-capture@88cc781`](https://github.com/bobs-org/bob-mac-capture/commit/88cc7812b7615a958ae9e9cd3f6955d3c84bb5fe) | feat(capture): harden process timeout handling, accessibility, and install script | [bob-cli-j.6](bob-cli-j.6.md) | 2026-08-13 22:59:38 EDT |
| bob-mac-capture | [`bob-mac-capture@f59ab74`](https://github.com/bobs-org/bob-mac-capture/commit/f59ab74ef5d87cf35b1df910d6d3e360bb4ebb13) | fix: build the notification service lazily | [bob-cli-j](README.md) | 2026-08-14 08:14:08 EDT |
