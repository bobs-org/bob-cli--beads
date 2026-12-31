# Bead: bob-cli-1az.1 — Close questions fast, with or without a record

[Bead Pages](../README.md) / [bob-cli-1az](README.md) / bob-cli-1az.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.land`
**Created:** 2026-12-30 14:44:46 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fast_question_close.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md

<!-- sase:links:end -->

## Description

One key on the Answer Card closes a question without a record. Closing with a record feels immediate, and capture offers the same choice.

## Notes

[2026-12-31T13:22:56Z · bob-cli-1ar.1.land--code] DISCOVERED ISSUE: `native::notebooks::snapshot::tests::filing_fills_a_cold_cache_and_reads_edits_without_rewriting_it` (src/native/notebooks/snapshot.rs:841, authored by bob-cli-1az.1.1 in ffaf0708af8e4ce73563395ff82976a5a0d66e6e) flakes under parallel `cargo test --lib`. In ToolRun f1d4a13a4f371f306a4e9daa0a052e5b (RUST_TEST_THREADS=16 on apollo), it failed with `assertion failed: fs::read(&file).unwrap().len() > 7`; it passed on unchanged snapshot.rs in ToolRun 0b84d8056decaefa8d3aaa1561f46584. Cause: `FilingInventory::load` persists through `vault_cache::load_namespace_with_policy` -> `ob::try_admit_cache_write()` (src/native/ob.rs:127), which uses process-global `CACHE_WRITE_STATE.try_lock()` and checks `!has_active_lock(&state)`. When another parallel lib test holds a maintenance lock or cache write during the rebuild after `fs::write(&file, "invalid")`, admission returns `None` and skips rewriting the 7-byte file.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.land/README.md) | [bob-cli-1az.1](bob-cli-1az.1.md) | 0 |
