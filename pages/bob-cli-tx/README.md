# Bead: bob-cli-tx — Intention-card malformed-metadata recovery fails its native Properties assertion on the pre-editor baseline

[Bead Pages](../README.md) / bob-cli-tx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md) · **Size:** large
**Created:** 2026-12-03 14:46:27 EST

## Description

Proposed by bob-cli-s9.15.1.8.1.5.2 note #3, supported by note #1: current 751dc496 and unchanged retry both 81 pass / 4 fail; baseline 52934af1 yields 82/3 then 81/4, with the same persistent display-failure-restores-and-recovers failure. The phase reports native Properties visible on recovery; exact failing assertion and ownership state must be retained on reproduction. Later double-equals cases were not executed, so they are not independently proven product defects. Current source e8ec152d: scripts/obsidian-intention-card-e2e.cjs:830-847 mutates intentions to invalid metadata, checks native fail-open, restores bytes, and checks owned rows/title slot. Blame b1a655af/eed318e0 predates this editor epic; no active epic has a demonstrated causal tie. Use documented runner, executable freshly built BOB_BIN and short TMPDIR; isolate failure and preserve fail-open plus recovery ownership semantics. Do not weaken the assertion to pass. Root cause unlocalized: large. Lander audited source and phase evidence without claiming a fresh CDP reproduction.

---

\## CI failure

- **Node:** `scripts/obsidian-intention-card-e2e.cjs::display-failure-restores-and-recovers`

The recovery node fails in both current runs and both baseline runs; variation in aggregate counts reflects a separate timing result, not a passing recovery node.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tx: Intention-card malformed-metadata recovery fails its native Properties assertion on the pre-editor baseline [ready]"]
```
