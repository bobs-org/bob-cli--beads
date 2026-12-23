# Bead: bob-cli-150 — sase-core identical\_revalidate\_is\_cheaper\_than\_cold\_decode compares two wall-clock times

[Bead Pages](../README.md) / bob-cli-150

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 12:43:58 EST

## Description

Proposed by bob-cli-13r.1.14 (note 2), triaged by the bob-cli-13r.1 land agent. The test asserts warm < cold from one Instant sample each, over 40 records. The decode counters it checks just before (40, then 0) already prove the point. Drop the timing assertion or move it to a benchmark.

---

\## Flake report

- **Test:** `crates/sase_core/src/agent_scan/index/tests/query_cache.rs::identical_revalidate_is_cheaper_than_cold_decode`
- **Repro:** `cargo test -p sase_core identical_revalidate_is_cheaper_than_cold_decode`

Failed one full check under host load (22.1 ms warm against 20.0 ms cold), then passed 3 of 3 alone and in the next full check on the same tree.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-150: sase-core identical_revalidate_is_cheaper_than_cold_decode compares two wall-clock times [open]"]
```
