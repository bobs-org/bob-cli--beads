# Bead: bob-cli-18s.1.2 — Template config, dates, and bob templates list, show and check

[Bead Pages](../README.md) / [bob-cli-18s.1](bob-cli-18s.1.md) / bob-cli-18s.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-18s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-18s.plan.md) · **Assignee:** `bob-cli-18s.1.2` · **Size:** medium
**Created:** 2026-12-27 09:11:41 EST · **Closed:** 2026-12-27 11:55:48 EST
**Plan:** [202612/task\_templates\_and\_task\_chips\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_templates_and_task_chips_1.md)

## Description

core: read task_templates from Bob's config, turn date names into real dates, find which tasks already exist, and ship the read-only bob templates commands with their JSON.

## Notes

[2026-12-27T16:55:08Z · bob-cli-18s.1.2] For phases add and panel: docs/task-templates.md exists already. Phase core wrote it because every page under docs/reference is at its 6,000-word cap, so the config keys, date names, lookup table, check codes and JSON had no other home. Phase add extends it with `bob templates add` and links it from docs/capture.md. The Rust entry point is Planner in src/native/task_templates/mod.rs: plan(template, into), draft(plan), spans(draft). The last two are pub(crate).

[2026-12-27T16:55:19Z · bob-cli-18s.1.2] PROPOSED FOLLOW-UP: bob templates check could warn when a template names a note that does not exist — capture creates a missing note, so a misspelled @route passes check, always looks missing, and would write to a new file. The epic plan does not list this rule, so phase core left it out.

[2026-12-27T16:55:48Z · bob-cli-18s.1.2] Shipped the task_templates config block, date names, task lookup, draft rewrite, and bob templates list, show and check with JSON (schema_version 1). Verified: sase tool run check exited 0 (fmt, clippy, all test binaries; run 82d7773244bc075985f777a46bf8b939); just docs-check gates all pass. Tests cover every date name incl. week 53, New Year and midnight, each lookup row, each check rule, the ~note:id rewrite, a broken entry among good ones, and one read per note. bob capture --dry-run accepts show output unchanged for all four review templates, and for the week review with its first task open, closed or archived. Read-only trial on the real vault with a scratch config gave the right dates. No epic-symbol entries. plan, draft and spans of Planner are all pub(crate).

## Dependencies

- **Blocks:** [bob-cli-18s.1.3](bob-cli-18s.1.3.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18s.1.4](bob-cli-18s.1.4.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-18s.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.2/README.md) | [bob-cli-18s.1.2](bob-cli-18s.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d03fa40`](https://github.com/bobs-org/bob-cli/commit/d03fa402905253470057d1e2a646681c1179f983) | feat(templates): add bob templates list, show and check | [bob-cli-18s.1.2](bob-cli-18s.1.2.md) | 2026-12-27 11:57:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18s.1.2][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-18s.1.3][2] | See what the previous phase delivered and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.3/README.md

<!-- sase:referenced-by:end -->
