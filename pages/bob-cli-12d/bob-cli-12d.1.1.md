# Bead: bob-cli-12d.1.1 — Make Bob report the tasks whose agents need Bryan

[Bead Pages](../README.md) / [bob-cli-12d.1](bob-cli-12d.1.md) / bob-cli-12d.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12d--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.md) · **Assignee:** `bob-cli-12d.1.1` · **Size:** medium
**Created:** 2026-12-22 00:06:35 EST · **Closed:** 2026-12-22 02:58:16 EST
**Plan:** [202612/agent\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_walk.md)

## Description

report: Add the read-only `a` family to `bob walks` in bob-cli as an additive top-level `agent_walk`, with its rule, label, shared vectors, client fixtures and docs.

## Notes

[2026-12-22T07:57:47Z · bob-cli-12d.1.1] Handoff for engine/walk/capture. Vectors: tests/fixtures/walks/agent-attention.json (A1-A16). Each step has the exact agent_walk object plus queue, the ]a order with path, line, group, winning link (no .md) and link_at (UTF-16 column of its [[). <config> in the A11 reason stands for the config path. Client golden with all five families lit: tests/fixtures/walks/walks-agents.json (A2 counts). Rule details the plan left open: #task must be a whitespace-separated word outside inline code; a link must name an exact file (no symlink or case variant); change_request only excludes returned runs (review, review_thin, failed), so a needs_you note still counts. Human output paints needs_you magenta (35;1) as the accent hue.

[2026-12-22T07:58:00Z · bob-cli-12d.1.1] Timing of read-only bob walks -f json on the live vault, release builds, 48 warmed runs each in ABBA blocks: before median 880 ms (min 699), after median 871 ms (min 768). File opens with a warm cache: 1137 before, 1152 after (14 linked agent notes and one config read), so no extra scan. The vault cache is keyed by executable, so alternating two binaries makes every run cold; compare them in blocks.

[2026-12-22T07:58:08Z · bob-cli-12d.1.1] PROPOSED FOLLOW-UP: docs/freshness.md still describes s attention as commitments > 0 — docs/walks.md and decisions:review-attention-follows-the-walk say it is on whenever walk > 0 (the paragraph on Dashboard freshness.reviewModel chips). Predates this phase.

[2026-12-22T07:58:16Z · bob-cli-12d.1.1] bob walks reports the additive agent_walk; walks[] stays s, w, b and schema stays 1. Vectors A1-A16 pass through the CLI (exact object, unchanged vault bytes) and at the rule (task, winning link, order). fmt, clippy with the gate flags, all 52 test binaries (5378 CLI and 10736 unit tests) and doctests passed; just docs-check and the docs tool tests passed. Then fast-forwarded over three capture-only commits and re-ran clippy and docs gen clean, not the tests. Live vault count matches an independent script: 7 to review. No timing change.

## Dependencies

- **Blocks:** [bob-cli-12d.1.2](bob-cli-12d.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-12d.1.4](bob-cli-12d.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-12d.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.1/README.md) | [bob-cli-12d.1.1](bob-cli-12d.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3768826`](https://github.com/bobs-org/bob-cli/commit/376882628f4d00a4125b5addd13573217fa809b1) | feat(walks): report tasks whose agents need Bryan | [bob-cli-12d.1.1](bob-cli-12d.1.1.md) | 2026-12-22 02:59:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-12d.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-12d.1.2][2] | See what the first phase delivered | 1 |
| read-by | [agent:bob-cli-12d.1.5][3] | Learn what landed before phase 5 reconciliation | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.5/README.md

<!-- sase:referenced-by:end -->
