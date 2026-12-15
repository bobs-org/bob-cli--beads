# Bead: bob-cli-6h — Notify where each new reading task landed after a Mac highlights scan, via reading-task fields in ref scan JSON

[Bead Pages](../README.md) / bob-cli-6h

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md) · **Size:** large
**Created:** 2026-10-09 22:40:36 EDT

## Description

\## Feature proposal

After the Mac's scheduled `bob highlights scan`, tell Bryan where each new reading task landed ("📖 Reading task created in sase · The Essay Title"), so a research report or captured link visibly arrives in its parent note. Enabler: `bob ref scan -f json` reports nothing about reading-task writes today. The human report prints `📖 N reading tasks created · sase.md (1)`, but `src/native/highlights_ref/scan_json.rs` (envelope from bob-cli-5x, built in parallel with bob-cli-5y) has no reading-task fields, and docs/highlights-ref-sync.md says "JSON output is unchanged". An additive per-note `reading_task: {action: created|updated|adopted, path, block_id}` plus `summary.reading_tasks_created/updated` (schema stays 1) would let Bob Mac Capture's Refs scan lane (Just scanned section, hidden-panel notifications) show it as a thin client. Proposed in plan:202610/ref_tasks_live_with_parent.md closeout step 5 ("a 'reading task created in sase' notification after the Mac scan").


bob-cli-5y's scope ended at writing the task into the parent note; a notification is new UX across bob-cli JSON and Bob Mac Capture's scan lane, and the bob-cli-5y.7/bob-cli-62 landing deliberately kept the scan JSON unchanged.

## Notes

[2026-10-23T20:50:16Z · bob-cli-at.land] From the bob-cli-at landing (bob-cli-at.7 PROPOSED FOLLOW-UP #7): the bob → app channel this needs now exists. Every writing bob ref scan that holds the scan writer lock (cron and Bob Refs ⌘S, human and JSON modes) atomically writes its exact scan JSON envelope to <state>/bob-cli/ref/last-scan.json (XDG_STATE_HOME, else ~/.local/state; 0600) and then posts the Darwin notification org.bobs.bob.ref.scan-finished. Bob Mac Capture already observes it (RefsScanReceiptObserver, RefsScanReceiptReader, RefsPDFUpdates classifier, passive threaded refs-scan notifications). Adding the proposed per-note reading_task fields to the scan envelope would flow to the app through that receipt with no new transport; see docs/highlights-ref-sync.md 'Scan receipt' and bob-mac-capture docs/protocol.md.

[2026-11-17T16:12:34Z · 1dh] 2026-11-17 triage: not built (scan_json.rs has no reading-task fields), but the premise has weakened: since references are ingested at birth, most reading tasks are created by ref create, ref jobs, or gkeep on the creating host, not by the Mac scan. Confirm the scan-time notification is still wanted.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6h: Notify where each new reading task landed after a Mac highlights scan, via reading-task fields in ref scan JSON [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-at.7][2] | check receipt-channel follow-up target | 1 |
| read-by | [agent:bob-cli-at.land][3] | Follow-up #7 from bob-cli-at.7 proposes building on the scan receipt channel | 1 |
| read-by | [agent:research.3b.cld][4] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.56.cld][5] | Check overlap between proposed bob-to-Mac-Capture refresh notification channel and existing scan-notification and AX-decision beads | 1 |
| read-by | [agent:research.56.final][6] | Check whether the bob-to-Mac-app scan receipt channel in the open-PDF design overlaps this bead | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-at.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-at.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.56.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.56.final/README.md

<!-- sase:referenced-by:end -->
