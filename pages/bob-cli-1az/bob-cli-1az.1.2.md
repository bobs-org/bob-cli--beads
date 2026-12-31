# Bead: bob-cli-1az.1.2 — Decline a record in bob

[Bead Pages](../README.md) / [bob-cli-1az.1](bob-cli-1az.1.md) / bob-cli-1az.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.2` · **Size:** medium
**Created:** 2026-12-30 14:44:47 EST · **Closed:** 2026-12-31 05:17:18 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

## Description

decline: add the no-record mark, bob questions decline, the relaxed close rule, and note edits that Obsidian can apply itself.

## Notes

[2026-12-31T10:16:56Z · bob-cli-1az.1.2] PROPOSED FOLLOW-UP: Flaky lib test native::notebooks::snapshot::tests::filing_fills_a_cold_cache_and_reads_edits_without_rewriting_it (added by bob-cli-1az.1.1, ffaf0708a) — failed once in a full sase tool run check (run 3213457fcf939e66e3c4af3b5697e22b, snapshot.rs:841, the invalid cache file was not rewritten), then passed in a full lib run, 60 runs alone and 20 runs beside the questions tests. Likely cause, read from the code and not reproduced: ob::try_admit_cache_write skips a cache write while another test thread holds the shared CACHE_WRITE_STATE mutex. The test should retry the load or use an injected admission.

[2026-12-31T10:17:02Z · bob-cli-1az.1.2] For the draft phase: the terminal refusal text still says a question becomes Done only after its answer is filed. The close rule already accepts a declined answer; only the wording is left, as the plan assigns it to draft. PROPOSED FOLLOW-UP: bob questions decline -d takes 70 ms p50 (target 60) when any change is queued, 30 ms with an empty queue; the extra 40 ms folds the conflict journal, the same cost bob-cli-1az.1.1 already recorded.

[2026-12-31T10:17:18Z · bob-cli-1az.1.2] Added the no-record mark, the declined state and close rule, bob questions decline, file --leave-note with guard and note_edit/id_edit, the check hint, docs, and the question-decline probe. Verified: fmt and clippy pass; every test passes on the final source, but no single gate run was green. Run 0d92f4b7 failed only the root help snapshot (fixed); run 3213457f passed the cli target (6203) and failed one lib test in an untouched file, which then passed in a full lib run (11810 passed) and is noted as a flake. docs-check and the 17 host-currency tests pass. Capture lanes pass the 20% p95 gate. decline -d p50 is 30 ms with an empty queue and 70 ms with a queued change, so the 60 ms target is missed in that case.

## Dependencies

- **Depends on:** [bob-cli-1az.1.1](bob-cli-1az.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1az.1.3](bob-cli-1az.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1az.1.4](bob-cli-1az.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.2/README.md) | [bob-cli-1az.1.2](bob-cli-1az.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6af63c3`](https://github.com/bobs-org/bob-cli/commit/6af63c33e6f84e818ba48b8ace49ed7dca2afdd4) | feat(questions): let a question close without a record | [bob-cli-1az.1.2](bob-cli-1az.1.2.md) | 2026-12-31 05:18:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-1az.1.3][2] | Prior phase notes that feed this one | 1 |
| read-by | [agent:bob-cli-1az.1.4][3] | Prior phase notes for the card phase | 2 |
| read-by | [agent:bob-cli-1az.1.7][4] | Check decline phase benchmarks | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
