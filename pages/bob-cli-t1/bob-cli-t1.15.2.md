# Bead: bob-cli-t1.15.2 — Make bob-mac-capture master build, finish t1.13's tests, and stop the lane-turn leak

[Bead Pages](../README.md) / [bob-cli-t1.15](bob-cli-t1.15.md) / bob-cli-t1.15.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.land.md) · **Assignee:** `bob-cli-t1.15.2` · **Size:** medium
**Created:** 2026-12-03 03:54:30 EST · **Closed:** 2026-12-03 08:26:11 EST
**Plan:** [202612/capture\_latency\_land\_repairs.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_latency_land_repairs.md)

## Description

mac-repair: in bob-mac-capture, fix the t1.13 build break at CapturePanelModel.swift:13671, audit t1.13 against its plan and add its owed tests. Release the lane turn when a request is cancelled right after it gets its turn (the t1.9 hang), then get exact-SHA macOS CI green.

## Notes

[2026-12-03T09:21:46Z · bob-cli-t1.15.2] PROPOSED FOLLOW-UP: Reduce the known documentation word-budget overruns that keep `just docs-check` red (plugin-apis, validation, configuration, json-outputs, bob-navigation-hotkeys, and vault-format); these pages are outside this Mac repair phase.

[2026-12-03T09:56:10Z · ha.w0--n] DISCOVERED ISSUE: origin 65e97d2a run 47078552780 Lint SUCCESS, Build SUCCESS, Test FAILED compiling CaptureCompletionSnapshotPanelTests.swift (implicit self at :165; CapturePickerPresentation has no member 'rows' at :196/:219/:246). No named XCTest cases executed. The 6e1b0638 missing-return Build error is gone. Recorded from bob-cli-sz.2; do not fix in sz.

[2026-12-03T13:26:11Z · bob-cli-t1.15.2--8] Scratch Mac validation passed: Scripts/bundle.sh --identity - and Scripts/typecheck-tests.sh succeeded. just portable-check passed. Exact-SHA macOS CI passed at snapshot SHA c7c1531adccedd21803ffa96ab6fd98b1a2969a7, GitHub Actions run 47109572222: Set up job, Check out repository, Check scripts, Show toolchain, Lint Swift formatting, Build, Test, Upload render fixtures, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall, Post Check out repository, and Complete job. Conditional test-hang and launch-diagnostics uploads were skipped. Full validation command exited 0.

## Dependencies

- **Blocks:** [bob-cli-t1.15.3](bob-cli-t1.15.3.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.15.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.15.2.md) | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@6e1b063`](https://github.com/bobs-org/bob-mac-capture/commit/6e1b06387e63faaef8be24cfe6478742980880dd) | fix(capture): repair snapshot build and cancelled lane release | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 04:27:45 EST |
| bob-mac-capture | [`bob-mac-capture@65e97d2`](https://github.com/bobs-org/bob-mac-capture/commit/65e97d2a0f1ac716afe315d0fd5fb82ef4881c77) | fix(capture): return cached completion snapshot | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 04:41:36 EST |
| bob-mac-capture | [`bob-mac-capture@73e49c0`](https://github.com/bobs-org/bob-mac-capture/commit/73e49c0a9c62e5eb711b75b413efd06693d838f9) | test(capture): align snapshot tests with picker presentation | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 05:08:56 EST |
| bob-mac-capture | [`bob-mac-capture@6228bd3`](https://github.com/bobs-org/bob-mac-capture/commit/6228bd32c3a985c81c8e7beb6a328d2d8df528a6) | fix(capture): request open-first for incomplete targets | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 06:51:33 EST |
| bob-mac-capture | [`bob-mac-capture@22e0d5e`](https://github.com/bobs-org/bob-mac-capture/commit/22e0d5e2906d88fee84d3d94502e5a8697c7da8b) | test(capture): align open-first assertions with presentation | [bob-cli-t1.15.2](bob-cli-t1.15.2.md) | 2026-12-03 07:40:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.15.2--1][1] | Need the phase scope, design file, and prior work notes before fixing the failed macOS build | 1 |
| read-by | [agent:bob-cli-t1.15.2--3][1] | Inspect the assigned phase scope and status before resolving failed checks | 1 |
| read-by | [agent:bob-cli-t1.15.2--6][1] | Review phase scope and prior validation notes before finishing | 1 |
| read-by | [agent:bob-cli-t1.15.3][2] | Check what mac-repair landed for mac-accept baseline | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.15.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.15.3/README.md

<!-- sase:referenced-by:end -->
