# Bead: bob-cli-1c7 — Gmail filing test repeated\_snapshot\_conflicts\_defer\_without\_filing\_twice failed once on macOS CI

[Bead Pages](../README.md) / bob-cli-1c7

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** large
**Created:** 2027-01-02 01:46:04 EST

## Description

Found by the bob-cli-1bq.1 land agent while checking master. CI run 53254967778 (macOS, f55191d26, 2027-01-02) failed with 11,950 passed and 1 failed. That commit does not touch Gmail. The run before it (2e14cd99f) passed.

src/native/gmail/sync/file.rs:6904: left is [], right is [ThreadKey { account: "me@example.com", thread_id: "aabb" }]. So the deferred thread was missing. The cause is not known; it was not reproduced here.

---

\## Flake report

- **Test:** `native::gmail::sync::file::tests::repeated_snapshot_conflicts_defer_without_filing_twice`
- **Repro:** ``

1 failure in the macOS unit lane of run 53254967778; the neighbouring runs of the same lane passed. Not tried serially or on Linux under load.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1c7: Gmail filing test repeated_snapshot_conflicts_defer_without_filing_twice failed once on macOS CI [open]"]
```
