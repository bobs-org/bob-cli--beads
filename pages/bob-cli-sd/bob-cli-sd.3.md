# Bead: bob-cli-sd.3 — MOVED managed line in Rust grammar and registry

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.3` · **Size:** medium
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-11-30 13:58:37 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

moved-line: add the frozen 🧱 MOVED line parser, formatter, and slot; join it to the managed-line registry so Task Link, tree-close, mentions, drawer, tidy, slot, and rebasing code treat it like BLOCKS; pass moved_line vectors and MC rows.

## Notes

[2026-11-30T18:58:30Z · bob-cli-sd.3] PROPOSED FOLLOW-UP: capture_pomodoros_agenda september_shaped_vault_finishes_fast is a 250ms wall-clock assertion that failed once under full-suite parallel load (8448 passed, 1 failed) and passes in isolation (0.04-0.06s, 3 runs); consider a flake bead or looser budget

[2026-11-30T18:58:37Z · bob-cli-sd.3] MOVED grammar+registry done: new task_dependencies/moved parser/formatter/slot (MD-L1..MD-L25 pass), registry joins (is_managed_link_line, ManagedLinkKind::Moved, LINKS slot anchor; drawer/mentions/tree/pomodoro/completable/plan-budget/archive-move rebase covered by shared predicates), MC22/23/26/27 pinned in Rust tests (MC24/25/28 are Obsidian-gesture rows owned by plugins-lines phase sd.8), 421 targeted + 8448 full-lib tests pass (1 unrelated wall-clock flake noted separately), clippy/fmt clean, glossary:task-relation updated (only authorized memory edit)

## Dependencies

- **Depends on:** [bob-cli-sd.1](bob-cli-sd.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sd.4](bob-cli-sd.4.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.3/README.md) | [bob-cli-sd.3](bob-cli-sd.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a5493a3`](https://github.com/bobs-org/bob-cli/commit/a5493a3a79022fe21707476279d1acf2c3758e4b) | feat(task-deps): add frozen MOVED line parser, formatter, and slot | [bob-cli-sd.3](bob-cli-sd.3.md) | 2026-11-30 13:59:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.3/README.md

<!-- sase:referenced-by:end -->
