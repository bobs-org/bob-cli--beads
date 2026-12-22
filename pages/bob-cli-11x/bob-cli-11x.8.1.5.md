# Bead: bob-cli-11x.8.1.5 — Apply project task relations and their label effects

[Bead Pages](../README.md) / [bob-cli-11x.8.1](bob-cli-11x.8.1.md) / bob-cli-11x.8.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) · **Assignee:** `bob-cli-11x.8.1.5` · **Size:** medium
**Created:** 2026-12-21 18:48:30 EST · **Closed:** 2026-12-22 04:01:41 EST
**Plan:** [202612/project\_bullet\_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)

## Description

relations: Apply vault and local ~ and ~~ through the relation pipeline for each resident, including forward targets, mirrors, effects and overlap rules. Verify atomic mixed drafts through the batch planner.

## Notes

[2026-12-22T09:01:02Z · bob-cli-11x.8.1.5] HANDOVER for bob-cli-11x.8.1.6: the planner now writes & * ~ ~~ of project rows with all label effects. Remove refuse_unwired_row_relationships in src/native/capture/mod.rs plus PlannedCaptureBatch.unwired_row_relationship and the gate paragraphs in docs/capture.md and docs/reference/json-capture.md. No CLI test covers the new row JSON or human lines yet, because the gate refuses first: add them then (relation_updates/cancels/completes, merges, task_link_guards, relation_label_hides on the one project item). Human lines such as "links to" and "depends on" on a project do not name the owning row; JSON names both ends. Planner tests are in capture/tests/project_relations.rs.

[2026-12-22T09:01:07Z · bob-cli-11x.8.1.5] NOTE: forward draft references now run the same steps as backward ones, so ordinary drafts change too: a forward ~~^x|"implemented by" (or cancel/merge label) now closes ^x, a forward plain link that repeats a dependency is refused, and a one-off || label is hidden. Refusals name the capture item. relation_updates[].line is now the line in the saved note, and a Pomodoro emptied by a label is reported as removed even if the same task linked itself first.

[2026-12-22T09:01:13Z · bob-cli-11x.8.1.5] PROPOSED FOLLOW-UP: debug builds can panic with "tracked task headline lost without a ref" when a later ordinary item rewrites a dependent that has no block ID — e.g. "@bob" with rows "T0 ^a &home:milk ~~home:milk|implemented by", "T1 ^b ~~home:bank|replaced by" where a task without an ID waits on both. Release builds only drop one task_blocks role. All-ordinary draft, seen once in random testing; not confirmed on a base debug build.

[2026-12-22T09:01:18Z · bob-cli-11x.8.1.5] PROPOSED FOLLOW-UP: two merge labels that move tasks both ways between two notes are refused with "capture move write ordering contains a cycle" — reproduces on the base: "A @bob^a ~~home:bank|merged into" then "B @home^b ~~bob:x|merged into". Order the writes or give a message that says what to change.

[2026-12-22T09:01:23Z · bob-cli-11x.8.1.5] PROPOSED FOLLOW-UP: an existing owner with a forward reference ("@bob+x ~^b", later "^b") is refused with "staged identity cannot be proven" — base behaviour, unclear message.

[2026-12-22T09:01:29Z · bob-cli-11x.8.1.5] PROPOSED FOLLOW-UP: large mixed drafts exceed the 150 ms preview budget — eight items or rows with vault &, * and a completion take about 190-220 ms p95 on a 274-note vault, the same for ordinary items on the base, because each vault write rebuilds the dependency graph.

[2026-12-22T09:01:41Z · bob-cli-11x.8.1.5] Project task rows write ~ and ~~ to vault, "-", backward and forward targets with cancel, complete, merge and one-off label effects; forward draft references use the same steps. Verified: 31 project_relation(ship)s tests, full suite 17130 passed / 0 failed (lib 10766, CLI 5375, others 989), doctests, just lint, fmt check, just docs-check. Random drafts: 418 projects matched the same tasks captured as ordinary items; about 24000 old-versus-new ordinary drafts showed no file change unless a forward reference was involved. Lane p95 unchanged on a 274-note vault. The public refusal stays until bob-cli-11x.8.1.6.

## Dependencies

- **Depends on:** [bob-cli-11x.8.1.4](bob-cli-11x.8.1.4.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11x.8.1.6](bob-cli-11x.8.1.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.8.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md) | [bob-cli-11x.8.1.5](bob-cli-11x.8.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`53dada3`](https://github.com/bobs-org/bob-cli/commit/53dada3ff55fafaa6d352e2a9bb994482965ac88) | feat(capture): apply relations of project task rows with their effects | [bob-cli-11x.8.1.5](bob-cli-11x.8.1.5.md) | 2026-12-22 04:02:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.8.1.4][1] | Next phase boundary | 1 |
| read-by | [agent:bob-cli-11x.8.1.5][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-11x.8.1.6][3] | Need the preceding phase's notes and boundaries | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md

<!-- sase:referenced-by:end -->
