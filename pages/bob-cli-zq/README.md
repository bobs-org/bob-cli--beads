# Bead: bob-cli-zq — Make snapshot reading-copy 'elsewhere' match the version's print target and options

[Bead Pages](../README.md) / bob-cli-zq

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) · **Size:** medium
**Created:** 2026-12-16 08:19:53 EST

## Description

\## Feature proposal

Proposed by bob-cli-z0.7 (note #2), triaged by the bob-cli-z0 land agent. Say host A keeps a version for reading and prints Close. Until A's copy syncs, host B reports that version as `elsewhere` for the album and every other target (only -a overrides). Add an optional `target` + `options` to the schema 2 manifest when a version is kept for reading (additive). Then reading_copy::existing can match `elsewhere` on (version, target, options), as it already does for exists/queued.

The landed epic deliberately kept manifests target-free (a version is the subject's bytes), and the cross-host case needs a manifest schema addition and a compatibility decision for older readers.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zq: Make snapshot reading-copy 'elsewhere' match the version's print target and options [open]"]
```
