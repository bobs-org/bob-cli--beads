# Bead: bob-cli-5u — Record the decision that Bob Refs is a thin client and opening a reference never mutates the vault

[Bead Pages](../README.md) / bob-cli-5u

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-5s.land` · **Size:** small
**Created:** 2026-10-09 07:54:11 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-51][1] | Adjacent decisions record: bob ref library verbs are read-only; this one covers the Mac Refs panel client |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-51/README.md

<!-- sase:links:end -->

## Description

Proposed by phases bob-cli-5s.1-.9 of epic bob-cli-5s; recorded by bob-cli-5s.land.

---

\## Memory update

- **Path:** `decisions/refs-panel-is-a-thin-client.md`

Add an accepted decisions record, for example `decisions/refs-panel-is-a-thin-client.md`: "Bob Refs is a thin client and opening a reference never mutates the vault". Proposed by every phase of epic bob-cli-5s (bob-cli-5s.1 note #2, .2 #1, .3 #2, .4 #1, .5 #1, .6 #1, .7 #1, .8 #1, .9 #1) because the epic's auto decision `refs_decision_memory = no` (planner default, no human review) skipped it. Recorded by bob-cli-5s.land. Bryan should confirm he wants the record; closing still needs his permission plus `sase memory init`.

Claim: the Bob Refs panel in Bob Mac Capture extends `decisions:mac-capture-is-a-thin-client`. bob owns every reference fact (which references exist, kind, status, Blocked, dates, annotations, Today). The app only filters, ranks, sections, and presents what `bob ref list`, `bob ref show -c`, and `bob plan` return, plus PDF intrinsics read with PDFKit (pages, outline, thumbnail, excerpts), which are file facts. It never parses frontmatter, note bodies, or `reading_state_source`, and never writes the vault. Opening a reference (Highlights, default app, Obsidian, Finder) is a retrieval, not a status gesture: it never changes reading state, task lanes, review state, or any vault file (`decisions:task-lanes-are-sticky`). Open history lives only in the app's Application Support directory.

Evidence: plan `plan:202610/bob_refs_panel.md` ("Ground rules": Thin client, Opening never mutates; decision `refs_decision_memory`); research `research:202610/highlights_quick_open_refs_panel/highlights_quick_open_refs_panel.md`; bob-mac-capture commits e3f918d..2016864 (RefsCore, RefsLibrary, RefsPanelModel open dispatch through NSWorkspace only). Link [[mac-capture-is-a-thin-client]] and [[task-lanes-are-sticky]]. Related but distinct: bob-cli-51 (bob ref library verbs are read-only).

## Notes

[2026-10-09T18:10:15Z · bob-cli-5x.4] Phase bob-cli-5x.4 bookkeeping: if the "Bob Refs is a thin client" record is accepted, its claim must say the app never writes the vault itself, and that ⌘S is an explicit user gesture asking bob to run its own writer (bob ref scan -w, the same scan the 15-minute cron runs) — the app only presents the JSON report bob returns.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5u: Record the decision that Bob Refs is a thin client and opening a reference never mutates the vault [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5x.4][1] | Need thin-client decision record state for scan bookkeeping note | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5x.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
