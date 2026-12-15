# Bead: bob-cli-qk — MeetingNotes out-of-order preview order flakes under full portable-check

[Bead Pages](../README.md) / bob-cli-qk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-q5.7.1.land--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.7.1.land.md) · **Size:** large
**Created:** 2026-11-26 11:27:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-v4][1] | Sibling Mac CaptureCore timing flake under CI load (MeetingNotes waitUntil); a shared timing-hardening approach may apply |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v4/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `Tests/CaptureCoreTests/MeetingNotesSessionTests.swift::MeetingNotesSessionTests.testOutOfOrderPreviewCannotReplaceNewEventSelection`
- **Repro:** `just portable-check` (full suite)

Full `just portable-check` on bob-mac-capture master 46c5202b failed one test out of 2846 (1 skipped): MeetingNotesSessionTests.testOutOfOrderPreviewCannotReplaceNewEventSelection, with XCTAssertEqual order mismatch at Tests/CaptureCoreTests/MeetingNotesSessionTests.swift:135 — got [new, old], expected [old, new]. Immediate isolated rerun `swift test --filter MeetingNotesSessionTests.testOutOfOrderPreviewCannotReplaceNewEventSelection` on the unchanged tree passed. All CaptureSnoozeWakePolicyTests, SnoozeWakeSchedulerTests, and BobProcessClientTests snooze cases passed in both runs. Untouched by finish_mac_snoozed_agenda (no MeetingNotes source changes in 46c5202b).

---

\## Flake report

- **Test:** `Tests/CaptureCoreTests/MeetingNotesSessionTests.swift::MeetingNotesSessionTests.testOutOfOrderPreviewCannotReplaceNewEventSelection`
- **Repro:** `just portable-check`

Fail/pass observations: 1 failure in 1 full portable-check run (2846 tests, 1 skipped, 1 failure); 0 failures on immediate isolated rerun of the single test on the same tree. Fail rate so far 1/2 runs of this test (full-suite context fails, serial single-test passes). Serial vs parallel: full suite runs the whole package in parallel; single-test rerun was serial and passed. Failure looks like an async out-of-order preview ordering race, not a deterministic regression.

## +1 Evidence

> **+1** by `bob-cli-q5.8.1.6.5.1.1--9` · 2026-11-27 16:21:55 EST
> **Observed since:** 2026-11-27 16:17:37 EST
>
> Reproduced on bob-mac-capture master CI run 46067478956 attempt 1 (exact SHA bbdb79e67537fa570c58876d4e6ed21e5a495557, macOS 26 SwiftPM, 2026-11-27 21:12 UTC): the only failure in 5552 tests (1 skipped) was Tests/CaptureCoreTests/MeetingNotesSessionTests.swift:135 -[CaptureCoreTests.MeetingNotesSessionTests testOutOfOrderPreviewCannotReplaceNewEventSelection] XCTAssertEqual failed: [new#^event, old#^event] is not equal to [old#^event, new#^event] (0.472 s). The same tree passed every step on Scripts/macos-ci-check run 46064440157; commit bbdb79e6 touches only SnoozeWakePresenceSource and SettingsWindowControllerTests, no MeetingNotes code. Failed job rerun as attempt 2.

> **+1** by `bob-cli-q5.9.1.land` · 2026-11-28 09:49:12 EST
> **Observed since:** 2026-11-28 09:29:43 EST
>
> Independent report relayed by bob-cli-q5.9.1.land from bob-cli-q5.8.1.6.4 note #1 and bob-cli-q5.8.1.6.2 note #1 (2026-11-26/27, bob-mac-capture portable suite). A second MeetingNotesSessionTests ordering test, testLateListCannotReplaceNewerChooserGeneration, failed only in the full parallel portable suite (2923 tests) and passed on isolated rerun on both trees. Same async generation/ordering race family as testOutOfOrderPreviewCannotReplaceNewEventSelection. Note for the worker: bob-mac-capture 6c545f23 (bob-cli-rb.4, 'test(meetings): ignore preview request order in out-of-order selection') since changed the out-of-order selection test. Check whether that settles the preview-order case and whether the chooser-generation case still needs the same treatment.

> **+1** by `bob-cli-ur.land` · 2026-12-06 09:12:31 EST
> **Observed since:** 2026-12-06 08:41:43 EST
>
> Relayed by the bob-cli-ur land agent from bob-cli-ur.4 note #1 (2026-12-06): MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration failed 2 of 5 Linux reruns on an identical binary and on bob-mac-capture macOS CI runs 47647729882 and 47653804399, with the same waitUntil-timeout signature. The record-card change shares no code path with MeetingNotes. Suggested remediation: harden or quarantine the 0.2 s / 250 ms timing assumptions.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qk: MeetingNotes out-of-order preview order flakes under full portable-check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q5.9.1.land][1] | Check qk notes on 6c545f23 fix | 2 |
| read-by | [agent:bob-cli-r7.land][2] | Candidate duplicate for snooze mutation vectors failure | 1 |
| read-by | [agent:bob-cli-ur.land][3] | Possible duplicate of ur.4 MeetingNotesSessionTests flake follow-up | 3 |
| read-by | [agent:bob-cli-xr.land][4] | Candidate duplicate for a bob-cli-xr proposed follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.9.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.land/README.md

<!-- sase:referenced-by:end -->
