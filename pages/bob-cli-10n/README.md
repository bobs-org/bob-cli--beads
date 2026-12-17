# Bead: bob-cli-10n — source\_store::write\_for\_create\_reporting hardcodes 60s lock wait and ignores BOB\_REF\_INTAKE\_LOCK\_WAIT\_SECONDS

[Bead Pages](../README.md) / bob-cli-10n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.land/README.md) · **Size:** small
**Created:** 2026-12-17 17:49:02 EST

## Description

Proposed by bob-cli-10k.7 (note #2) during epic bob-cli-10k acceptance testing. Confirmed at src/native/highlights_ref/source_store.rs:1372-1373: acquire_lock_waiting uses a hardcoded Duration::from_secs(60) instead of the configured BOB_REF_INTAKE_LOCK_WAIT_SECONDS override.

---

\## Bug

- **Location:** `src/native/highlights_ref/source_store.rs:1372-1373`

Hold bob_sync.lock, export BOB_REF_INTAKE_LOCK_WAIT_SECONDS=1, and run bob ref create on a Markdown source. write_for_create_reporting calls super::ob::acquire_lock_waiting(std::time::Duration::from_secs(60), ...) instead of reading BOB_REF_INTAKE_LOCK_WAIT_SECONDS.

Busy-lock ref create tests and fast-fail callers wait a full 60s before skipping .bob/ref-sources/ persistence.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10n: source_store::write_for_create_reporting hardcodes 60s lock wait and ignores BOB_REF_INTAKE_LOCK_WAIT_SECONDS [open]"]
```
