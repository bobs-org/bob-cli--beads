# Bead: bob-cli-yw — Decide whether capture ref-job and Keep-link reading-task births carry the capture minute

[Bead Pages](../README.md) / bob-cli-yw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** small
**Created:** 2026-12-15 09:07:17 EST

## Description

Proposed by bob-cli-y6.9.1.3 (PROPOSED FOLLOW-UP note #2), recorded as bob-cli-y6 DISCOVERED ISSUE #5, triaged by the bob-cli-y6 land agent.

---

\## Feature proposal

Decide (Bryan) whether reading tasks born by a capture ref job (`highlights_ref::ingest_url` called from the capture job worker, `ingest.rs` `apply_intake`, which passes `SyncOptions.birth_minute = None`) and by Google Keep links carry the capture minute as `[created_at::]`. Today they stay date-only (docs/task-instants.md Rollout: ambiguous writer -> date-only), while a queued ref's fallback task_line IS stamped with the capture draft minute (b779151f), so a failed job writes a minute and a successful one does not. The job file records the capture instant (`created_at`), so threading it is feasible if the reading task's `created` date comes from that same instant. If approved, thread it and update docs/task-instants.md.


Proposed by bob-cli-y6.9.1.3 (note #2) and recorded on bob-cli-y6 as DISCOVERED ISSUE #5. It is a witness-rule classification call for Bryan, not a defect: the epic shipped the conservative date-only reading, which plan §4 requires for ambiguous writers.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yw: Decide whether capture ref-job and Keep-link reading-task births carry the capture minute [ready]"]
```
