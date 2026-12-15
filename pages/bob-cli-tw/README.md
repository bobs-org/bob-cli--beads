# Bead: bob-cli-tw — Record-card real-Obsidian runner times out at demoted embed entry on the pre-editor baseline

[Bead Pages](../README.md) / bob-cli-tw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md) · **Size:** large
**Created:** 2026-12-03 14:46:20 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ms.8][1] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |
| related | [bead:bob-cli-td][2] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ms/bob-cli-ms.8.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-td/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-s9.15.1.8.1.5.2 note #2, supported by its note #1: full runner on clean 751dc496 and its unchanged retry both return 82 pass / 46 fail. Baseline 52934af1 with the same validated bob 0.6.0 executable returns the identical 82/46. Root timeout: Timed out waiting for demoted embed record card; 45 downstream checks never execute. This is a deterministic runner failure, not proof that every downstream check is broken. Lander inspected current e8ec152d scripts/obsidian-record-card-e2e.cjs:1339-1356; the assertion came from b8b7baf4 (closed o6.4.1.2 title-slot work), not the editor epic. Related td is a different, intermittent title-block runner assertion. Active ms/ms.8 concern earlier record proof and writer lock defects; no causal tie to this later title-slot assertion was established. Diagnose renderer versus fixture/readiness, preserve embed demotion and title-ownership assertions, obtain a valid full runner verdict with executable BOB_BIN resolved via cargo metadata and short TMPDIR. Keep baseline and current Bob identical. Root cause is unlocalized, so size large. This lander audited source and attributed phase evidence; it did not rerun the hours-long CDP sweep.

---

\## CI failure

- **Node:** `scripts/obsidian-record-card-e2e.cjs::embed-card-is-demoted-and-does-not-own-title`

Phase .2 reports the same root timeout and 82/46 outcome on current, unchanged retry, and pre-editor baseline.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tw: Record-card real-Obsidian runner times out at demoted embed entry on the pre-editor baseline [ready]"]
```
