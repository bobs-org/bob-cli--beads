# Bead: bob-cli-vw — Design naming consent for capture & on an existing ID-less dependent

[Bead Pages](../README.md) / bob-cli-vw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-vu.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.land.md) · **Size:** large
**Created:** 2026-12-08 09:09:28 EST

## Description

Proposed by bob-cli-vu.3 note 2 (PROPOSED FOLLOW-UP), triaged by bob-cli-vu.land. Design explicit naming consent for capture & targeting an existing ID-less dependent, including Bob Mac Capture. Current bob-cli 6d80ef6a src/native/capture/blocks_mirror.rs:255-295 mint_staged_dependent_id delegates to mint_staged_block_id inside the staged batch; no prompt or user-supplied override is collected. The approved vu plan and docs/task-dependencies.md section 14.7 explicitly preserve this behavior for capture. Reconcile the requested consent with capture's never-prompts contract: consider a CLI preview/override/refusal protocol and a thin Mac UI consuming bob's suggestion; do not make capture unexpectedly interactive. Define cancellation, reservations and atomicity, cross-surface contract tests, and any CLI/JSON compatibility changes before implementing.

---

\## Feature proposal

Proposed by bob-cli-vu.3 note 2 (PROPOSED FOLLOW-UP), triaged by bob-cli-vu.land. Design explicit naming consent for capture & targeting an existing ID-less dependent, including Bob Mac Capture. Current bob-cli 6d80ef6a src/native/capture/blocks_mirror.rs:255-295 mint_staged_dependent_id delegates to mint_staged_block_id inside the staged batch; no prompt or user-supplied override is collected. The approved vu plan and docs/task-dependencies.md section 14.7 explicitly preserve this behavior for capture. Reconcile the requested consent with capture's never-prompts contract: consider a CLI preview/override/refusal protocol and a thin Mac UI consuming bob's suggestion; do not make capture unexpectedly interactive. Define cancellation, reservations and atomicity, cross-surface contract tests, and any CLI/JSON compatibility changes before implementing.

The approved bob-cli-vu plan explicitly leaves CLI capture and Bob Mac Capture unchanged and requests this follow-up. Its nav callback cannot be called from a noninteractive subprocess. No semantic duplicate found in feature/bug searches or the last-week sweep; active capture epics 28/66/8b and relation-label epic bj do not require this naming-consent behavior. Size large because the correct noninteractive contract and Mac interaction need cross-repository planning, not a local callback patch. Follow decisions:mac-capture-is-a-thin-client and capture performance budgets.

## References

- [plan:202612/prompt\_before\_minting\_task\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vw: Design naming consent for capture & on an existing ID-less dependent [ready]"]
```
