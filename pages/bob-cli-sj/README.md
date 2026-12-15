# Bead: bob-cli-sj — SASE attachment outbox rejects namespaced project bobs-org/bob-cli

[Bead Pages](../README.md) / bob-cli-sj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.land.md) · **Size:** large
**Created:** 2026-11-30 22:10:37 EST

## Description

Observed on athena 2026-11-30 during bob-cli-sd.4.1 landing. The bead note itself succeeds, but attachment upload and its durable retry enqueue fail. Same-type search, all-type error search, one-week task sweep, and active epic scope review found no duplicate or causal bob-cli epic. Investigate SASE attachment fallback project identity routing, preserve pending bytes, and add a regression for a namespaced GitHub project. This is unrelated to dependent-move Rust behavior and must not block that epic. Size large because the underlying SASE source and routing boundary have not been investigated.

---

\## Bug

- **Location:** `sase bead note attachment upload fallback / outbox enqueue project-name validation`

From a SASE-launched bobs-org/bob-cli workspace, ran sase bead note bob-cli-sd.4.1 with an inline @src/native/dependent_moves/landing_probe.rs attachment (2705-byte Rust test source). Output: attachment upload skipped: no reachable store; attachment outbox enqueue failed: invalid SASE project name: 'bobs-org/bob-cli'; then attached landing_probe.rs ... pending upload and Noted: bob-cli-sd.4.1. Probe source was temporarily generated for unrelated planner tests; equivalent harmless workspace text should exercise the same path when upload store is unreachable.

Evidence attachments are recorded as pending upload without a successfully queued retry. Other hosts may not receive the bytes even though bead note exits 0. The dependent-move repair plan embeds complete reproduction fixtures so that work can proceed.

## Notes

[2026-12-01T03:11:18Z · bob-cli-sd.4.1.land] Reproduction detail correction: the attachment was 2.70508 KiB (about 2.7 KiB), not 2705 bytes. No code-root-cause assumption is made; investigate SASE project identity resolution before choosing a fix.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sj: SASE attachment outbox rejects namespaced project bobs-org/bob-cli [ready]"]
```
