# Bead: bob-cli-2f.3 — Split src/native/capture\_language.rs

[Bead Pages](../README.md) / [bob-cli-2f](README.md) / bob-cli-2f.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.2u` · **Assignee:** `bob-cli-2f.3` · **Size:** large
**Created:** 2026-09-28 16:49:29 EDT · **Closed:** 2026-09-28 18:05:03 EDT
**Plan:** [202609/split\_largest\_rust\_files.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/split_largest_rust_files.md)

## Description

split-capture-language: split the pure capture grammar into model, draft/item parsing, token parsers, markers, editor parse, completion, rewrite, and split unit tests, each file at most 1500 lines.

## Notes

[2026-09-28T22:03:15Z · bob-cli-2f.3] @/tmp/bead_note.txt -r Record verification for split_capture_language implementation

[2026-09-28T22:05:03Z · bob-cli-2f.3] Closed by explicit `sase stitch create -B close` after create_commit landed e73900e ("refactor(capture): split capture_language grammar into focused modules"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-2f.3` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-2f.2](bob-cli-2f.2.md) ✓ · ⧖ 2026-09-28
- **Blocks:** [bob-cli-2f.4](bob-cli-2f.4.md) ✓ · ⧖ 2026-09-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2f.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2f.3.md) | [bob-cli-2f.3](bob-cli-2f.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e73900e`](https://github.com/bobs-org/bob-cli/commit/e73900e386cdbf3235ac1f9ab9e1be147e13b09a) | refactor(capture): split capture\_language grammar into focused modules | [bob-cli-2f.3](bob-cli-2f.3.md) | 2026-09-28 18:04:43 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2f.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2f.land/README.md

<!-- sase:referenced-by:end -->
