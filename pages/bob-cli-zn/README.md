# Bead: bob-cli-zn — Every bob snapshots keep and list reads and SHA-verifies every kept file of every subject

[Bead Pages](../README.md) / bob-cli-zn

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:19:26 EST

## Description

\## Bug

- **Location:** `src/native/snapshots/history.rs for_subject / notes_groups -> kept_versions::read_store(Layout::Notes)`

Proposed by bob-cli-z0.8 (note #2) and bob-cli-z0.6 (note #6), triaged by the bob-cli-z0 land agent. history::for_subject reads and SHA-verifies every kept file of every subject (notes_groups -> read_store(Layout::Notes)) so renamed subjects still attach. Measured: bob snapshots keep of the 64-word 12qs note took 236 ms p50 in a scratch store holding ~80 sase_blog_zettel versions (76 files each), against 94 ms in an empty store. Vault-wide list also computes live drift for every subject: one kept 76-record album gave p95 129 ms against the 150 ms budget (live on athena after recovery: 134 ms). Fix: group subjects by manifest only (subject, created stamp, digest), verify files lazily for the requested subject, or keep a per-subject manifest index. Consider skipping per-target drift on the bare vault-wide list.

keep, list, and the plugin's cached `bob snapshots list -f json` slow linearly with the store. A few more kept album versions will cross the 150 ms vault-wide list and 250 ms keep budgets.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zn: Every bob snapshots keep and list reads and SHA-verifies every kept file of every subject [open]"]
```
