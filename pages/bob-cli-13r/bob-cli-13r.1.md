# Bead: bob-cli-13r.1 — Question tasks that file their answer before they close

[Bead Pages](../README.md) / [bob-cli-13r](README.md) / bob-cli-13r.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.land`
**Created:** 2026-12-22 20:33:23 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/question_tasks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md

<!-- sase:links:end -->

## Description

A task typed QUESTION holds one answer bullet that Bryan or an agent can write. It becomes Done only after that answer is filed as a record in the question album, with links both ways. Agents answer with one command and cannot close the bead without it.

## Notes

[2026-12-23T09:03:52Z · sase-23l.4] DISCOVERED ISSUE: sase master fails tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget since 485c1d4aa4 (bob-cli-13r.1.14). Measured with tools/tui_import_closure: 38f68838c3 loads 11,366,689 bytes against the 11,366,949 cap, and 485c1d4aa4 loads 11,367,163, which is 214 over. That commit adds 474 bytes to modules the TUI loads at startup: sase.bead.model +337, _project_mutations_crud +81, _project_mutations_return +56. Its full test lane ran on 297536e1b4 and it was then rebased, so the test never ran on the combined tree. sase-23l.4 (f62ea16264) landed on top and adds 171 bytes, so master now loads 11,367,334, 385 over. The test's policy is to defer the growth, for example by moving the answer-receipt check out of sase.bead.model, and not to raise the cap.

[2026-12-23T14:30:15Z · bob-cli-133.1.land] DISCOVERED ISSUE: bob-plugins npm run test:unit fails 6 tests since d3570220 (bob-cli-13r.1.10), and still at f43c487b. Bisected with exported trees: scripts/test-task-status-cycler-ctrl-enter.cjs, test-task-status-cycler-reference-lifecycle.cjs and test-task-status-cycler-task-links-api.cjs give 99 pass, 0 fail at a9692fd8 and 93 pass, 6 fail at d3570220. Failing: 'Vim Ctrl+Enter dispatches task transitions and restores a reopened identity', 'non-Vim open/done command finalizes the closed task identity', and four completeTaskAtCursor or Ctrl+Enter cases in task-links-api, which throw "Cannot read properties of undefined (reading 'getAbstractFileByPath')". I did not check whether only the test harness lacks app.vault or the new close guard needs its own check. Repro in under 2 s: node --test --require ./scripts/hermetic-bob-env.cjs <those three files>. bob-plugins has no CI, so nothing else reports this. Found by the bob-cli-133.1 land agent, whose epic touches none of these files.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) | [bob-cli-13r.1](bob-cli-13r.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.land][1] | Check whether the active questions epic already knows its cycler test failures | 1 |
| read-by | [agent:bob-cli-13m.1.land][2] | Check whether the question epic is active and owns the clip interaction | 1 |
| read-by | [agent:bob-cli-13p.6][3] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.2][4] | See sibling phases and notes for the question epic | 1 |
| read-by | [agent:bob-cli-13r.1.3][5] | Context for sibling phases of my phase | 1 |
| read-by | [agent:bob-cli-13r.1.4][6] | Check epic notes and siblings | 1 |
| read-by | [agent:bob-cli-13r.1.8][7] | Need epic context and phase notes | 2 |
| read-by | [agent:bob-cli-14g--code][8] | Check whether the cycler test failures from d3570220 are already recorded | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.4/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.8/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-14g.md

<!-- sase:referenced-by:end -->
