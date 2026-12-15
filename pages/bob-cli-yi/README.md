# Bead: bob-cli-yi — docs/task-types.md names nonexistent bob task cancel / bob task complete commands

[Bead Pages](../README.md) / bob-cli-yi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md) · **Size:** small
**Created:** 2026-12-15 08:43:01 EST

## Description

Found by the bob-cli-y6.10.1 land agent while checking the docs/task-instants.md witness table, which also named a nonexistent `bob task complete` / cancel writer (that row was fixed in the y6.10.1 landing).

docs/task-types.md (the Pomodoro-type agreement table, around line 895) has a row "`bob task cancel`, `bob task complete` ledger edits | the entry's links | agreeing each touched entry via the shared applier". Neither command exists: `bob task --help` lists archive, merge, move, reconcile, relate, rename-drawer, reroll, restore, split, and tidy, and `bob task complete` / `bob task cancel` fail with "unrecognized subcommand". bob-plugins has no command by that name either. The row came in with cccdf94e0 (feat(capture): agree touched Pomodoro entries via shared applier).

Fix: work out which gestures the row was meant to describe (probably capture closes or cancel labels that edit ledger links, or a removed command). Then rename the row or delete it, and keep `just docs-check` green.

---

\## Bug

- **Location:** `docs/task-types.md Pomodoro-type agreement table (~line 895)`

bob task complete --help and bob task cancel --help both fail with 'unrecognized subcommand'

Readers look for commands that do not exist; low severity documentation inaccuracy.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yi: docs/task-types.md names nonexistent bob task cancel / bob task complete commands [ready]"]
```
