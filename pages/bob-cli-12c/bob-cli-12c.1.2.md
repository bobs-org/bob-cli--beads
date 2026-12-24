# Bead: bob-cli-12c.1.2 — Open Go To with Ctrl-F over the untouched draft

[Bead Pages](../README.md) / [bob-cli-12c.1](bob-cli-12c.1.md) / bob-cli-12c.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12c](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.md) · **Assignee:** `bob-cli-12c.1.2` · **Size:** medium
**Created:** 2026-12-21 22:15:48 EST · **Closed:** 2026-12-23 06:58:10 EST
**Plan:** [202612/ctrl\_f\_go\_to.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ctrl_f_go_to.md)

## Description

mac-ctrl-f: In bob-mac-capture, make Ctrl-F open Go To Tasks over any draft and toggle Tasks and Notes, using `--goto`. Remove the slash-token entry, swap, and peel paths.

## Notes

[2026-12-22T08:18:02Z · bob-cli-12c.1.2--2] PROPOSED FOLLOW-UP (flaky test, not caused here): bob-mac-capture CaptureCoreTests.CaptureCopyTextSequenceTests/testNewCopySequenceCancelsTheOlderSequence failed 2 of 40 runs on Linux, and once in a full core run, with source and test identical to upstream 9b1d49c8. It waits a fixed 8 Task.yield() calls, so under load the last write ("new first") can land after the assertion. Fix: wait for writes.count == 3 instead of counting yields.

[2026-12-22T14:27:27Z · bob-cli-12c.1.2--5] PROPOSED FOLLOW-UP (macos-ci-check, not caused here): when the shared GitHub API quota (5,000 calls an hour) runs out, the gate stops with "gh is not authenticated for this repository" and exit 2. It then cannot cancel its own queued run, which stays in the macOS runner queue. Run 51052317445 lost a gate this way after both test shards had passed. Cause: AUTH_MARKERS contains "http 403", and classify checks it before the transient markers. Fix: treat a 403 whose text says "API rate limit exceeded" as transient and wait for the reset time. The script is kept byte-identical in bob-cli and bob-mac-capture.

[2026-12-22T18:15:59Z · bob-cli-12c.1.2--6] PROPOSED FOLLOW-UP (two flaky tests, not caused here): in bob-mac-capture, two BobMacCaptureTests fail on a loaded Mac at the same rate with and without the Control-F change. Both builds ran side by side for 70 seconds on 2026-12-22, on base 5165cc58, at a load average of about 20.
(1) SaseMachineHostedTests/testAgentTagChainsIntoTheMenuAsSeparateUndoSteps failed 13 of 81 runs with the change and 16 of 78 without it, always at line 139: the completion list is still set after the undo. Likely cause: the test sleeps a fixed 300 ms, which can end before the new analysis replaces the old list. Fix: wait until completionResponse is nil.
(2) CaptureAliasTipPanelTests/testExplicitNullCountsIneligibleWithoutDisablingTheTipLane failed 12 of 90 runs with the change and 12 of 84 without it, at lines 441, 446 and 447. Cause: it waits only for "not in flight", which is also true before the request starts. Fix: wait for the rewrite count first, as testOldBobDisablesTheTipLane just above it does.

[2026-12-22T21:10:12Z · bob-cli-12c.1.2--7] More evidence for note #2 (quota loss in macos-ci-check): it happened again on 2026-12-22 at 20:54 UTC. Gate run 51133915929 had already passed test (2/2) when the quota ran out, so the gate exited 2 and could not cancel its run. At 21:06 UTC six other CI runs were still queued or running in bob-mac-capture although their ci/precommit branch was already deleted: 51159960634, 51158107342, 51156028769, 51154823441, 51134173412, 51131356395. At least some were lost the same way; each holds up to three places in the macOS runner queue. This agent cancelled only its own run.

[2026-12-23T01:25:10Z · bob-cli-12c.1.2--8] Notes #2 and #4 (quota loss in macos-ci-check) need no follow-up: upstream ce274e64 (bob-cli-13b.2) fixed it. The Control-F change is now merged onto ce274e64. The gate of run 51171056728 ended at its own 4-hour limit on 2026-12-23 01:11 UTC after test (2/2) had passed; package and test (1/2) never got a Mac in two attempts, and nothing failed.

[2026-12-23T03:49:01Z · bob-cli-12c.1.2--9] The macOS gate passed for the first time on this change: run 51218545770 (snapshot e7156a16, merged onto ce274e64) was green in test (1/2), test (2/2), package and check, after one rerun for a missed Mac. Upstream then gained 800664b4, faa671f2 and 562830e3, which share docs/keyboard.md, CapturePanelController.swift and BobMacCaptureTests.swift with this change. They merged cleanly with identical changed lines. The Ctrl-J fix only changes what is inserted; while Go To is open, Ctrl-J still moves to the next row. On the merged tree 3,806 Linux core tests (2 skipped), format, scripts, docs and 1,264 app tests on the Mac (7 expected image-rendering skips) had no failures. The gate is running again on the merged tree.

