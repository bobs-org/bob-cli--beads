# Bead: bob-cli-16u.1.7 — Compare two versions of a task

[Bead Pages](../README.md) / [bob-cli-16u.1](bob-cli-16u.1.md) / bob-cli-16u.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-16u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-16u.plan.md) · **Assignee:** `bob-cli-16u.1.7` · **Size:** medium
**Created:** 2026-12-25 10:16:21 EST · **Closed:** 2026-12-25 12:08:20 EST
**Plan:** [202612/bob\_task\_live\_updates.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_task_live_updates.md)

## Description

asks: in sase-bob, add the pure code that parses a rendered task, decides whether what it asks for changed, and writes the note with the differences.

## Notes

[2026-12-25T17:08:08Z · bob-cli-16u.1.7] PROPOSED FOLLOW-UP: sase-bob main is still red without this phase, so its check cannot vouch for later phases — CI on base 20bbfc9 has 46 failures and 44 test_planning_swarm setup errors (test_harvest, test_reactions, 2 in test_draft, 1 in test_handoff); bead bob-cli-126 already tracks a red main and bob-cli-11a the research-macro isolation. With the PyPI core wheel 0.47.0, 11 more tests in test_sase_api fail because it lacks bead_cancel_facts, and 6 in test_macro_workflow fail; all 17 fail the same way on a clean export of 20bbfc9.

[2026-12-25T17:08:14Z · bob-cli-16u.1.7] For phase live: call asks.compare_asks(old bob_task, render.text, task_links=render.task_links, own_agents=...). Its update flag means write the new text, its remind flag means also add asks.update_note(changes, files=new names). Pass prepare_bead_projection(existing_files={name: sha256}) so files keep their names; the manifest still lists files already on the bead, so upload only new names. sase_api tells the initial note and its attachments from later notes by lead line (_LINKED_TASK_LEADS), so asks.UPDATE_LEAD has to be added there once update notes carry files.

[2026-12-25T17:08:20Z · bob-cli-16u.1.7] Added src/bob_sase/asks.py in sase-bob (parse_task, compare_asks, update_note), stable file names in _name_attachments, MirrorRender.task_links, and mirror.RENDERER_VERSION with a test that fails when output changes and the version does not. Verified: ruff, format and mypy pass; asks.py has 100% coverage from tables over every row of the edit table, the 20-line cap, nested fences, twin requirements, a file added before an existing one, and 1,500 generated tasks read back; the base renderer gives the same digest, so bead text is unchanged. sase tool run check exits 1 (2798 passed, 62 failed, 44 errors): the failures match CI on base 20bbfc9, and the 17 that CI does not show also fail on a clean export of that commit. Nothing calls the module yet; phase live does.

## Dependencies

- **Blocks:** [bob-cli-16u.1.8](bob-cli-16u.1.8.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-16u.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.7/README.md) | [bob-cli-16u.1.7](bob-cli-16u.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16u.1.14][1] | Rollout needs what this phase shipped and left off | 1 |
| read-by | [agent:bob-cli-16u.1.6][2] | Sibling phase asks: shared vocabulary for blocked reasons | 1 |
| read-by | [agent:bob-cli-16u.1.7][3] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-16u.1.8][4] | Check sibling phase notes for the live phase | 1 |
| read-by | [agent:bob-cli-16u.1.9][5] | Sibling phase notes that this phase builds on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-16u.1.9/README.md

<!-- sase:referenced-by:end -->
