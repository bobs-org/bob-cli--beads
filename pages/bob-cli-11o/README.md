# Bead: bob-cli-11o — Idempotent open-bead refresh: sase bob mirror --refresh re-renders an open bob bead from its live task

[Bead Pages](../README.md) / bob-cli-11o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** large
**Created:** 2026-12-20 15:18:44 EST

## Description

Proposed by bob-cli-11d.8 (note #3, PROPOSED FOLLOW-UP; plan:202612/bob_bead_task_mirror.md requirement A10) and triaged by the bob-cli-11d land agent.

`sase bob mirror <locator>` (bob-cli-11d.8) is a read-only preview that reports the live mirror digest and the stored one. Add an idempotent open-bead refresh, for example `sase bob mirror --refresh <locator>`. When the stored digest mismatches, it re-renders an open bob bead from its live task without drafting a second generation, reuses already-uploaded attachments by content digest, and records the new digest. Closed beads stay untouched (A10: no backfill).

---

\## Feature proposal

Add a writing --refresh mode to sase bob mirror that re-renders an open bob bead when its stored mirror digest mismatches, without a second generation, reusing attachments by digest

plan:202612/bob_bead_task_mirror.md A10 excludes backfill and open-bead refresh from bob-cli-11d; the epic shipped only the read-only preview

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11o: Idempotent open-bead refresh: sase bob mirror --refresh re-renders an open bob bead from its live task [open]"]
```