[2026-12-23T07:14:25Z · bob-cli-12c.1.2--a] The macOS gate passed again: run 51241756615 (snapshot c367c777, merged onto 562830e3) was green in macos and scripts. Upstream then gained six commits, 1f8ff799 to 300d4f81, that share 16 files with this change. The merge had two small text conflicts: the draft-candidates condition in the closed-task fetch of CapturePanelModel.swift, and two table rows in docs/protocol.md. Both sides were kept, and the changed lines of this change came out identical. 35aa318b adds an agent TODO card with its own keys. The router handles that card before Control-F, so Go To cannot open over it; testRouterLeavesControlFNativeInOtherPickersCardsAndPrompts now covers it and the email-close card. On the merged tree 3,859 Linux core tests (2 skipped), format, scripts, docs and 1,300 app tests on the Mac (9 expected image-rendering skips) had no failures. Because the merge had conflicts and upstream changed key routing, the gate is running again on the merged tree.

[2026-12-23T10:03:22Z · bob-cli-12c.1.2--b] The macOS gate passed on the merged tree: run 51274361308 (snapshot e9797f4a, base 300d4f81) was green in macos and scripts. Upstream then gained three commits. bd57442b (Ctrl-A and Ctrl-E wrap around the draft) and 16adfdce (client and state for saving snippets) share docs/keyboard.md, CapturePanelController.swift and BobMacCaptureTests.swift with this change; 9bd9fdb9 (the gate reuses rebased checks) shares no file. All three merged without conflicts, the changed lines of this change are identical, and none touches Go To code or key routing. On the tree with the first two, 3,910 Linux core tests (2 skipped), format, scripts, docs and 1,320 app tests on the Mac (9 expected image-rendering skips) had no failures. On the tree with all three, the script tests passed and Scripts/macos-ci-check exited 0: it proved that a conflict-free rebase of the green snapshot gives exactly these files. The combined files have not run on macOS CI yet, so the change is being landed and the landed commit's own macOS run is being watched. This bead stays open until that run is green.

[2026-12-23T11:58:10Z · bob-cli-12c.1.2--d] Landed and verified. bob-mac-capture commit 1171adc6222c13975729d528862e41978ddf0558 ("feat(capture)!: open Go To with Control-F over the untouched draft") is on origin/master, and its own macOS run is green in macos and scripts on that exact SHA: https://github.com/bobs-org/bob-mac-capture/actions/runs/51304997820 (attempt 3). Build, test (1/2), test (2/2), Swift format lint, bundle, signature, launch smoke test and reinstall all passed. In attempts 1 and 2 GitHub never found a Mac for the macos job, so no step ran and nothing failed. This was the first macOS CI run of the combined files. Before landing, gate run 51274361308 was green on base 300d4f81; note 8 has the other checks: 3,910 Linux core tests, 1,320 app tests on the Mac, format, scripts and docs. sase bead epic-symbols lists nothing for this phase. Still open as proposed follow-ups: the flaky tests in notes 1 and 3. Note 2 needs none (fixed upstream, see note 5).

## Dependencies

- **Depends on:** [bob-cli-12c.1.1](bob-cli-12c.1.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-12c.1.3](bob-cli-12c.1.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-12c.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.1.2.md) | [bob-cli-12c.1.2](bob-cli-12c.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@1171adc`](https://github.com/bobs-org/bob-mac-capture/commit/1171adc6222c13975729d528862e41978ddf0558) | feat(capture)!: open Go To with Control-F over the untouched draft | [bob-cli-12c.1.2](bob-cli-12c.1.2.md) | 2026-12-23 05:04:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-12c.1.2--b][1] | Confirm the note was stored | 2 |
| read-by | [agent:bob-cli-13b.4--1][2] | Check whether its flaky alias-tip note covers the test that failed on Intel | 1 |
| read-by | [agent:bob-cli-13b.land][3] | Attribute precommit counts, stops and landed waits for the approved bob-cli-13b comparison | 1 |
| read-by | [agent:bob-cli-13m.1.land][4] | See prior mentions of the flaky copy-sequence test | 1 |
| read-by | [agent:research.bob-cli-13a.cdx][5] | Determine reasons for repeated Mac checks and the sampling window | 1 |
| read-by | [agent:research.bob-cli-13a.cld][6] | Reconstruct Mac CI waits for bob-cli-13a | 2 |
| read-by | [agent:research.bob-cli-13a.gem][7] | Investigate macOS CI waiting times for bob-cli-13a | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13b.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cdx/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
