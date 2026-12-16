# Bead: bob-cli-zu — Let bob snapshots recover include an album's story note and embeds exactly

[Bead Pages](../README.md) / bob-cli-zu

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:20:27 EST

## Description

\## Feature proposal

Proposed by bob-cli-z0.11 (note #4), triaged by the bob-cli-z0 land agent. The bob-album-edition-v1 composite covers only the album note and its records, so a reading's .bob/ref-sources/.../source.md bob-edition.sources[] has no per-file digest for the bound story note or record/intro embeds. A recovered album version therefore holds no story or embed files, even when vault Git had them at that commit. Record per-file digests for story and embed sources in bob-edition (additive), so a future recover can match them exactly and keep them with their roles.

Exact backfill of what readings recorded is the landed contract. Recording more per reading is a catalog schema addition that only helps future readings.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zu: Let bob snapshots recover include an album's story note and embeds exactly [open]"]
```
