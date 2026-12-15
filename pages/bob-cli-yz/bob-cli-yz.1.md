# Bead: bob-cli-yz.1 — Collapse %o and %a into one internal task-tag kind

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.1` · **Size:** medium
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 10:53:40 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-kind-unify: refactor(capture) with no grammar, wire, copy, or byte change. One DirectiveKind::TaskTag, ordered task_tags intents in place of the off_clock/agent_request booleans, one task_tag_policy.rs, one splice, and a static built-in tag table. Prove parity with byte-for-byte tests.

## Notes

[2026-12-15T15:51:47Z · bob-cli-yz.1] PROPOSED FOLLOW-UP: albums::prose_rules proptest an_accepted_write_breaks_nothing fails on clean master — `just check` lib tests found seed `cc d15588048ded03c04e8e13b45522473d39e52e5fcb10e60183ebd5896a280a27` (minimal input: start rows a..f seed with b `to_write fold memory`, edits {1: x to_write fold memory, 2: x to_write anchor memory}) panicking "b HostRequired" at src/native/albums/prose_rules.rs:1277; reproduced identically at base 2b6e14eb0 in a clean worktree with the same regression seed. Unrelated to capture (the module imports only capture_language::record_ref::wikilink). No existing bead tracks it; the regression file was not committed.

[2026-12-15T15:52:16Z · bob-cli-yz.1] VERIFIED: one DirectiveKind::TaskTag, ordered task_tags intents, task_tag_policy.rs (replaces offclock_policy.rs + agent_request_policy.rs), one splice loop in capture/plan.rs, static built-in table src/native/task_tags.rs. Parity: a 438-entry differential harness (capture-parse, capture-complete at two cursors, capture --dry-run, real capture + changed vault bytes; 117 %o/%a drafts x types/agent configs incl. agent signer, plus 31 completion drafts) is byte-identical between base 2b6e14eb0 and the refactor release builds. New tests/cli/capture/task_tags.rs pins full-line bytes for %o, %a, %o %a, %a %o on a frozen minute, exact grammar-49 refusal copy, and a full capture-parse payload; task_tag_policy unit tests pin every shape message for %o and %a. just check: fmt + clippy gate clean; all test binaries pass except albums::prose_rules an_accepted_write_breaks_nothing (proptest seed reproduces identically on clean base; PROPOSED FOLLOW-UP recorded). Bench (bench_capture A/B, release, 7-9 runs): parse-plain 6.4→6.6ms, parse-typed 9.1→8.7, complete-hash 10.5→10.9, complete-colon 164.8→174.4 then 163.9 vs 162.8 reversed, rewrite-alias 4.8→4.9, dry-run-plain 10.8→11.6 then 11.3 vs 11.0 reversed, dry-run-typed 20.7→21.9 then 21.1 vs 21.6 reversed — noise only.

[2026-12-15T15:53:40Z · bob-cli-yz.1] Closed by explicit `sase stitch create -B close` after create_commit landed cb3b647af ("refactor(capture): collapse %o and %a into one task-tag kind"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-yz.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-yz.2](bob-cli-yz.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.1/README.md) | [bob-cli-yz.1](bob-cli-yz.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cb3b647`](https://github.com/bobs-org/bob-cli/commit/cb3b647afb4e82dcc5d1435875287702396f4d0a) | refactor(capture): collapse %o and %a into one task-tag kind | [bob-cli-yz.1](bob-cli-yz.1.md) | 2026-12-15 10:53:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.1/README.md

<!-- sase:referenced-by:end -->
