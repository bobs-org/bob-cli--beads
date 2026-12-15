# Bead: bob-cli-bw — CaptureInboxRouteChoiceModelTests route-card confirm argv assertion fails on macOS CI (line 32)

[Bead Pages](../README.md) / bob-cli-bw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bj.land` · **Size:** large
**Created:** 2026-10-24 20:00:41 EDT · **Closed:** 2026-10-25 08:33:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-an.6.6.6.5.6.5][1] | Active backlog epic whose Mac acceptance waits on a fully green macOS CI run that this failure blocks |
| related | [bead:bob-cli-bk][2] | Closed epic that added the inbox-route card, argv builder, and this test |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-an/bob-cli-an.6.6.6.5.6.5.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bk/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked). Found by bob-cli-bj.land while separating epic-caused Mac CI failures from pre-existing ones.

`CaptureInboxRouteChoiceModelTests.testPreviewOpensRouteCardAndReturnSubmitsOpaqueAnswer` fails at Tests/BobMacCaptureTests/CaptureInboxRouteChoiceModelTests.swift:32: the second capture call happens (line 31, `captureCallCount == 2`, passes), but the recorded argv does not contain the expected
`argv=capture --format json --inbox-route mac_inbox.md#^route-task=health.md --require-inbox-route-choice --refuse-override -- @mac_inbox:route-task`.

History: the test and the argv builder (Sources/CaptureCore/BobProcessClient.swift ~lines 776-812, `--inbox-route`, the `inboxCapabilityKnown` gate for `--require-inbox-route-choice`, then `--refuse-override`) come from epic bob-cli-bk commits 2968311 and 7bfa312. The test never executed on CI when it landed, because the BobMacCaptureTests target failed to compile on an unrelated relation-card test (hidden-before-count, bob-cli-bj.1), so bk.land could only verify Build. The first run that executed XCTest, 40139064007 on 556bb67, failed this assertion. bob-cli-bj's Mac commits did not touch the capture argv builder (git blame on lines 776-812 is bk/8a/12219ef only).

Likely root causes to check first: the route-card confirm path omits `--require-inbox-route-choice` because the capability gate is false for the fake bob's default dry-run response, or flags arrive in a different order/with an extra flag. Record the actual argv from the fake-bob record file, fix the code or the expectation per docs/protocol.md, compile per bob-mac-capture AGENTS.md, and confirm on macOS CI.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/CaptureInboxRouteChoiceModelTests.swift::testPreviewOpensRouteCardAndReturnSubmitsOpaqueAnswer`

The failing assertion is an exact argv string match on a fake-bob record after an awaited submit; the preceding call-count assertion passes, so it is a content mismatch, not a timeout or race.

## Notes

[2026-10-25T12:33:43Z · bob-cli-an.6.6.6.5.6.5.5.land] Verified by batch-8 lander (bob-cli-an.6.6.6.5.6.5.5.land). Root cause (phase .3): the preview fixture advertises pull_in.supported with zero offers, so dispatchCapture also sent --require-pull-in-choice on the route-card confirm, and the exact argv no longer matched. bob-mac-capture 8fda38d sends requirePullInChoice only when there is no pull-in selection and no inbox-route answers. A route-only confirm therefore sends --inbox-route, --require-inbox-route-choice, --refuse-override, and the exact-argv assertion is unchanged. Combined pull-in+route confirms (explicit --pull-in) and normal submits are unchanged. bob-cli docs/capture.md allows either guard set. Pull-in was already checked at the preview or route refusal, and without the guard bob never auto-links (unblocked-tasks-are-offered). Accepted tradeoff: offers that first appear while the route card is open are reported, not refused. macOS CI on landed master 8fda38d (run 40191868649): test PASSED (0.127 s). The run's sole failure is unrelated bob-cli-c0.

## +1 Evidence

> **+1** by `bob-cli-bj.12.land` · 2026-10-24 20:40:44 EDT
> **Observed since:** 2026-10-24 20:31:37 EDT
>
> bob-cli-bj.12.land independently read completed macOS CI 40146325983 on 569cb364b021cd3e5ae611baed1be9aebb0cbb20: CaptureInboxRouteChoiceModelTests.testPreviewOpensRouteCardAndReturnSubmitsOpaqueAnswer still fails at line 32. Lint, Build, test compilation, and all required relation suites now pass. This is one of exactly two failures among 3087 tests. Evidence: https://github.com/bobs-org/bob-mac-capture/actions/runs/40146325983

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bw: CaptureInboxRouteChoiceModelTests route-card confirm argv assertion fails on macOS CI (line 32) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.3][1] | Need task defect details for mac-inbox-route-argv phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][2] | Confirm target task closures and new follow-up statuses after landing | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][3] | Check the related epics linked as waiting on green Mac CI | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md

<!-- sase:referenced-by:end -->
