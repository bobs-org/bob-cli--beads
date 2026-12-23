# Bead: bob-cli-13t — Stop bench\_capture from copying unrelated vault caches into every private cache

[Bead Pages](../README.md) / bob-cli-13t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 02:51:17 EST

## Description

\## Bug

- **Location:** `scripts/dev/bench_capture, seed_private_cache and its per-binary call`

At 1870c8747 load the script with Python runpy.run_path. Create a scratch vault and a separate source XDG_CACHE_HOME containing only bob-cli/unrelated-vault/marker. Call seed_private_cache for each of two empty private XDG roots. I found the unrelated marker in both copies. The unconditional shutil.copytree copies all of source. Restrict seeding to the selected vault or skip it when no relevant entries exist. Exercise source isolation and the existing safety guards in test_bench_capture.py.

The three lanes in bob-cli-134.1.2 took 21 seconds with an empty source XDG_CACHE_HOME. This affects setup time independently of per-build warmup and sample order.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13t: Stop bench_capture from copying unrelated vault caches into every private cache [open]"]
```
