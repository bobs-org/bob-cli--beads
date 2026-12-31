# Bead: bob-cli-1az.1.7 — Roll out, time it on the Mac, and record the rule

[Bead Pages](../README.md) / [bob-cli-1az.1](bob-cli-1az.1.md) / bob-cli-1az.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1az.md) · **Assignee:** `bob-cli-1az.1.7` · **Size:** small
**Created:** 2026-12-30 14:44:48 EST · **Closed:** 2026-12-31 08:38:28 EST
**Plan:** [202612/fast\_question\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fast_question_close.md)

## Description

prove: check every host, sync the plugins, publish before and after timings, finish the guide, and update memory if approved.

## Notes

[2026-12-31T13:31:09Z · bob-cli-1az.1.7] PROPOSED FOLLOW-UP: ci_build test_progress_row_is_replaced_by_the_result fails when NO_COLOR=1 is set — scripts/lib/ci_build/tests/test_install.py asserts ANSI color codes on the checkmark without clearing NO_COLOR in the test env; passes immediately with env -u NO_COLOR (reproduces on clean master).

[2026-12-31T13:38:28Z · bob-cli-1az.1.7] Rolled out CI bob 0.10.0+391.g896af0d to hypnos (BOB_INSTALL_FROM=ci just install) and ran bob plugins sync on athena, apollo, and hypnos. Verified scripts/dev/bob-host-currency passes on all three hosts for probes question-decline and question-draft-decline plus markers bob-ledger-tools=bob-question-root-v1, bob-ledger-tools=bob-question-note-edit-v1, and task-status-cycler=bob-question-close-v1. Benchmarked question form, filing, decline -d, !note:id previews (1 queued change and empty queue), and the 8 bench_capture controls (plus 40-pair randomized recheck on complete-caret and dry-run-link) on hypnos scratch clones (e013df2 vs 896af0d, 10,042 Markdown files): form p50 785.3->128.8 ms (-83.6%), filing 1159.3->179.6 ms (-84.5%), decline -d 43.5 ms (30.0 ms empty queue), answered preview 882.8->339.1 ms (-61.6%), - record:: no 266.2 ms; all 8 capture controls pass the 20% p95 gate. Published Mac numbers alongside Athena's CLI and real-Obsidian numbers in docs/develop/capture-performance.md with Mac Obsidian estimates kept separate. Updated docs/guides/ask-a-question.md with when to skip a record and Ctrl+D / Control-D / - record:: no / bob questions decline. Applied authorized memory edits (glossary:question-task and partial-supersession note on decisions:questions-file-before-done; left decisions:questions-can-close-without-a-record untouched per record_rule=no), ran sase memory init and bob-docs gen. Verified just docs-check (450/450 tests, strict Zensical build, lychee 130,478 OK / 0 errors, generated drift clean), cargo fmt --check, no epic symbols, and script tests (noting pre-existing ci_build NO_COLOR=1 test failure as a PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [bob-cli-1az.1.5](bob-cli-1az.1.5.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [bob-cli-1az.1.6](bob-cli-1az.1.6.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1az.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md) | [bob-cli-1az.1.7](bob-cli-1az.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`80c8376`](https://github.com/bobs-org/bob-cli/commit/80c8376888eba0912b1c3aa86e49973665b64921) | docs(questions): publish Mac rollout timings, update guide, and update memory | [bob-cli-1az.1.7](bob-cli-1az.1.7.md) | 2026-12-31 08:39:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1az.1.7][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.7/README.md

<!-- sase:referenced-by:end -->
