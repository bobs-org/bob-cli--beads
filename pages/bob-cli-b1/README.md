# Bead: bob-cli-b1 — Refuse dirty ref-scan targets per PDF instead of failing the whole scan

[Bead Pages](../README.md) / bob-cli-b1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-at.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-at.land/README.md) · **Size:** large
**Created:** 2026-10-23 16:48:34 EDT · **Closed:** 2026-10-27 11:00:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-at][1] | Follow-up proposed by bob-cli-at.7; builds on the coordinated marker-write executor, hold vocabulary, and decisions:open-pdf-writes-are-coordinated |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-at/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Make `bob ref scan`'s dirty-target refusal per-PDF instead of scan-wide. Today
`ensure_safe_to_write` (`src/native/highlights_ref/guard.rs`) collects the write paths
of every plan, runs one `git status`, and if any touched path is dirty (and not allowed
by `dirty_entry_allowed_for_plans`) fails the whole scan with `dirty_targets` before any
PDF is written. On the Mac, Highlights autosaves annotations into `lib/**.pdf` inside the
vault, so a single PDF you are annotating that also needs a marker write can refuse the
entire 15-minute cron scan (and Bob Refs ⌘S) until vault-sync commits it.

Proposal: refuse only the PDFs whose own targets are dirty, report them per PDF (a
failure or a hold-like row in human and JSON output and the scan receipt), and let the
rest of the scan proceed. Decide whether an autosaved-but-otherwise-clean PDF should be
a hold (`retrying next scan`) rather than a failure, which would fit the hold vocabulary
added in `marker_write.rs`.

Proposed by bob-cli-at.7 (PROPOSED FOLLOW-UP #5); filed by the bob-cli-at land agent.


The bob-cli-at plan listed "The dirty_targets policy" under Out of scope; it is
pre-existing scan-wide behavior the coordinated-write work did not change.

## Notes

[2026-10-27T15:00:58Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land] Resolved by batch-17 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.4 (dirty_pdf=hold). bob-cli af3a8fd4 (feat(highlights-ref)!) replaces the scan-wide ensure_safe_to_write refusal for writing full scans with scan_dirty_preflight: one porcelain=v1 -z git status before any PDF executes, per-owner dirty_entry_allowed_for_plan checks, rename sources included, and each dirty plan reported as a whole-PDF dirty_targets hold ('dirty vault targets: ... · retrying next scan') in human output, JSON held[], and the scan receipt, while clean PDFs continue. No dirty target is written and no bypass was added. All-held scans exit 0 (documented in docs/highlights-ref-sync.md); targeted ref sync keeps its refusal. bob-mac-capture f8a258f decodes the dirty_targets hold as a footer clause, with no failure banner or notification. Lander re-indented f8a258f's lines to the pinned format in e6296bc (whitespace-only). CI: bob-cli af3a8fd4 run 40514140736 green on ubuntu+macOS; bob-mac-capture f8a258f run 40514430994 and e6296bc run 40523881793 green through install.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b1: Refuse dirty ref-scan targets per PDF instead of failing the whole scan [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][1] | Batch-17 lander: need target task status and notes before closing it | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][2] | Lander: rank successor batch-17 candidates | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][3] | Batch-12 candidate ranking (security/content-loss tier) | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md

<!-- sase:referenced-by:end -->
