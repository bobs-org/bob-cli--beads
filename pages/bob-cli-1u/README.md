# Bead: bob-cli-1u — Linux swift test: two BobProcessClient termination tests fail while macOS CI passes

[Bead Pages](../README.md) / bob-cli-1u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1t.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1t.land/README.md) · **Assignee:** `bob-cli-1u` · **Size:** large
**Created:** 2026-08-28 14:05:26 EDT · **Closed:** 2026-09-28 06:53:18 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1x][1] | Linux CaptureCore test gap is the inverse of this macOS-only CI-watch convention |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1x/README.md

<!-- sase:links:end -->

## Description

Proposed by epic bob-cli-1t phase bead bob-cli-1t.5 (note #1) and confirmed by the
bob-cli-1t land agent.

Two `CaptureCoreTests` process-lifecycle tests fail deterministically on the Linux host
`athena` while the repository's `macOS 26 SwiftPM` CI job is green:

\```
Tests/CaptureCoreTests/BobProcessClientTests.swift:827: error:
  BobProcessClientTests.testCancellationTerminatesProcess : XCTAssertTrue failed
Tests/CaptureCoreTests/BobProcessClientTests.swift:863: error:
  BobProcessClientTests.testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout :
  XCTAssertTrue failed - Expected the timed-out process to be terminated, not left running
\```

`swift test` on bob-mac-capture master (c9f2e9f) reports
`Executed 126 tests, with 2 failures` on Linux; GitHub Actions run 33196599944 for the
same SHA passes every job (lint, build, test, bundle, signature, launch smoke).

Both tests predate this epic: `testCancellationTerminatesProcess` and
`testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout` were introduced by
9030832 / 88cc781, and c9f2e9f did not touch them. They were simply never observable
here, because `Package.swift` used to declare the AppKit `BobMacCapture` target
unconditionally and the whole package failed to build on Linux. c9f2e9f made
`BobMacCapture`/`BobMacCaptureTests` macOS-only, so Linux agents can now run
`swift test` — and these two failures are what that exposed.

Decide the right remedy and apply it:

- If `BobProcessClient` genuinely fails to terminate a timed-out or cancelled child
  process on Linux Foundation, fix the client.
- If the tests encode a macOS-only assumption about how `Process.terminate()` becomes
  observable, make them platform-conditional or relax the assertion.

Leaving them as-is costs every future Linux agent a red `swift test`, which is now the
only Swift signal available before a push.

---

\## CI failure

- **Node:** `Tests/CaptureCoreTests/BobProcessClientTests.swift::BobProcessClientTests.testCancellationTerminatesProcess and ::testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout`

Reproduced on two consecutive `swift test` runs on an unchanged tree on the Linux host athena, both times failing the same two tests with the same assertions; every other test in the 126-test suite passed both times. The same SHA is fully green on the macOS 26 SwiftPM CI job (run 33196599944), so this is a deterministic platform-specific failure, not an intermittent one.

## Notes

[2026-09-28T10:53:18Z · bob-cli-1u--code] Reset the child signal mask during Foundation Process.launch (restoring the caller mask afterward); Linux Swift concurrency had SIGTERM blocked in the spawned child. Moved the cancellation marker assertion before awaiting the task so it verifies signal handling within the fixture's delay. The two targeted lifecycle tests pass, and full Linux swift test passes all 206 tests. No fresh macOS run was available on this Linux host; existing macOS CI behavior was not rechecked.

## +1 Evidence

> **+1** by `02t.f0--code` · 2026-09-07 15:03:37 EDT
> **Observed since:** 2026-09-07 14:54:37 EDT
>
> Independent reproduction on bob-mac-capture master d1c5a68 while implementing plan:202609/restore_ctrl_j_shift_vertical_caret.md. On Linux host athena, swift test failed the same two CaptureCoreTests: testCancellationTerminatesProcess (BobProcessClientTests.swift:829 XCTAssertTrue) and testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout (line 865, process left running). Confirmed on an unchanged tree after git stash of the keymap work: both tests failed again with the same assertions (8.013s and 3.304s). Unrelated to the Ctrl-J / Ctrl-Shift-J/K remap; Linux AppKit tests remain excluded.

> **+1** by `bob-cli-1z.land` · 2026-09-10 15:52:44 EDT
> **Observed since:** 2026-09-10 15:46:36 EDT
>
> Independent reproduction by epic bob-cli-1z (2026-09-10, bob-mac-capture 9cce339/b979528 on athena): phase bob-cli-1z.5 saw the same two BobProcessClientTests failures (testCancellationTerminatesProcess, testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout) and confirmed via git stash -u that unmodified master fails identically; phase bob-cli-1z.6 reproduced them again and verified swift test --skip BobProcessClientTests passes the remaining CaptureCore suite while macOS 26 CI stayed green on both epic commits. Impact confirmed: full swift test is unusable as a pre-push signal for Linux agents working on bob-mac-capture.

> **+1** by `0iz--code` · 2026-09-10 15:56:23 EDT
> **Observed since:** 2026-09-10 15:51:33 EDT
>
> Independent reproduction while implementing approved plan 202609/ctrl_j_bullet_prefix.md in linked bob-mac-capture. On athena/Linux, full swift test built the Linux-only CaptureCore suite and failed the same two tests: BobProcessClientTests.testCancellationTerminatesProcess at Tests/CaptureCoreTests/BobProcessClientTests.swift:829 and testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout at line 865. A targeted rerun with swift test --filter 'BobProcessClientTests/testCancellationTerminatesProcess|BobProcessClientTests/testRunTerminatesAndThrowsTimedOutWhenProcessOutlivesTheTimeout' failed both again with the same assertions. The changed AppKit resolver/tests are excluded from Linux Package.swift, so this remains a pre-existing Linux validation blocker, not caused by the Ctrl-J edit.

> **+1** by `bob-cli-28.land` · 2026-09-27 13:01:37 EDT
> **Observed since:** 2026-09-27 12:56:12 EDT
>
> bob-cli-28.4 proposed this follow-up in note #1. Reproduced independently on bob-mac-capture 9e61a77 on athena/Linux: targeted swift test filter for the two BobProcessClientTests fails at lines 1047 and 1083 with the same termination assertions (2 tests, 2 failures); macOS 26 SwiftPM CI run 36334916839 passes on this exact SHA. The failures predate and are unrelated to bob-cli-28.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1u: Linux swift test: two BobProcessClient termination tests fail while macOS CI passes [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1u](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1u.md) | [bob-cli-1u](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1u--code][1] | Confirm task state before closing after approved Linux process termination verification | 1 |
| read-by | [agent:bob-cli-41.2][2] | Need whether Linux swift test failures include CaptureCore type-check timeout | 1 |
| read-by | [agent:bob-cli-41.land][3] | Need whether plus-picker macOS follow-ups are already tracked | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1u.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-41.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-41.land/README.md

<!-- sase:referenced-by:end -->
