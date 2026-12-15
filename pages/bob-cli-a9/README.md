# Bead: bob-cli-a9 — Render Bob-provided short start tokens in the Mac Capture agenda

[Bead Pages](../README.md) / bob-cli-a9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-a7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-a7.land.md) · **Size:** medium
**Created:** 2026-10-20 17:33:27 EDT · **Closed:** 2026-11-17 11:07:57 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9n][1] | Adjacent agenda wire and presentation surfaces; derived unnamed homes remain display-only |
| related | [bead:bob-cli-a7][2] | Explicit Mac agenda hint follow-up from a7.3 note #1 |
| related | [bead:bob-cli-bb][3] | Both touch how Bob spells a reused Pomodoro start/name token; a fix here should keep the short start tokens consistent |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9n/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a7/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bb/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-a7.3 note #1; independently verified by bob-cli-a7.land on bob-cli a0ac8451 and bob-mac-capture 785508c. Add an optional start_token to selectable named capture-pomodoros agenda entries, composed exclusively by capture_language::named_start_token. CaptureCore should decode it and render it in the Later accessory, falling back to =#slug with older Bob. Update CaptureAgendaView.headerTimeView styling to recognize the rendered start hint, and the empty-state copy to teach =NAME without implementing the eligibility predicate in Swift. Current concrete sources: src/native/capture_pomodoros.rs::CapturePomodorosOutputEntry has no start_token; Sources/CaptureCore/CaptureAgendaPresentation.swift:671 builds =#\(slug), line 311 says =#NAME starts one; Sources/BobMacCapture/CaptureAgendaView.swift:818 styles hasPrefix("=#"). Cover ordinary letter names, digit-led/close-like names retaining #, unavailable/nonselectable entries, and older-Bob fallback. Preserve Bob Mac Capture as a thin client. Use just check in bob-cli, portable-check plus the applicable macOS compile checks from the linked repo AGENTS.md; no just check-full. This is bounded wire/presentation work, size medium.

The approved plan plan:202610/bare_pomodoro_names.md explicitly requires this Mac hint change to be proposed as a separate follow-up. Existing =# hints remain valid, so it is a presentation extension rather than a regression or missing a7 capture grammar. The derived-home feature bob-cli-9n concerns unnamed labels, not start-token spelling; no semantic duplicate was found in all-status searches or the one-week task sweep.

## Notes

[2026-11-17T16:07:57Z · 1dh] Obsolete: bob-cli 18c16f3d/01cb7b5c (epic bob-cli-ha) emit start_token via capture_language::named_start_token (src/native/capture_pomodoros.rs:487); bob-mac-capture 11dcba76 renders it with the =#slug fallback (CaptureAgendaPresentation.swift:836). Verified during 2026-11-17 bead triage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-a9: Render Bob-provided short start tokens in the Mac Capture agenda [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
