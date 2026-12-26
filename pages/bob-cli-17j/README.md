# Bead: bob-cli-17j — The Agent Card shows when a run ended in UTC, beside rows in local time

[Bead Pages](../README.md) / bob-cli-17j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-16u.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 04:48:01 EST

## Description

Proposed by `bob-cli-16u.1.10` (note 2) and triaged by the bob-cli-16u.1 land agent. This is in the bob-plugins repository.

Root cause: `agentCardStamp` in `plugins/bob-ledger-tools/src/142n-agent-card-model.js` prints the wall clock that the stamp itself carries. The dispatch host writes `ended_at` in UTC (100 of 117 stamped notes had it so), so the Agent Card says `ended 18:34` for a run that ended at 13:34 in New York, right beside a `Task changes` row in local time.

Fix: convert the instant to the reader's clock, as `agentTaskChangesClock` in `142s-agent-task-changes.js` does, and give it a test with a UTC stamp. bob-cli-139 fixed a different mistake, in how sase-bob wrote `launched_at`.

---

\## Bug

- **Location:** `agentCardStamp in plugins/bob-ledger-tools/src/142n-agent-card-model.js (bob-plugins repo)`

Open the Agent Card of a dispatched run whose agent note has ended_at with a Z or +00:00 offset: it prints the UTC hour.

The end of a run reads four or five hours late.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-17j: The Agent Card shows when a run ended in UTC, beside rows in local time [open]"]
```
