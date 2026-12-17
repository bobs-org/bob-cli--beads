# Bead: bob-cli-10m — bob ref reparent loops 60s on synthetic mac\_inbox.md in vaults without mac\_inbox.md

[Bead Pages](../README.md) / bob-cli-10m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.land/README.md) · **Size:** small
**Created:** 2026-12-17 17:48:49 EST

## Description

Proposed by bob-cli-10k.7 (note #1) during epic bob-cli-10k acceptance testing. Confirmed at src/native/highlights_ref/reparent/plan.rs:109-116, where parent_candidates(&config.bob_dir) includes the synthetic mac_inbox entry and verify_disk_matches_snapshot runs on candidate.route even when mac_inbox.md does not exist on disk.

---

\## Bug

- **Location:** `src/native/highlights_ref/reparent/plan.rs:109-116`

Create a scratch vault with no mac_inbox.md, file a reference under an area note, and run bob ref reparent <ref> <new_area>. plan.rs calls verify_disk_matches_snapshot on every parent_candidates() entry including the synthetic mac_inbox fallback, causing reparent/mod.rs to retry stale_snapshot without sleeping for RETRY_TIMEOUT (60s).

Every bob ref reparent call in vaults without mac_inbox.md hangs for 60s in a tight CPU loop before failing with stale_snapshot.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10m: bob ref reparent loops 60s on synthetic mac_inbox.md in vaults without mac_inbox.md [open]"]
```
