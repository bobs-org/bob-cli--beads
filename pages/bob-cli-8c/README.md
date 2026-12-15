# Bead: bob-cli-8c — Record the decision that Bob Mac Capture uses Accessibility only to read and select Highlights tabs

[Bead Pages](../README.md) / bob-cli-8c

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-84.land` · **Size:** small
**Created:** 2026-10-16 08:42:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-84][1] | Epic whose phases proposed this decision record; decision_record=no deferred it |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-84/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/mac-capture-accessibility-is-highlights-tabs-only.md`

Every bob-cli-84 phase proposed this as a PROPOSED FOLLOW-UP note: .1 #1, .2 #2, .3 #1,
.4 #1, .5 #1, and .6 #1. It was deferred because epic bob-cli-84's auto decision
(planner default, no human review) was `decision_record = no`. Bryan must explicitly
approve before any memory edit.

Add one strand to the `decisions` web in bob-cli, for example
`sase/memory/decisions/mac-capture-accessibility-is-highlights-tabs-only.md`. Title it
"Bob Mac Capture Uses Accessibility Only To Read And Select Highlights Tabs" and follow
the web descriptor's record format:

- **Applies to.** Bob Mac Capture's Bob Refs Tabs filter.
- **Claim.** Bob Mac Capture reads Highlights' UI through Accessibility only, inside one
  reader type (`Sources/BobMacCapture/Refs/AXHighlightsTabsReader.swift`), plus the
  `AccessibilityTrust` helper for trust checks.
  - It reads only window and tab attributes.
  - It performs only `AXPress` on a tab button and `AXRaise` on its window.
  - It never edits documents, cycles tabs, uses Screen Recording, Apple Events,
    `lsof`/`libproc`, or private API.
  - It never persists tab names.
  - It never prompts at launch; the permission is requested lazily from the in-panel
    card.
- **Why.** Highlights exposes no API for its open tabs, and `lsof`/`libproc` see no
  PDFs (research E2/E3). Accessibility is the only public source of truth.
- **Cost.** The app needs an Accessibility grant, which ad-hoc builds lose on every
  reinstall. The stable "Bob Mac Capture Local" signing identity mitigates this.
- **Reopens when.** Highlights ships a scripting or URL API for tabs, or Tabs needs a
  capability beyond read and select.

Evidence:

- `research:202610/highlights_tab_switcher/highlights_tab_switcher.md` (explicit ref
  `file:explicit:9ba3692a69678bff4d21e72b`);
- `plan:202610/highlights_tabs_switcher.md`;
- bob-mac-capture commits 1cd958e (signing), 94a4e58 (tabs core), a4009a4 (model),
  1b7ead4 (views), and 1e2a9bd (entry and reader), plus the bob-cli-84 landing commit.

Then run `sase memory init` and commit the bob-cli memory change.

---

\## Memory update

- **Path:** `decisions/mac-capture-accessibility-is-highlights-tabs-only.md`

Add a decisions strand recording that Bob Mac Capture uses Accessibility only inside AXHighlightsTabsReader to read Highlights window/tab attributes and AXPress/AXRaise a tab, never cycling tabs, editing documents, using Screen Recording/Apple Events/private API, or persisting tab names (see description).

## Notes

[2026-11-17T16:11:03Z · 1dh] 2026-11-17 triage (re-scope): the record must also cover the close/restore and guarded-quit behaviour added by 211c699.

## +1 Evidence

> **+1** by `bob-cli-8l.land` · 2026-10-16 15:50:47 EDT
> **Observed since:** 2026-10-16 15:41:57 EDT
>
> Landing corroboration for PROPOSED FOLLOW-UP from bob-cli-8l.2 note #1. Independent source audit at bob-mac-capture 7ee2499 confirms 211c699 expanded AXHighlightsTabsReader to AXPress on tab/window close buttons, a bounded select-close-restore fallback, and NSRunningApplication.terminate() only after a fresh zero-document snapshot. The pending decision-record title, claim, no-cycling qualification, and reopening condition must cover closing/restoring and guarded quit, not read/select only. The original epic explicitly routes this expansion here; canonical memory remains subject to this task's existing approval requirement. Evidence: file:explicit:639045a6614971c0076beb44.
>
> **References:** file:explicit:639045a6614971c0076beb44

## References

- file:explicit:639045a6614971c0076beb44

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8c: Record the decision that Bob Mac Capture uses Accessibility only to read and select Highlights tabs [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.56.cld][2] | Check overlap between proposed bob-to-Mac-Capture refresh notification channel and existing scan-notification and AX-decision beads | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.56.cld/README.md

<!-- sase:referenced-by:end -->
