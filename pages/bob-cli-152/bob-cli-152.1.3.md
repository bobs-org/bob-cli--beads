# Bead: bob-cli-152.1.3 — Merge tasks into records and prose sections

[Bead Pages](../README.md) / [bob-cli-152.1](bob-cli-152.1.md) / bob-cli-152.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.3` · **Size:** medium
**Created:** 2026-12-23 14:47:56 EST · **Closed:** 2026-12-23 20:40:52 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

## Description

records: bob-cli feat(task-merge) teaching the merge engine and `bob task merge -i` to write into album records and prose sections, with checkbox conversion, provenance, and album index staging.

## Notes

[2026-12-24T01:40:21Z · bob-cli-152.1.3] HANDOFF to notebooks (bob-cli-152.1.4): records and prose resolve in one place, src/native/task_merge/note_place.rs. Add a NoteHome/NoteShape arm and MergeNoteKind::Notebook there; the first run, the retry check, the target JSON, and reading links all follow it. Replace the "notebook ... cannot add to one yet" refusal in unsupported_note. plain_rows::drop_checkboxes already covers the conversion. notebooks/scan.rs still finds code blocks with rules::track_fence, which misses a block nested deeper than three spaces, so an untouched checkbox inside copied nested code would be reported; records and albums now use rules::checkbox_rows instead.

[2026-12-24T01:40:30Z · bob-cli-152.1.3] HANDOFF to the capture phase: `> @essay#section` stays refused (merge_note_unsupported) by names_record_or_prose in capture/transfer.rs plan_explicit_merge, because the section card in capture/task_blocks.rs only finds H2 headings and debug-panics on a deeper prose heading. Lifting that guard also needs MergeContext.signer and record_folder filled in, as RecordFacts::read in task_merge/command.rs does.

[2026-12-24T01:40:37Z · bob-cli-152.1.3] Plan wording: `bob prose check` is not a command, so the tests use `bob prose format --all --check` and the findings of `bob prose -f json`. Prose bullets carry no [created::] field, as the plan says (plain in prose), although plain capture into a prose section adds one. A section created in a numbered prose note stays unnumbered until `bob prose format`, as after a plain capture; that format repairs the Cancel Log link and a retry is still unchanged.

[2026-12-24T01:40:44Z · bob-cli-152.1.3] PROPOSED FOLLOW-UP: Import staged_note_index explicitly in capture/note_graph_facts.rs — rustc warns that the name at line 195 is ambiguous between the dependencies and task_complete glob imports in capture/mod.rs and says this becomes a hard error in a future release (rust-lang/rust#114095); it was there before this phase.

[2026-12-24T01:40:52Z · bob-cli-152.1.3] bob task merge accepts records (bare or with -s) and prose sections. Verified: sase tool run check passed (run 1912b5f374468e6f50772471ca96a82b), just docs-gen and just docs-check passed. New vectors MG41-MG49 cover first run, second run unchanged, missing record, created section, dated and undated albums, agent signer, every checkbox form, readings, and refusals. CLI tests run records check, albums check, prose format --check, and task reconcile after each write with no findings or edits, and compare every note with a plain capture byte for byte. A question source merged into a record was checked too. No bench run: there is no > lane yet and capture refuses these destinations as before.

## Dependencies

- **Depends on:** [bob-cli-152.1.2](bob-cli-152.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-152.1.4](bob-cli-152.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.3/README.md) | [bob-cli-152.1.3](bob-cli-152.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c39bf74`](https://github.com/bobs-org/bob-cli/commit/c39bf74bb76f2b7ce74769881fb57b054e02696d) | feat(task-merge)!: merge tasks into records and prose sections | [bob-cli-152.1.3](bob-cli-152.1.3.md) | 2026-12-23 20:42:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.3][1] | Check for changes and notes before closing | 2 |
| read-by | [agent:bob-cli-152.1.4][2] | See how the previous phase recorded follow-ups so mine do not repeat them | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.4/README.md

<!-- sase:referenced-by:end -->
