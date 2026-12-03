# Bead: bob-cli-t1.3 — Linearize the mention scan and scope mention mirrors to the edit

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.3` · **Size:** medium
**Created:** 2026-12-02 09:13:15 EST · **Closed:** 2026-12-02 10:39:22 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mentions: compute per-file derivations once in task_relations/mentions.rs (comment spans, target block-ID counts, malformed Depends-On owners) and fences once per note in dependency_graph. Scan only written notes as mention sources, and skip mention mirrors when the edit provably cannot change a mention pair. Prove it with byte-identical goldens, reconcile parity, and N-vs-4N scaling guards.

## Notes

[2026-12-02T15:39:05Z · bob-cli-t1.3] Athena release A/B (old installed bob vs new release, BOB_DIR=~/bob, 5 runs, warmup 1): dry-run-link old p50 170.5ms/p95 224.4ms bytes 1783 -> new p50 94.7ms/p95 125.0ms bytes 1783 identical; dry-run-typed old 71.8/90.2 bytes 1298 -> new 44.2/48.5 identical; complete-at old 182.2/193.6 bytes 19485 -> new 184.4/186.8 identical; dry-run-plain/parse-plain/parse-link unchanged within noise, bytes identical. Full A/B across all lanes impossible: installed bob predates backslash Go To break a5d1823b, complete-slash drafts differ. Mac numbers owed: roost not found on athena, Mac re-run stays with accept.

[2026-12-02T15:39:09Z · bob-cli-t1.3] PROPOSED FOLLOW-UP: just docs-check lint budgets pre-existing (docs/develop/plugins/validation.md 9268w cap 8000, docs/reference/capture-syntax.md 6056w cap 6000) fail on this tree; unrelated to mentions.

[2026-12-02T15:39:14Z · bob-cli-t1.3] PROPOSED FOLLOW-UP: cargo test --lib shows 2 capture_language failures after unblocking the pre-existing draft.rs compile break (missing tokens import from c4ae66b4, fixed here to verify): alias_tip sigil_alias_tip_proves_each_positive_row and rewrite rewrite_draft_expands_backslash_directive_alias; likely owned by bob-cli-sz backslash Go To work.

[2026-12-02T15:39:22Z · bob-cli-t1.3] Linearized mention scan (per-file comment spans, memoized block-ID counts, one-pass malformed owners), per-note dependency_graph split/fence, source-restricted mirror scan with edit-scope short-circuit and exact-target narrow index, fixed linked_from_mentions default comment. Verified: mention vectors + reconcile parity pass, 3 N-vs-4N scaling guards pass (<6x), dry-run-link bytes identical with 44% p50 drop on athena, docs-gen clean, fmt clean, lib gate clean. Pre-existing docs-check budgets and 2 capture_language sigil tests recorded as follow-ups; Mac re-run owed to accept.

## Dependencies

- **Depends on:** [bob-cli-t1.1](bob-cli-t1.1.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.5](bob-cli-t1.5.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.6](bob-cli-t1.6.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.3/README.md) | [bob-cli-t1.3](bob-cli-t1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4c25ad6`](https://github.com/bobs-org/bob-cli/commit/4c25ad6d1821ea47e5b4a1a1004fdafcb769a572) | perf(capture): scale mention scan and dependency graph linearly | [bob-cli-t1.3](bob-cli-t1.3.md) | 2026-12-02 10:40:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.3/README.md

<!-- sase:referenced-by:end -->
