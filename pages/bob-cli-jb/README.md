# Bead: bob-cli-jb — Mac CaptureRelationEqualsAliasTests fast-double-equals test records one capture-rewrite ask instead of two on some CI runs

[Bead Pages](../README.md) / bob-cli-jb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-j6.land--2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j6.land.md) · **Size:** medium
**Created:** 2026-11-09 15:09:28 EST · **Closed:** 2026-11-17 11:06:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hv][1] | Sibling Mac fake-bob rewrite-timing flake under CI load, different test and unconfirmed shared cause |
| related | [bead:bob-cli-j6][2] | Failed in the j6 landing gate on a tree identical to a passing master run; j6.2 does not change the = path |
| related | [bead:bob-cli-jc][3] | Distinct fake-bob timing tests; keep separator completion polling separate from equals request-count cancellation |
| related | [bead:bob-cli-jk][4] | Same Mac capture XCTest timing-under-CI-load class (relation equals alias); seen in the same red restore run 42813392077, different test |
| related | [bead:bob-cli-ko][5] | Same fast-double alias asks.count 1-vs-2 race on the relation-equals node; adopt one consistent fix |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hv/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j6/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jc/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jk/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ko/README.md

<!-- sase:links:end -->

## Description

testFastDoubleEqualsBeforeReplyCollapsesToOne asserts two capture-rewrite asks for the first draft, but the first ask is recorded only if its Task launches fake-bob before the second key's probe cancels it; on a loaded runner it sometimes does not.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureRelationEqualsAliasTests.swift::testFastDoubleEqualsBeforeReplyCollapsesToOne`
- **Repro:** `swift test --filter CaptureRelationEqualsAliasTests (macOS CI full suite, bob-mac-capture)`

Observed by the bob-cli-j6 lander in bob-mac-capture macOS CI (GitHub macOS 26 runner), failing assertion `CaptureRelationEqualsAliasTests.swift:764` `XCTAssertEqual(asks.count, 2)` with `("1") is not equal to ("2")`:

- FAIL: snapshot run 42685512004 (ci/precommit, 2026-11-09T19:39Z), tree identical to master b1a90fa (`git diff` empty), 0.855 s.
- PASS: master run 42684781881 on b1a90fa, the same tree, 4 minutes earlier. Also PASS on 3131414, 2d1c3164, 0eeba70, and 5987de4 (run 42686284282, fully green).
- FAIL: snapshot run 42670088587 (ci/precommit, 2026-11-09T18:00Z, the bob-cli-j6.2 working tree), same assertion, 1.109 s.
- Of the 36 recent runs whose log shows this test, it passed 34 times, including all 29 runs before bob-cli-j6.2's ef5dc4a. The two failures are 2 of the 7 runs carrying that code (small sample; roughly 3% by chance if the rate were constant). j6.2's diff does not change the `=`/`=` path, so no j6 regression was found.

Not reproduced serially (no Mac XCTest off CI).

Likely root cause, from code reading only: the test types `=` then `=` synchronously on the main actor. Key 1's `editorTextDidChange` calls `startCaptureRewrite`, which spawns a Task that runs fake-bob (recording its argv). Key 2's `.typeKeyBeforeEqualsReply` starts `startEqualsProbeRewrite`, which runs `rewriteTask?.cancel()` first. If the runner has not launched the first Task's process before that cancel, the first ask is never recorded, and only the probe's ask remains, giving 1 not 2. Fix by making the assertion robust to that race (for example require at least the probe's ask, and wait on the observable collapse), not by loosening the collapse assertions.

Same family, different tests, no confirmed shared root cause: `CaptureSeparatorToggleTests.testOlderBobMoveAliasReplyLeavesLiteralWithoutOpeningPicker` (line 1220) failed once on 0eeba70 run 42686147592 and passed on b1a90fa and 5987de4, whose Swift sources differ only by a comment; `CaptureSeparatorToggleTests.testUnchangedAliasReplyLeavesPeriodLiteralWithoutOpeningPicker` (line 1118) failed once in snapshot run 42666675195 and passed in later runs.

## Notes

[2026-11-17T16:06:42Z · 1dh] Obsolete: bob-mac-capture 19e4c404 (2026-11-16) replaced the 0.4 s delay with a release-file gate and waits for the first ask before the second key (the bead's own remedy); no master failures since. Sibling race bob-cli-ko (CaptureDotRouteAliasTests) stays open and should copy this fix. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-j9.land` · 2026-11-09 16:23:46 EST
> **Observed since:** 2026-11-09 16:14:41 EST
>
> Proposed by bob-cli-j9.4 note #3. Independently reviewed run 42696688042 job 129430304429: only failure is CaptureRelationEqualsAliasTests.swift:764, testFastDoubleEqualsBeforeReplyCollapsesToOne asks count 1 versus 2; all 15 CaptureAliasTipPanelTests passed, lint/build passed. Run 42686284282 on 5987de4 is fully green. This is the same process-cancellation request-count race already tracked here; no duplicate task.
>
> **References:** file:explicit:1d6d71ab0242c32754b782ca

> **+1** by `bob-cli-jt.land` · 2026-11-10 19:13:29 EST
> **Observed since:** 2026-11-10 19:04:37 EST
>
> Triage of bob-cli-jt.2 note #3: the phase reports testFastDoubleEqualsBeforeReplyCollapsesToOne failing in exact-SHA run 42916862918 and an earlier phase run, while clean-base 42887591461 passed. I reviewed this task and the unchanged equals implementation; this is the same request-count/cancellation race, unrelated to the percent alias. Current completed phase run 42925346886 does not fail that test. This is additional phase-run evidence, not a new local reproduction.
>
> **References:** file:explicit:5d919abc2555b8f911456244

## References

- file:explicit:1d6d71ab0242c32754b782ca
- file:explicit:5d919abc2555b8f911456244

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jb: Mac CaptureRelationEqualsAliasTests fast-double-equals test records one capture-rewrite ask instead of two on some CI runs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-j6.land--2][1] | Verify the flake bead links and status after creation | 1 |
| read-by | [agent:bob-cli-j9.4][2] | Need to confirm the CI failure is an already-tracked intermittent test failure rather than a regression in this phase | 1 |
| read-by | [agent:bob-cli-j9.land--2][3] | Confirm phase/task status, descendants, and notes for bob-cli-j9 closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j9.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j9.land.md

<!-- sase:referenced-by:end -->
