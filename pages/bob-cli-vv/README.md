# Bead: bob-cli-vv — Confirm block IDs before successor and keep-moving picks name existing tasks

[Bead Pages](../README.md) / bob-cli-vv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-vu.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.land.md) · **Size:** large
**Created:** 2026-12-08 09:09:08 EST

## Description

Proposed by bob-cli-vu.3 note 1 (PROPOSED FOLLOW-UP), triaged by bob-cli-vu.land. Extend explicit ID confirmation to task-status-cycler successor and keep-moving selections: when a picked existing task needs its first block ID, show the SB-minted suggestion and allow replacement or cancellation before any picked-task write. Preserve per-note uniqueness, batch reservations, existing offer/close semantics, and grouped writes. Current bob-plugins cd663b5b plugins/task-status-cycler/src/089b-successor-verdicts.js:620-659 calls mintBlockId and appends the ID without a confirmation seam; 086-successor-ids.js owns the shared mint. docs/task-dependencies.md sections 12 and KM1 describe this remaining path. The approved prompt-before-minting plan explicitly leaves it silent and requests this follow-up. Design the interaction first; do not silently change noninteractive reconciliation or capture.

---

\## Feature proposal

Proposed by bob-cli-vu.3 note 1 (PROPOSED FOLLOW-UP), triaged by bob-cli-vu.land. Extend explicit ID confirmation to task-status-cycler successor and keep-moving selections: when a picked existing task needs its first block ID, show the SB-minted suggestion and allow replacement or cancellation before any picked-task write. Preserve per-note uniqueness, batch reservations, existing offer/close semantics, and grouped writes. Current bob-plugins cd663b5b plugins/task-status-cycler/src/089b-successor-verdicts.js:620-659 calls mintBlockId and appends the ID without a confirmation seam; 086-successor-ids.js owns the shared mint. docs/task-dependencies.md sections 12 and KM1 describe this remaining path. The approved prompt-before-minting plan explicitly leaves it silent and requests this follow-up. Design the interaction first; do not silently change noninteractive reconciliation or capture.

The approved bob-cli-vu plan explicitly excludes task-status-cycler successor and keep-moving picks. This is an extension of its nav-only rule, not an unmet vu acceptance criterion. In-progress bob-cli-5w was reviewed: its legacy auto-link scope is superseded by offers and does not require ID prompts; the new confirmation UX is independent of its retained landing defects. No semantic duplicate found in feature/bug searches or the last-week task sweep. Size large because selection, close/recovery cancellation, and the prompt contract need a design before implementation.

## References

- [plan:202612/prompt\_before\_minting\_task\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vv: Confirm block IDs before successor and keep-moving picks name existing tasks [ready]"]
```
