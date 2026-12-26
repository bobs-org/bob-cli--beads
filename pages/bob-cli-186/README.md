# Bead: bob-cli-186 — Chapters cabinet says stale during every normal recheck of a book

[Bead Pages](../README.md) / bob-cli-186

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-17p.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 15:29:36 EST

## Description

Proposed by bob-cli-17p.1.2 (note #2), confirmed in the code by the bob-cli-17p.1 land
agent at bob-plugins b7a3d8d1. The epic did not cause it. It fixed the same blinking for
the area, project, notebook, album and bank reports; the reference library is a separate
service that it did not cover.

Root cause: `refLibraryDetailScheduleRefresh` sets `entry.stale` as soon as a book, its
project or its task note changes, before anything has failed. The Chapters cabinet paints
`stale` from that flag (`241ti`, `241tk`), so the cue shows during every normal recheck
and goes away when the answer arrives.

Fix: give the detail state the same display flag as the other reports (`outdated`: a row
is on screen and the last read failed, see `reportDisplayState` in `240x`), and paint the
cue from that. Keep `stale` for code that decides whether to read again.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/241ak-plugin-ref-library-report.js (refLibraryDetailScheduleRefresh), 241ti-plugin-cabinet-chapters-model.js, 241tk-plugin-cabinet-chapters.js`

Open a book project note with its Chapters cabinet, then edit the project note. The cabinet says stale until bob ref show answers, although nothing failed. Found by reading the code; not run in a real Obsidian.

A correct chapter list looks out of date for a moment after each edit.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-186: Chapters cabinet says stale during every normal recheck of a book [open]"]
```
