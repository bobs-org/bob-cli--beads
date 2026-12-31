# Bead: bob-cli-1bf — Send keep-moving (⏭) link marks from a batched successor pass in bob walks for the capture panel agenda

[Bead Pages](../README.md) / bob-cli-1bf

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.land/README.md) · **Size:** large
**Created:** 2026-12-30 22:30:46 EST

## Description

Proposed by `bob-cli-1ax.1.8` (Note #1) as requested by `plan:202612/capture_panel_task_marks.md` (`planning_marks` item 3).

`tests/fixtures/task_link_marks/catalog.json` classifies `keep_moving` (order 80, Obsidian's `⏭` mark from `271g-plugin-keep-moving-marks.js` / `271h-plugin-keep-moving-marks-reading.js`) as `"draw": "later"` on `agenda` ("It needs the successor planner for each link.") and `"draw": "no"` on `previews` and `pickers`.

Benchmark evidence from `bob-cli-1ax.1.8--1` (Apollo, 2026-12-30, installed `bob` `6a5b0d2`, static copy of the 9,946-note real vault):
- Running `plan_successors` once inside a dry-run close (`bob capture --dry-run "!note:id"`, 5 tasks × 4 runs) measured p50 1,479 ms / p95 2,752 ms (including vault scan + close), vs p50 62 ms / p95 174 ms for a plain dry-run capture on a busy host (~1.4 s added per close).
- Running the per-close successor planner separately for each link in today's ledger is therefore far too expensive. Instead, compute `keep_moving` in one shared pass over `bob walks`'s existing single vault `Snapshot` (alongside `unblocked` and `frees` in `link_marks`), verify parity against `bob-plugins` (`271g-plugin-keep-moving-marks.js`), update `catalog.json` (`agenda.draw: "drawn", "from": "walks"`), and render `keep_moving` on Bob Mac Capture agenda rows through the existing `WalkAttentionSnapshot.link_marks` merge.

---

\## Feature proposal

Compute Obsidian's `keep_moving` (`⏭`) daily Task Link mark in one batched successor-planning pass over `bob walks`'s existing vault snapshot, emit it in `bob walks -f json` `link_marks` (order 80), verify parity with `bob-ledger-tools`, and merge it onto Bob Mac Capture agenda rows.

`plan:202612/capture_panel_task_marks.md` and `tests/fixtures/task_link_marks/catalog.json` explicitly deferred `keep_moving` (`agenda: "later"`) because the current `plan_successors` engine runs per closed task (~1.4 s on the 9,946-note vault) rather than as a single batched pass over a pre-scanned `Snapshot`.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bf: Send keep-moving (⏭) link marks from a batched successor pass in bob walks for the capture panel agenda [open]"]
```
