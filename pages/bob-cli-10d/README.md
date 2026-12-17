# Bead: bob-cli-10d — Bob Mac Capture's ! picker still sinks recurring rows last after Bob made them completable

[Bead Pages](../README.md) / bob-cli-10d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-105.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md) · **Size:** small
**Created:** 2026-12-16 23:42:30 EST

## Description

Since bob-cli-105.5 (bob-cli d09e0c54), bob's completable-task scanner lists recurring rows as enabled: `RECURRING_DISABLED_REASON` and the sink-last sort key were removed from `capture_completable_tasks.rs`, and `!` on a recurring row closes it through the recurrence planner. The `recurring` field stays in the JSON for display only.

Bob Mac Capture still applies its own sink-last ordering: `TaskCompletePickerIndex.orderedWithinSection` in `Sources/CaptureCore/TaskCompletePickerPresentation.swift` (~line 242) returns `visible + hidden + visibleRecurring + hiddenRecurring`, and the type doc comment (line ~13) says "recurring rows sort last within their section". Selectability is already correct, since it keys on `disabledReason`. The ordering is not: the Mac's `!` picker overrides Bob's order and pushes Bryan's most frequent closes (~11.7 recurring closes a day) to the bottom of every section. That contradicts `decisions:mac-capture-is-a-thin-client`, which says Bob owns the order.

Repro: on a vault with an open recurring task and an open one-off in the same note, note the order of Bob's `task_complete` completion snapshot for `!`, where the recurring row keeps its Bob position. Open the Mac `!` picker: the recurring row sorts after the one-off regardless of Bob's order. The `CaptureModels.swift` comment near line 12251 still says the `recurring` flag means "whether capture refuses the row as recurring", which is stale too.

Fix: drop the recurring tiers from `orderedWithinSection` (keep visible-then-hidden in Bob order), update both comments and the affected CaptureCore tests, then watch the exact-SHA macOS CI run to green (`/sase_monitor`, or gate first with `scripts/dev/macos-ci-check`).

---

\## Bug

- **Location:** `bob-mac-capture Sources/CaptureCore/TaskCompletePickerPresentation.swift TaskCompletePickerIndex.orderedWithinSection`

Since bob-cli-105.5 (bob-cli d09e0c54), bob's completable-task scanner lists recurring rows as enabled: `RECURRING_DISABLED_REASON` and the sink-last sort key were removed from `capture_completable_tasks.rs`, and `!` on a recurring row closes it through the recurrence planner. The `recurring` field stays in the JSON for display only.

Bob Mac Capture still applies its own sink-last ordering: `TaskCompletePickerIndex.orderedWithinSection` in `Sources/CaptureCore/TaskCompletePickerPresentation.swift` (~line 242) returns `visible + hidden + visibleRecurring + hiddenRecurring`, and the type doc comment (line ~13) says "recurring rows sort last within their section". Selectability is already correct, since it keys on `disabledReason`. The ordering is not: the Mac's `!` picker overrides Bob's order and pushes Bryan's most frequent closes (~11.7 recurring closes a day) to the bottom of every section. That contradicts `decisions:mac-capture-is-a-thin-client`, which says Bob owns the order.

Repro: on a vault with an open recurring task and an open one-off in the same note, note the order of Bob's `task_complete` completion snapshot for `!`, where the recurring row keeps its Bob position. Open the Mac `!` picker: the recurring row sorts after the one-off regardless of Bob's order. The `CaptureModels.swift` comment near line 12251 still says the `recurring` flag means "whether capture refuses the row as recurring", which is stale too.

Fix: drop the recurring tiers from `orderedWithinSection` (keep visible-then-hidden in Bob order), update both comments and the affected CaptureCore tests, then watch the exact-SHA macOS CI run to green (`/sase_monitor`, or gate first with `scripts/dev/macos-ci-check`).


Mac ! picker misorders recurring rows (the most frequent closes) against Bob's order; no data loss.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10d: Bob Mac Capture's ! picker still sinks recurring rows last after Bob made them completable [open]"]
```
