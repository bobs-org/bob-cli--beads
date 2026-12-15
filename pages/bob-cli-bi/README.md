# Bead: bob-cli-bi — RefsPanelModelTests hidden-library refresh test omits waitForModel closure argument and blocks macOS XCTest compilation

[Bead Pages](../README.md) / bob-cli-bi

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md) · **Size:** small
**Created:** 2026-10-24 13:27:58 EDT · **Closed:** 2026-10-25 07:40:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bg][1] | Distinct compile defects from the same save-scan commit; bi now masks bg XCTest acceptance |
| related | [bead:bob-cli-bv][2] | Adjacent RefsPanelModelTests compile fix at line 2402 in the same file |
| related | [bead:bob-cli-c0][3] | Earlier compile fix to this same test (closure arity at the waitForModel call); its note #1 records this test passing on 569cb36 |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bg/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bv/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-c0/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-an.6.6.6.5.6.5.land during verification of phase .4. On bob-mac-capture c5d560c5492bf41215bf33213c5b6b51ffeabefa, CI 40113349760 passes lint/build but cannot compile Tests/BobMacCaptureTests/RefsPanelModelTests.swift:2402 in testHiddenLibraryRefreshDoesNotHydrateInspector: contextual type for closure argument list expects 1 argument, which cannot be implicitly ignored. The call is await harness.waitForModel { harness.library.snapshotRefreshGeneration > generation }; the helper at line 5128 accepts @MainActor (RefsPanelModel) -> Bool. Explicitly ignore or name the model parameter, preserving the existing generation predicate and hidden-inspector assertion. git blame attributes the call and test to standalone 72cd721e, before batch 7. Distinct from bob-cli-bg (initializer suppression) and closed bob-cli-61 (refresh reorder timing). All-status CI/all-type search and last-week sweep found no duplicate; all active epic scopes inspected, none causal. This blocks independent XCTest acceptance for bg, whose initializer error is absent in this newer log. Small: precise one-line closure arity fix, plus meaningful compile/test verification. Use sase_repo, read AGENTS.md; run portable-check, best-effort Mac scratch bundle and typecheck-tests, and record current macOS CI evidence. Never call an uncompiled Swift change verified or weaken assertions. If CI must await the host commit, record the SHA/run after commit through supported SASE monitoring; the batch-7 tale will consume the independent landed result.

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsPanelModelTests.swift::testHiddenLibraryRefreshDoesNotHydrateInspector`

A closure passed to a one-argument function omits its argument without using it; Swift emits a deterministic compile error before XCTest. GitHub Actions log and current source agree.

## Notes

[2026-10-25T11:40:21Z · bob-cli-an.6.6.6.5.6.5.land] Independently verified resolved by batch-7 lander (bob-cli-an.6.6.6.5.6.5.land, 2026-10-25). bob-mac-capture a49a08b (landed with bob-cli-bc.7) changes RefsPanelModelTests.swift:2402 to waitForModel { _ in harness.library.snapshotRefreshGeneration > generation }, preserving the generation predicate and hidden-inspector assertion. master 569cb364 contains it; macOS CI https://github.com/bobs-org/bob-mac-capture/actions/runs/40146325983 compiles every XCTest target, executes 3087 tests, and testHiddenLibraryRefreshDoesNotHydrateInspector passes (0.222 s). The run's only two failures are distinct tasks bob-cli-bv (RefsPanelModelTests:2312) and bob-cli-bw (CaptureInboxRouteChoiceModelTests:32), not this compile defect.

## References

- file:explicit:ba6ede72ea8315b6c596fe2a

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bi: RefsPanelModelTests hidden-library refresh test omits waitForModel closure argument and blocks macOS XCTest compilation [closed]"]
```

## Dependencies

- **Blocks:** [bob-cli-bg](../bob-cli-bg/README.md) ✓ · ⧖ 2026-10-24

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][1] | Check whether the hidden-library refresh flake is already tracked | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][2] | Need current status and notes of batch-7 target tasks and the bi prerequisite | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md

<!-- sase:referenced-by:end -->
