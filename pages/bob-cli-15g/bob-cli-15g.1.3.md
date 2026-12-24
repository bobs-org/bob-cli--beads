# Bead: bob-cli-15g.1.3 — Read the tags and show where each note will go

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.3` · **Size:** medium
**Created:** 2026-12-23 21:07:32 EST · **Closed:** 2026-12-23 22:25:34 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

tags: add one pure parser for the Keep tag group, resolve its project and machine, and show the destination or the problem in bob gkeep list.

## Notes

[2026-12-24T03:25:27Z · bob-cli-15g.1.3] PROPOSED FOLLOW-UP: `staged_note_index` is an ambiguous glob import in src/native/capture — building the library tests warns (ambiguous_glob_imports, rust-lang/rust#114095) at src/native/capture/note_graph_facts.rs:195 because capture/mod.rs globs both `dependencies::*` and `task_complete::*`. Rust will make this a hard error; an explicit import fixes it. Not caused by this phase.

[2026-12-24T03:25:34Z · bob-cli-15g.1.3] Added src/native/gkeep/tags.rs (pure tag-group parser) and src/native/gkeep/route.rs (project, alias and machine lookup, one vault scan per run). `bob gkeep list` shows `→ note.md`, `🤖 @machine` or the amber problem, and JSON notes gain an optional `route`. The parent-error mapping moved from gmail/route.rs to ParentProblem in parent_notes.rs; Gmail wording is unchanged. No write path changed. For the routing phase: route::route_notes returns NoteRoute; Destination.tags.task_note(note) is the note without its tag group, recipe or tag labels, and Destination.recipe is the finished block text. Choices the plan left open: two different machines report their own kind `two_machines`; the first group holding every kind of tag in the note splits it; a real label never counts as apart. Verified: sase tool run check (exit 0), just docs-check (exit 0), 14 new unit tests including the nothing-is-lost property test, and 2 new list integration tests.

## Dependencies

- **Blocks:** [bob-cli-15g.1.4](bob-cli-15g.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.3/README.md) | [bob-cli-15g.1.3](bob-cli-15g.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b66363e`](https://github.com/bobs-org/bob-cli/commit/b66363e4bd0f47d507530b04d2d01852c3d36ac9) | feat(gkeep): show where a tagged Keep note will go | [bob-cli-15g.1.3](bob-cli-15g.1.3.md) | 2026-12-23 22:49:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-15g.1.7][2] | Need earlier phases' notes and follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md

<!-- sase:referenced-by:end -->
