# Bead: bob-cli-ov — record-walk e2e startup opens a file before any workspace leaf exists

[Bead Pages](../README.md) / bob-cli-ov

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-oj.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.5.1.land.md) · **Size:** small
**Created:** 2026-11-21 16:11:12 EST

## Description

Proposed by bob-cli-oj.5.1.4 (note #3, PROPOSED FOLLOW-UP) and triaged by the bob-cli-oj.5.1 land agent. Not caused by the group-rail epic.

One run of `scripts/obsidian-record-walk-e2e.cjs` failed before any case ran, with `TypeError: Cannot read properties of null (reading 'openFile')` in `openNote` (obsidian-record-walk-e2e.cjs:61, via walker-footer `CdpClient.evaluate`). No active leaf existed yet when the first `openFile` ran. The same tree passed on rerun; 3 of 4 runs passed.

Fix: wait for layout-ready and a markdown leaf (or create one with `workspace.getLeaf(true)`) before the first `openFile`.

---

\## Flake report

- **Test:** `scripts/obsidian-record-walk-e2e.cjs::openNote`
- **Repro:** `xvfb-run -a node scripts/obsidian-record-walk-e2e.cjs`

1 failure in 4 runs on the same group-rail tree (startup TypeError: null.openFile at obsidian-record-walk-e2e.cjs:61); the other 3 runs passed every case.

## Notes

[2026-12-02T22:44:02Z · bob-cli-s9.15.1.8.1.land] Related startup evidence from bob-cli-s9.15.1.8.1.2 note #2: record-walk reported CDP-fetch failure in mirror environment, Promise-collected on baseline with fixed environment, then passed on current fixed environment. This is not proven to share null.openFile root cause, and the note does not establish fail/pass on an unchanged tree and environment. No +1 or new flake filed; retain as an adjacent diagnostic clue if it recurs.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ov: record-walk e2e startup opens a file before any workspace leaf exists [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
