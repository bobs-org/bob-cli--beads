# Bead: bob-cli-v4 — Mac CaptureCore background-lane completion test expires intermittently on macOS CI

[Bead Pages](../README.md) / bob-cli-v4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ur.land` · **Size:** large
**Created:** 2026-12-06 14:00:41 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-qk][1] | Sibling Mac CaptureCore timing flake under CI load (MeetingNotes waitUntil); a shared timing-hardening approach may apply |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qk/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `bob-mac-capture/Tests/CaptureCoreTests/BobProcessClientTests.swift::testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion`
- **Repro:** `Scripts/macos-ci-check (bob-mac-capture); rerun the Test step on the unchanged SHA`

`CaptureCoreTests.BobProcessClientTests.testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion`
(bob-mac-capture `Tests/CaptureCoreTests/BobProcessClientTests.swift`, added by
bob-cli-t1.9 in bb977022; lane-waiter code reworked by 1210957e and 6e1b0638) fails
intermittently on macOS CI with `boundedValue` reporting `"expired"`, then passes on
an unchanged tree.

Observations (3 independent failures, each on a change that never touched
`BobProcessClient` completion lanes or fake-bob's `capture-complete` note-goto path):

1. bob-cli-tk.2 (2026-12-03): macOS CI attempt 1 failed this test once
   (`boundedValue` expired, 7.165 s) and passed on the unchanged SHA (recorded on
   bob-cli-tk.2 and as a DISCOVERED ISSUE on the now-closed bob-cli-t1.15).
2. bob-cli-tk.2--3 (2026-12-03): push run 47139700828 at 58b5cfd5, attempt 1 failed
   the Test step with this one unexpected failure, rerun passed.
3. bob-cli-ur.land--7 (2026-12-06): `Scripts/macos-ci-check` prelanding run
   47678123398 at snapshot 20d7ef7c failed it with `"expired"`. That snapshot only
   changed record-card tests, record fixtures, and one tolerant `description` decode
   line in `CaptureModels.swift`.

On athena (Linux, Swift 6.0.3) the test passes in isolation on current master plus
the bob-cli-ur test fixes (1/1, serial). Fail rate on macOS CI is roughly one run in
several; it has never reproduced serially on Linux.

Likely area (unconfirmed): the test races a 0.35 s `FAKE_BOB_CAPTURE_COMPLETE_DELAY_SECONDS`
background request against a keystroke request through the lane scheduler; under CI
load the background or keystroke request can expire before `boundedValue`'s budget.
Harden the timing assumptions (or make the expiry deterministic with an injected
clock) without weakening what the test proves: the background lane never kills the
keystroke completion and neither process is SIGTERMed.

## +1 Evidence

> **+1** by `bob-cli-vf.land` · 2026-12-07 08:11:19 EST
> **Observed since:** 2026-12-07 08:05:09 EST
>
> Corroboration from bob-cli-vf.3 notes #5 and #7: Mac run 47815776517 on 5cdf1490 attempt 1 failed testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion after 7.78s (boundedValue expired), while identical-tree snapshot 9263ec46/run 47815973913 passed. Exact-SHA attempt 2 passed this node in 2.529s (failed a separate SnoozeWakeHUD timing node). Current landing source review confirms the completion test was not changed by vf.3; retain this task rather than the phase note suggestion to file a duplicate.

> **+1** by `bob-cli-wc.8.5.land` · 2026-12-10 14:24:38 EST
> **Observed since:** 2026-12-10 12:56:14 EST
>
> Independent recurrence during the bob-cli-wc.8.5 landing gate: Scripts/macos-ci-check snapshot 7f14de40 (base bob-mac-capture 21a9d9b1 + a test-only CaptureRecordPanelTests change that never touches BobProcessClient), run https://github.com/bobs-org/bob-mac-capture/actions/runs/48611118209, failed only CaptureCoreTests.BobProcessClientTests.testBackgroundCompletionLaneDoesNotKillKeystrokeCompletion at BobProcessClientTests.swift:26 with caught error "expired" (6281 tests, 1 failure). The identical tree passed every required step on rerun run 48620740592 (snapshot 6b313e2e). Impact: one extra ~35-minute gate cycle for an unrelated landing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v4: Mac CaptureCore background-lane completion test expires intermittently on macOS CI [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.land][1] | Confirm the new flake task's status and links | 1 |
| read-by | [agent:bob-cli-wc.8.5.land][2] | Need the candidate report and existing +1 reporters | 2 |
| read-by | [agent:bob-cli-xr.land][3] | Is the Mac background-lane flake related to slow CI runners | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.land/README.md

<!-- sase:referenced-by:end -->
