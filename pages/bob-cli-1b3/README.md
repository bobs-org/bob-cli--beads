# Bead: bob-cli-1b3 — Filtering a full Closed list in Mac Capture takes 50 to 149 ms per key against a 16 ms budget

[Bead Pages](../README.md) / bob-cli-1b3

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md) · **Size:** medium
**Created:** 2026-12-30 17:13:35 EST

## Description

Proposed by `bob-cli-1aq.1.3` (note #2), with similar numbers from `bob-cli-1ax.1.7` (note #2); triaged by the `bob-cli-1aq.1` land agent, who did not measure it again.

On the Mac (release build, real replies, p95 per key) `((` Closed with 6,566 rows took 50 to 72 ms, and a dependency reply with history (7,315 rows) took 65 to 149 ms. Both were slower before that phase (68 to 222 and 122 to 200 ms), so this is not a regression.

The phase found that most of the time goes to building a full row, with its spoken label, for every match. Build rows only for what the list draws. The count path added in bob-mac-capture 84acdfee (`closedMatchCount`) already skips row building and stays under 10 ms on 6,595 rows, which supports that reading. Keep the order, `orderedRowIDs`, selection, VoiceOver text and highlights unchanged.

---

\## Bug

- **Location:** `bob-mac-capture Sources/CaptureCore/WikilinkTaskPickerPresentation.swift and DependencyPickerPresentation.swift`

Open ((, press Command-X for Closed (about 6,600 rows), then type a word such as implementation. Or time the picker index filter over that recorded reply in a release build.

Typing in Closed history lags on every key, and the lag grows with the archive.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1b3: Filtering a full Closed list in Mac Capture takes 50 to 149 ms per key against a 16 ms budget [open]"]
```
