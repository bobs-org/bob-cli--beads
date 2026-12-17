# Bead: bob-cli-109.5 — task-status-cycler Ctrl+Enter integration

[Bead Pages](../README.md) / [bob-cli-109](README.md) / bob-cli-109.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.5` · **Size:** large
**Created:** 2026-12-16 15:56:07 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

## Description

took-close: wire the card into task-status-cycler's Ctrl+Enter close (ask first, existing pipeline, then one bob capture -T settle), with mirrored eligibility vectors, capability gating, handled cancel, skipped own retirement for the handed identity, failure fallback, take-back, walk and Gap Note chaining, docs, and bob plugins sync.

## Notes

[2026-12-17T04:41:34Z · bob-cli-105.land] RELATED (bob-cli-105 landing, cross-epic heads-up): task-status-cycler Ctrl+Enter, completeTaskAtCursor, single-row Alt+] to x, counted ranges, and transcluded/Task Link closes no longer run obsidian-tasks-plugin:set-status-symbol-to-x on recurring rows. They call bob-ledger-tools api.taskRecur.commitClose (src/181-plugin-task-recur-close.js), which writes close, spawn, recipe carry, chain, closed_at, and settle as one undo; a refusal is a handled failure that must never fall through to Tasks or a local writer. The Took plan exempts recurring tasks (R1), and bob capture took.rs refuses them (TookRefusal::Recurring), so the Took card's eligibility check must run before, or stay out of, that recurring branch, and any 'existing pipeline' fallback must not re-route a recurring close through the Tasks command.

## Dependencies

- **Depends on:** [bob-cli-109.4](bob-cli-109.4.md) ◐ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5/README.md) | [bob-cli-109.5](bob-cli-109.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-105.land][1] | Check whether the Took Ctrl+Enter phase knows recurring Ctrl+Enter now routes through api.taskRecur.commitClose | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md

<!-- sase:referenced-by:end -->
