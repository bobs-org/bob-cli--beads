# Bead: bob-cli-v5.7 — Nest, lift, and remove-and-lift as pending structure edits

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.7` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 19:19:33 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

structure_gestures: add `>` nest and `<` lift as batchable pending arrangement edits with delta badges and a pending bar that names nests, lifts, and moves, save them through the loud two-Enter confirm, and turn parent removal into a teaching stage with Lift and remove.

## Notes

[2026-12-07T00:18:58Z · bob-cli-v5.7] PROPOSED FOLLOW-UP: bob-cli docs-check generated drift — docs/reference/glossary.md and docs/develop/decisions.md are stale on HEAD from v5.6 memory; plugin inventory is current and this phase must not run just docs-gen

[2026-12-07T00:19:06Z · bob-cli-v5.7] PROPOSED FOLLOW-UP: test-ledger-tools-choice-pickers.cjs Parent All-actions text — v5.6 wrap yields "Parent…  p" while the test still expects "Parent"; reproduces on clean HEAD

[2026-12-07T00:19:12Z · bob-cli-v5.7] PROPOSED FOLLOW-UP: test-prose-field-roles.cjs 241yh parent-filter input missing // bob-text role (v5.6 parent picker, file not touched here); reproduces on clean HEAD

[2026-12-07T00:19:18Z · bob-cli-v5.7] PROPOSED FOLLOW-UP: test-navigation-dependencies-stage-entry-and-view.cjs ranker cpu-clock flake — 50 ms parked sleep charged over 16 ms CPU under load; unrelated to schema structure

[2026-12-07T00:19:33Z · bob-cli-v5.7] structure_gestures landed in bob-plugins Ledger Tools 1.187.15: > nest and < lift are pending arrangement transfers (batchable, live outline, fail-closed at edges), delta badges ↳/↰ plus pending-bar kinds, loud two-Enter save on parent change, Ctrl+D parent teaching stage Lift N & remove compiles liftChildren then choice.remove as one envelope/undo. Verified: schema-arrange + arrange-card 35/35, writer e2e nest/lift/mixed/lift-remove undo round trips against cargo debug bob 0.7.0, build:check, bundle ceiling rebaselined 9709235/10194697, docs/albums.md keys+badges, bob plugins sync, epic-symbols empty. Pre-existing HEAD failures recorded as PROPOSED FOLLOW-UP (docs-check glossary/decisions, Parent All-actions text, 241yh bob-text role, ranker cpu flake).

## Dependencies

- **Depends on:** [bob-cli-v5.6](bob-cli-v5.6.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v5.8](bob-cli-v5.8.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.7/README.md) | [bob-cli-v5.7](bob-cli-v5.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@88a99c7`](https://github.com/bobs-org/bob-plugins/commit/88a99c7ad4432419a0118bdd2d69c4370cdc99a5) | feat(album-schema): nest, lift, and remove-and-lift as pending structure edits | [bob-cli-v5.7](bob-cli-v5.7.md) | 2026-12-06 19:21:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.7][1] | Need notes, remaining work, and whether an earlier agent already started this phase | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.7/README.md

<!-- sase:referenced-by:end -->
