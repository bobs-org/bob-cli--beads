# Bead: bob-cli-18w.1.8 — Ctrl+Shift+T brings a task back

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.8` · **Size:** medium
**Created:** 2026-12-27 13:49:18 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

bring-back: open a Bring back card with Ctrl+Shift+T on the row a promotion left, show bob's dry run, write through bob task demote, and offer Undo.

## Notes

[2026-12-28T00:23:25Z · bob-cli-18w.1.8] PROPOSED FOLLOW-UP: Track the stale #agent fallback under existing bob-cli-18x — npm test and the clean bob-plugins eb5705d0 base both fail scripts/test-ledger-tools-task-tags.cjs:180 against bob-cli 04b1df0f3 because bob now says “Hand to a SASE agent · links it into today”.

[2026-12-28T00:23:41Z · bob-cli-18w.1.8] PROPOSED FOLLOW-UP: Keep the template config watch test alive while it waits — scripts/test-task-templates-store.cjs:225 is cancelled with “Promise resolution is still pending but the event loop has already resolved” on Node 20.19.2 in npm test and on clean bob-plugins eb5705d0. TemplateConfigFile.watch uses persistent: false.

## Dependencies

- **Depends on:** [bob-cli-18w.1.2](bob-cli-18w.1.2.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.7](bob-cli-18w.1.7.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.9](bob-cli-18w.1.9.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.8/README.md) | [bob-cli-18w.1.8](bob-cli-18w.1.8.md) | 0 |
