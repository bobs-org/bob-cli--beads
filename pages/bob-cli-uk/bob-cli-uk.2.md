# Bead: bob-cli-uk.2 — \`bob albums update\` reads and writes descriptions, byte-safe and undoable

[Bead Pages](../README.md) / [bob-cli-uk](README.md) / bob-cli-uk.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.2` · **Size:** medium
**Created:** 2026-12-05 12:35:00 EST · **Closed:** 2026-12-05 14:42:27 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

## Description

update_ops: accept `description` on choice.add, field.add choices, choice.set, and field.set; patch YAML spans in place; fix parent-clear compaction; make every inverse restore descriptions exactly.

## Notes

[2026-12-05T19:41:55Z · bob-cli-uk.2--2] PROPOSED FOLLOW-UP: Remove the stale group_records import in src/native/highlights_ref/note_snapshot/album.rs; just check failed with this unused-import error in run 2kwmsnjvy3ps and the same error reproduced against the clean parent in run c8h6hn0ppcm0.

[2026-12-05T19:42:27Z · bob-cli-uk.2--2] Verification: just check failed in run 2kwmsnjvy3ps on the implementation tree; just lint reproduced the same unused group_records import error at src/native/highlights_ref/note_snapshot/album.rs:24 on the clean parent in run c8h6hn0ppcm0. The baseline failure is recorded above as a proposed follow-up. sase bead epic-symbols reported no --epic-symbol entries for this phase.

## Dependencies

- **Depends on:** [bob-cli-uk.1](bob-cli-uk.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.10](bob-cli-uk.10.md) ◐ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.9](bob-cli-uk.9.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uk.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uk.2.md) | [bob-cli-uk.2](bob-cli-uk.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0e2ad1c`](https://github.com/bobs-org/bob-cli/commit/0e2ad1c62f8d77da8f97af3721a3b1c2e1658e97) | feat(albums): support descriptions in schema updates | [bob-cli-uk.2](bob-cli-uk.2.md) | 2026-12-05 14:21:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.land][1] | Check whether uk.2 knows its choice description test fails in uj landing just check | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md

<!-- sase:referenced-by:end -->
