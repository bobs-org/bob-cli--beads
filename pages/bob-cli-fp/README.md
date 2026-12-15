# Bead: bob-cli-fp — bob-mac-capture macOS Build fails on bob-cli-fb.5 keep-moving code: ViewBuilder for-loop at CapturePanelView.swift:3632 and type-check timeout at NotificationService.swift:854

[Bead Pages](../README.md) / bob-cli-fp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fk.land` · **Size:** small
**Created:** 2026-11-02 00:40:20 EST · **Closed:** 2026-11-05 19:56:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-fg][1] | Docs image refresh waits on green macOS master CI, which this task helps restore |
| related | [bead:bob-cli-fj][2] | Third macOS Build error (eventWarningBanner opaque return) in the same CI runs; both must land for Build to go green |
| related | [bead:bob-cli-fk][3] | Unblocks macOS verification of bob-cli-fk.6 buffer wings, row capsule, and CaptureAgendaDesignTests buffered renders |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fg/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fj/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fk/README.md

<!-- sase:links:end -->

## Description

Found during the bob-cli-fk landing while checking bob-cli-fk.6's proposed follow-up (note #3: macOS targets unverified because the Mac was offline). Not caused by epic bob-cli-fk.

bob-mac-capture master macOS CI ("macOS 26 SwiftPM" → Build) fails on the bob-cli-fk.6 commit 4f35460 (run https://github.com/bobs-org/bob-mac-capture/actions/runs/41392931714) and on the earlier 72daffb (run 41386261558) with the same three compile errors:

1. `Sources/BobMacCapture/CapturePanelView.swift:3632:9: error: closure containing control flow statement cannot be used with result builder 'ViewBuilder'` — a `for relationComplete in success.relationCompletes { guard … else { continue } … }` loop inside a ViewBuilder, added by 90bd9ba (bob-cli-fb.5, "feat(capture): add block presentation and pull-in choices").
2. `Sources/BobMacCapture/NotificationService.swift:854:30: error: the compiler is unable to type-check this expression in reasonable time` — the `keepMovingRows = captures.flatMap { … ?? [] + … ?? [] + relationCompletes.compactMap … }.filter { … }` chain, also added by 90bd9ba (bob-cli-fb.5).
3. `CapturePanelView.swift:4876:18` opaque-return error in eventWarningBanner — already tracked by bob-cli-fj (not part of this task).

Fix 1 and 2: replace the ViewBuilder `for`/`guard continue` with `ForEach` over a pre-filtered array (or move the loop into a helper returning a view), and split the keep-moving `flatMap` into typed intermediate arrays. Linux `just portable-check` cannot see these (BobMacCapture is macOS-only), so verify on macOS CI or the Mac.

Once Build is green (together with bob-cli-fj), confirm on macOS that bob-cli-fk.6's work compiles and passes: CaptureAgendaBufferTests (19 tests passed on Linux), the buffered CaptureAgendaDesignTests renders (760/620, light/dark, high-contrast), and `just typecheck-tests` for the rail wing / row buffer capsule views in CaptureAgendaView.swift. The 4f35460 run reported no CaptureAgendaView.swift errors, so the buffer views likely type-check already.

---

\## CI failure

- **Node:** `macOS 26 SwiftPM / Build / CapturePanelView.swift:3632 + NotificationService.swift:854`

Compile errors, not test outcomes: identical errors at the same lines on two consecutive master runs (41386261558 on 72daffb, 41392931714 on 4f35460); both lines blame to 90bd9ba.

## Notes

[2026-11-02T12:04:23Z · bob-cli-fn.land] Resolution evidence (bob-cli-fn land audit): bob-mac-capture 2884ea2 replaces the previewItem ViewBuilder for/continue loop with ForEach and the slow successor-row chains with typed accessors; master CI run 41435470545 on 2884ea2 passes the Build step. Remaining Test-step failures are tracked by bob-cli-f3 and bob-cli-fu.

[2026-11-06T00:56:22Z · bob-cli-h8.land] The Build step succeeds on bob-mac-capture master run 42123822997 on 3ba25d65 (2026-11-05), checked by the bob-cli-h8 land agent, with no ViewBuilder for-loop error or NotificationService type-check timeout.

## +1 Evidence

> **+1** by `bob-cli-fn.land` · 2026-11-02 04:55:12 EST
> **Observed since:** 2026-11-02 04:44:07 EST
>
> Landing triage of bob-cli-fn.4 note #1: independently checked fn.4 SHA 0f2f46f macOS CI run 41422994551. Build reproduces the same ViewBuilder loop error at CapturePanelView.swift:3639 and type-check timeout at NotificationService.swift:854. List AppKit tests remain unrun. These keep-moving defects predate capture lists. Evidence: https://github.com/bobs-org/bob-mac-capture/actions/runs/41422994551
>
> **References:** file:explicit:40ebc33c0a7f0e88e5d9dbd3

## References

- file:explicit:40ebc33c0a7f0e88e5d9dbd3

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fp: bob-mac-capture macOS Build fails on bob-cli-fb.5 keep-moving code: ViewBuilder for-loop at CapturePanelView.swift:3632 and type-check timeout at NotificationService.swift:854 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-h8.land][1] | Check status of task beads the epic was meant to close | 3 |
| read-by | [agent:research.3b.mus][2] | research top beads needs mac build, ledger, and alert bead details | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
