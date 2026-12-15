# Bead: bob-cli-hh — Update Bob Mac Capture for explicit numeric close lists

[Bead Pages](../README.md) / bob-cli-hh

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18o--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.18o.md) · **Size:** medium
**Created:** 2026-11-05 13:49:40 EST

## Description

Update Bob Mac Capture presentation tests, pinned JSON fixtures, and capture-panel help for the approved close-selection behavior. Explain that any numeric list selects the listed Task Links, keep x0~K summary behavior aligned, and present unlisted Event Task links with their clock-based outcomes. Refresh affected source and outcome assertions from bob-cli JSON.

---

\## Bug

- **Location:** `Tests/CaptureCoreTests/CapturePomodoroClosePresentationTests.swift; Tests/Fixtures/pomodoro-close-*.json; docs/capture-panel.md`

Feed the new bob-cli capture-parse and capture --dry-run JSON for x~2 and x0~2 into the Mac close presentation. Existing help says numeric suffixes only narrow scope, and pinned close/source expectations do not cover x~2 as explicit mode while unlisted Event Tasks retain clock outcomes.

Mac Capture can teach the old selection rule or render a close from the new bob-cli contract inaccurately.

## Notes

[2026-11-17T16:13:10Z · 1dh] 2026-11-17 triage: partly fixed; the Mac close hint (CapturePomodoroClosePresentation.swift:762) still says "narrow scope".

## References

- [plan:202611/close\_selection\_explicit\_mode.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/close_selection_explicit_mode.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hh: Update Bob Mac Capture for explicit numeric close lists [open]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hj.land][1] | Judge whether bob-cli-hj.6 macOS footer-contract follow-up duplicates this report | 1 |
| read-by | [agent:research.6i.cdx][2] | Independently verify high-impact task-bead bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
