# Bead: bob-cli-1bq.1.10 — The mover and bob ideas sync, list, check

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.10` · **Size:** large
**Created:** 2026-12-31 13:25:48 EST · **Closed:** 2027-01-01 14:52:59 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

mover: in bob-cli, build the placement rule and the two-way mover with replay, quiet check, brake and one-machine guard, behind bob ideas sync, list and check.

## Notes

[2027-01-01T19:52:59Z · bob-cli-1bq.1.10--code] Built `bob ideas sync`, `list` and `check`, the placement rule, the groups, `WithinPair` in the move engine, and the docs.

Verified: `sase tool run check` is green on the final tree (run b2b0a31ce8c018bf2a361dd4e8e1d2d8, 8 test threads), and every docs-check gate passes. Three earlier runs each failed on different wall-clock tests while the host was busy; see the follow-ups.

Scale run on a scratch copy of the live notes (8,404 files, debug build), with a pair added by hand to `bob` and `sase`:
- `sync -n`: 148 moves, 73 from bob and 75 from sase, 18.9 s.
- `sync`: stopped with `too_many_moves`, nothing written, 40.9 s.
- `sync -m 200`: 148 moves in one commit, 45 other notes repaired, 45.0 s.
- `sync` again: nothing to move, no lock taken, 0.65 s.
- Task counts (bob 95, sase 133) and block IDs are the same before and after, and no live link broke. Old links stay in `_conflicts/`, which no writer touches.
- Reconcile after the sync changed one line in each of two notes. The one in `sase.md` only reorders a `LINKED FROM` line; the one in `sase_delete_things.md` was not looked at. The next `sync -n` had nothing to move. The copy is deleted.

Differences from the plan: the three commands share one row in `json-outputs.md`, because that page is at its word limit. The JSON fields are in `docs/idea-notes.md`.

For the next phase: `machine::may_move` is the machine check to reuse, and `Planner.only` plans a single owner.

PROPOSED FOLLOW-UP: `bob ideas sync` could put `LINKED FROM` lines in reconcile's order, so the next reconcile does not rewrite them.
PROPOSED FOLLOW-UP: wall-clock tests fail on a busy host: `september_shaped_vault_finishes_fast` (250 ms), `completion::vault::deadline_override_keeps_working` (default deadline), and `project_relations::one_off_labels_hide_after_the_commit` (3 s lock wait; the message named a `bob vault-sync` process as the holder). `only_changed_agent_notes_are_opened_again` failed once too and is already tracked as bob-cli-1bl.

## Dependencies

- **Blocks:** [bob-cli-1bq.1.11](bob-cli-1bq.1.11.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.5](bob-cli-1bq.1.5.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.10.md) | [bob-cli-1bq.1.10](bob-cli-1bq.1.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5bdc7df`](https://github.com/bobs-org/bob-cli/commit/5bdc7df5e88ffd3d1598a3a0195562feddb88c28) | feat(idea-notes): move parked tasks with bob ideas sync, list, and check | [bob-cli-1bq.1.10](bob-cli-1bq.1.10.md) | 2027-01-01 14:54:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.10--code][1] | Check the bead before recording results | 2 |
| read-by | [agent:bob-cli-1bq.1.12][2] | See whether the mover fixes group headings and due rule | 1 |
| read-by | [agent:bob-cli-1bq.1.14][3] | See sibling phase notes before drilling | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.10.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
