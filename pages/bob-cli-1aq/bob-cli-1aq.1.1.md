# Bead: bob-cli-1aq.1.1 — Agent IDs and their rank in bob

[Bead Pages](../README.md) / [bob-cli-1aq.1](bob-cli-1aq.1.md) / bob-cli-1aq.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.md) · **Assignee:** `bob-cli-1aq.1.1` · **Size:** medium
**Created:** 2026-12-30 01:12:41 EST · **Closed:** 2026-12-30 07:36:30 EST
**Plan:** [202612/bead\_task\_search.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bead_task_search.md)

## Description

core: write the contract and shared vectors, collect each task's agent IDs from its line and the agent notes, send agent_ids on searchable task rows in completion and capture replies, and rank them in bob's own search.

## Notes

[2026-12-30T12:33:03Z · bob-cli-1aq.1.1] PROPOSED FOLLOW-UP: The Open-first `((` payload is over its 300 KB budget — `capture-complete -O "(("` was 351,604 bytes for 744 rows on the clean base 6a5b0d2c3 (vault snapshot of 2026-12-30), and `agent_ids` adds 1,556. Vault growth caused it, so the rows need trimming or the budget needs revisiting.

[2026-12-30T12:33:23Z · bob-cli-1aq.1.1] PROPOSED FOLLOW-UP: A Move dry run is far over the 150 ms preview budget — `Make packet @sase^x@` with `- ^^` takes 10 to 11 s on Apollo, and about 3.6 s from cash.md. The clean base 6a5b0d2c3 measures the same, so this phase did not cause it.

[2026-12-30T12:33:37Z · bob-cli-1aq.1.1] PROPOSED FOLLOW-UP: `^sase-281.1.3` opens no picker — the solo `^` token refuses `.`, so a child bead ID cannot be typed there (`^sase-281--review` works, and `&sase-281.1.3` works). The plan kept `grammar` unchanged, so this phase left it. The Mac filters `^` rows locally and may not be affected.

[2026-12-30T12:36:30Z · bob-cli-1aq.1.1] Verified: `sase tool run check` passed (fmt, clippy, every test) and `just docs-check` passed. tests/fixtures/task_agent_ids/vectors.json holds ids, ranks, and an added orders list for the mixed-term cases; bob's tests run all three. tests/task_agent_ids_cache.rs covers 21 picker variants: agent_ids present, sase-281 ranked ahead of title decoys, cold/warm/uncached output identical, an agent-note-only edit, a damaged and a removed note, and a vault without agents. On the real vault, typing sase-281 in ((, :, &, ~, +, ! and Go To Tasks lists [[sase#^q-queue-4x-cap]] first, and empty-query replies match the old binary byte for byte once agent_ids is removed. Speed: Apollo release A/B is in docs/develop/capture-performance.md; the largest controlled p95 rise is 13%. No Mac measurement was made, so Mac acceptance is still open. The Open-first (( payload was over 300 KB before this change (351,604 bytes, now 353,160); see the follow-up notes. The decision record is left to phase closed_count.

## Dependencies

- **Blocks:** [bob-cli-1aq.1.2](bob-cli-1aq.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1aq.1.3](bob-cli-1aq.1.3.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1aq.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.1/README.md) | [bob-cli-1aq.1.1](bob-cli-1aq.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3e40f4e`](https://github.com/bobs-org/bob-cli/commit/3e40f4ec4b8f6939942443e81f9c11ff1abb6489) | feat(capture): find a task by its agent or bead in every picker | [bob-cli-1aq.1.1](bob-cli-1aq.1.1.md) | 2026-12-30 07:39:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-1aq.1.2][2] | See what phase 1 landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.2/README.md

<!-- sase:referenced-by:end -->
