# Bead: bob-cli-16l.1.8 — Document the new key

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.8` · **Size:** small
**Created:** 2026-12-25 09:40:16 EST · **Closed:** 2026-12-25 18:54:50 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

guide: bob-cli docs adding a short how-to for sending a task from Obsidian and correcting every page that says Ctrl+Shift+M only moves tasks.

## Notes

[2026-12-25T23:54:29Z · bob-cli-16l.1.8] PROPOSED FOLLOW-UP: sase/memory/sase_beads.md lags the SASE template — `sase memory init` adds three lines to it (closing a bead as canceled saves and stops its agents; `--keep-agents` spares them). Left out here because this epic authorizes memory edits for decisions only. The next init will add them again.

[2026-12-25T23:54:37Z · bob-cli-16l.1.8] HANDOFF for landing: the guide is docs/guides/move-or-file-a-task.md and the decision record is decisions:filing-a-task-goes-through-bob. Beyond the four pages in the plan, docs/task-merge.md, docs/projects.md, docs/stats.md, docs/task-relations.md, and docs/task-dependencies.md also described the key as move-only and are corrected. Glossary notes that name Ctrl+Shift+M are still true, so they were not touched.

[2026-12-25T23:54:50Z · bob-cli-16l.1.8] Added docs/guides/move-or-file-a-task.md (table, three rules, Undo, refusals), linked from the nav, the guides index, and the pages that said Ctrl+Shift+M only moves tasks: getting-started, run-morning-review, freshness, task-move, plus task-merge, projects, stats, task-relations, and task-dependencies. Added decisions:filing-a-task-goes-through-bob. Claims checked against the bob-plugins source at a84da0da; the example comes from a real bob 0.10.0+269 filing in a scratch vault, not from Obsidian itself, which phases 6 and 7 tested. Verified: sase tool run check passed (run 91934d8d643a92239af49c6fe871a7d8); docs-gen run as its two halves, CLI reference unchanged; just docs-check passed (449 passed, 1 skipped).

## Dependencies

- **Depends on:** [bob-cli-16l.1.7](bob-cli-16l.1.7.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md) | [bob-cli-16l.1.8](bob-cli-16l.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`96d30e7`](https://github.com/bobs-org/bob-cli/commit/96d30e761c11ea99e361827bb7b037ea48ab6304) | docs(guides): explain how to move or file a task with Ctrl+Shift+M | [bob-cli-16l.1.8](bob-cli-16l.1.8.md) | 2026-12-25 18:56:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.7][1] | Need earlier phase notes before the tasks phase | 1 |
| read-by | [agent:bob-cli-16l.1.8][2] | Check for changes before closing | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->
