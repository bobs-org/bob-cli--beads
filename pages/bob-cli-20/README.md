# Bead: bob-cli-20 — UX pass on CaptureTogglePresentation spoken/notification copy in the running app

[Bead Pages](../README.md) / bob-cli-20

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1z.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1z.land/README.md) · **Size:** small
**Created:** 2026-09-10 15:52:57 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1z.5][1] | proposing phase; its note records the judgment-call capture copy |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1z/bob-cli-1z.5.md

<!-- sase:links:end -->

## Description

Proposed by epic bob-cli-1z phase bead bob-cli-1z.5 (note #1). CaptureTogglePresentation's chips, addedLinkText, and removedLinksText byte-match bob-cli's print_human_task_toggle_success by spec, but its statusText, voiceOverAnnouncement, notificationTitle, and notificationBody were an implementing agent's judgment call with no spec'd wording. Now that bob-cli-1z.6 renders the live toggle preview end-to-end, review those four strings in the running Bob Mac Capture app (VoiceOver output and notification center) and adjust any copy that reads poorly in practice. The strings live in Sources/CaptureCore/CaptureTogglePresentation.swift with unit tests in CaptureCoreTests, so a wording change is a tightly bounded edit.

---

\## Feature proposal

Confirm and, where needed, improve the spoken and notification copy (statusText, voiceOverAnnouncement, notificationTitle, notificationBody) that Bob Mac Capture produces for a task toggle, by exercising it in the running macOS app.

Epic bob-cli-1z spec'd only the human-output-mirroring strings byte-exactly and left the spoken/notification copy to agent judgment; confirming it reads well requires the running macOS app and the owner's ear, neither of which the epic's Linux-hosted agents had, so the epic closed with the copy implemented and unit-tested but unreviewed in practice.

## Notes

[2026-09-10T19:54:16Z · bob-cli-1z.land] Intended related link could not be recorded because of bob-cli-21 (artifact-link event store rejects all writes): related bead:bob-cli-1z.5 — proposing phase bead; its note #1 records which presentation strings were judgment-call copy.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-20: UX pass on CaptureTogglePresentation spoken/notification copy in the running app [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
