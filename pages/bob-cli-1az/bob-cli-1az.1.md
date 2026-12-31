# Bead: bob-cli-1az.1 — Close questions fast, with or without a record

[Bead Pages](../README.md) / [bob-cli-1az](README.md) / bob-cli-1az.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.land`
**Created:** 2026-12-30 14:44:46 EST · **Closed:** 2026-12-31 10:36:03 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fast_question_close.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-1bm][2] | Holds the profile, the measurements and the guards that must stay |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1bm/README.md

<!-- sase:links:end -->

## Description

One key on the Answer Card closes a question without a record. Closing with a record feels immediate, and capture offers the same choice.

## Notes

[2026-12-31T13:22:56Z · bob-cli-1ar.1.land--code] DISCOVERED ISSUE: `native::notebooks::snapshot::tests::filing_fills_a_cold_cache_and_reads_edits_without_rewriting_it` (src/native/notebooks/snapshot.rs:841, authored by bob-cli-1az.1.1 in ffaf0708af8e4ce73563395ff82976a5a0d66e6e) flakes under parallel `cargo test --lib`. In ToolRun f1d4a13a4f371f306a4e9daa0a052e5b (RUST_TEST_THREADS=16 on apollo), it failed with `assertion failed: fs::read(&file).unwrap().len() > 7`; it passed on unchanged snapshot.rs in ToolRun 0b84d8056decaefa8d3aaa1561f46584. Cause: `FilingInventory::load` persists through `vault_cache::load_namespace_with_policy` -> `ob::try_admit_cache_write()` (src/native/ob.rs:127), which uses process-global `CACHE_WRITE_STATE.try_lock()` and checks `!has_active_lock(&state)`. When another parallel lib test holds a maintenance lock or cache write during the rebuild after `fs::write(&file, "invalid")`, admission returns `None` and skips rewriting the 7-byte file.

[2026-12-31T15:36:03Z · bob-cli-1az.1.land] LANDED by the bob-cli-1az.1 land agent.

Verified
- Read all 7 phase beads and their notes, the plan, and the epic's source in bob-cli (ffaf0708a, 6af63c33e, 896af0d0d, 80c837688), bob-plugins (77d99f1c, dca065f1) and bob-mac-capture (b45f6fd0). No child has a NO COMMIT note.
- Decisions honored: empty_close=allow is built and tested. record_rule=no, so no new decision note exists. Memory edits touch only decisions:questions-file-before-done and glossary:question-task.
- Hosts: bob-host-currency passes on athena, apollo and hypnos for both probes and all three plugin markers.
- Real Obsidian, installed bob 0.10.0+391.g896af0d: question-close e2e and Answer Card e2e pass. The answer is on screen in 44 ms p50, 47 ms at worst (target 50).
- bob-plugins: 15,828 unit tests pass; the 1 failure is bob-cli-18x, which is also on clean master. build:check and validate pass. test:perf was not rerun; phase 5 passed it on the same source.
- Mac: master CI run 52969992141 on b45f6fd0 is green.
- Timing targets missed under load on athena (form, filing, Ctrl+D p95, Enter plus 50 ms) are published and explained in docs/develop/capture-performance.md. Closing in Obsidian on the Mac is an estimate; it was not measured.

Fixed while landing
- Integration: bob capture-split landed beside this epic and refused every bulk draft that held `- record:: no` (split_not_exact), so Control-G Return on the Mac refused it too. The field's ranges were never moved. Fixed, with a CLI test.
- The flake in note 1: under a held cache lock the old test fails with the reported assertion and the new one passes.
- Final tree: sase tool run check d85e920562a0df4fe4970acab873a90d passed.

Follow-ups
- 1.1 #1 and 1.2 #2 (athena time estimates): new feature bob-cli-1bm.
- 1.2 #1 (snapshot cache flake): fixed here.
- 1.3 #2 (unnamed failure): the rotated log names task_agent_ids only_changed_agent_notes_are_opened_again, not this epic's test. New flake bob-cli-1bl. The lost log is bob-cli-16b, +1.
- 1.4 #2 and 1.5 #2 (task-tags fixture): duplicate, +1 on bob-cli-18x.
- 1.6 #1 (Markdown marks in Mac question previews): new bug bob-cli-1bn. Titles and notes were drawn this way before the epic.
- 1.7 #1 (NO_COLOR test): new ci bob-cli-1bo.
- bob-cli's red macOS unit job is bob-cli-14e. It was red before this epic and fails on that one test only.

epic-symbols: none. This repo has no symvision recipe.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.land/README.md) | [bob-cli-1az.1](bob-cli-1az.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5742713`](https://github.com/bobs-org/bob-cli/commit/57427139d254547711abe8ff2c7f0af5f5925c50) | fix(capture): split a bulk draft that closes a question without a record | [bob-cli-1az.1](bob-cli-1az.1.md) | 2026-12-31 10:37:17 EST |
| bob-cli--plans | [`bob-cli--plans@4d556eb`](https://github.com/bobs-org/bob-cli--plans/commit/4d556ebd2a8a8a1c457a57c155f3685f0f645ae3) | docs(plans): mark fast\_question\_close done | [bob-cli-1az.1](bob-cli-1az.1.md) | 2026-12-31 10:38:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.7][1] | Check parent epic state and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
