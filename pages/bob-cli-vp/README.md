# Bead: bob-cli-vp — Path-gate card-host, catalog, and note-ready-heading editor providers before they scan the document

[Bead Pages](../README.md) / bob-cli-vp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.land.md) · **Size:** medium
**Created:** 2026-12-07 10:52:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-vq][1] | Both change the expanded editor CPU ceilings in scripts/test-editor-update-cpu-performance.cjs; whichever lands second recalibrates on top of the first |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vq/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bob-cli-s9.19.7.5 (note #2, PROPOSED FOLLOW-UP), triaged by the bob-cli-s9.19.7 land agent.

\## What is wrong

Repo: bob-plugins (linked), plugin bob-ledger-tools. The editor CPU gate's new coverage guard (cb36bb34, `scripts/test-editor-update-cpu-performance.cjs`) put the expanded workload on the production `onload()`. That brought the property-card host, catalog, and note-ready-heading editor providers into the timed gate. On a daily-note keystroke, cursor move, or scroll, several of these providers read or scan the whole document even though they paint nothing on a daily note. A per-provider probe by bob-cli-s9.19.7.5 put `createNotebookCatalogExtension` at about 1.1 ms/op. The Track Card already shows the cheaper pattern: `setupTrackCardUx` (249zg) returns early by note species and path before reading the document.

\## Proposed change

1. Measure each provider's per-op cost on the gate's daily fixture.
2. Give each provider that cannot paint on the current note an early return keyed by note species or path, before any full-text read: card hosts (Home, Notebook, Ref, Root, Track via the shared 240c/240d host), catalogs (areas, projects, notebooks, albums, records), and the note-ready heading.
3. Keep rendered output byte-identical on notes they do paint (decisions:cabinets-absorb-catalogs-at-render-time).
4. Re-run the expanded gate, record before and after medians in docs/develop/editor-performance.md, and lower the expanded ceilings only through the documented recalibration protocol (max accepted run-best x1.25 over athena and apollo).

Verify with `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-editor-update-cpu-performance.cjs`, `npm test`, and `npm run validate`, then `bob plugins sync`.

---

\## Feature proposal

Return early by note species or path in the property-card host, catalog, and note-ready-heading editor providers before any full-text read, then recalibrate the expanded editor CPU ceilings.

The bob-cli-s9.19.7 editor-gate phase only had to measure these providers and fail on unmeasured ones. Optimizing pre-existing providers is new perf work it was not scoped for.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vp: Path-gate card-host, catalog, and note-ready-heading editor providers before they scan the document [ready]"]
```
