# Bead: bob-cli-v5.2 — DOM-free choice tree, bob-semantics replay, and declared-order compiler

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.2` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 15:11:06 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

choice_tree_core: add a pure bob-ledger-tools module that models a Choices field as a tree, replays bob's choice ops, compiles any target tree into a self-verified declared-order envelope, and implements every structural gesture and parent-candidate rule, with property tests.

## Notes

[2026-12-06T20:11:06Z · bob-cli-v5.2] choice_tree_core landed in bob-plugins: exported choiceTree (fromChoices, replay, compile, reorderSibling, reparentLast, planAdd, placeAdd, nest, lift, liftChildren, transfer, parentCandidates) from 241wf-plugin-choice-tree.js. Compile emits parent sets in target pre-order, then schemaArrangeAbsoluteOrderOps, then choice.add with restore_value; replay self-checks against bob semantics; held trees flatten parents and refuse gestures. Plugin 1.187.12. npm test green (11463 unit pass / 0 fail / 6 skip; 47 perf pass). docs:check green, bundle 9,526,598 vs ceiling 9,687,495 (headroom 160,897), fragment 891 lines. bob plugins sync deployed ledger-tools 1.187.12. No UI change. No memory edits (track_card/sibling_record belong to later phases). epic-symbols: none leftover.

## Dependencies

- **Blocks:** [bob-cli-v5.3](bob-cli-v5.3.md) ◐ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.2/README.md) | [bob-cli-v5.2](bob-cli-v5.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cf7e183`](https://github.com/bobs-org/bob-plugins/commit/cf7e183e662b28588e961851f6e964681c4f119b) | feat(ledger-tools): add DOM-free choice tree compiler | [bob-cli-v5.2](bob-cli-v5.2.md) | 2026-12-06 15:12:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.2][1] | Need the phase scope, notes, and design file | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.2/README.md

<!-- sase:referenced-by:end -->
