# Bead: bob-cli-w6.3 — bob-cli \`ref\_parent\_required\` planner refusal

[Bead Pages](../README.md) / [bob-cli-w6](README.md) / bob-cli-w6.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8t.plan.md) · **Assignee:** `bob-cli-w6.3` · **Size:** medium
**Created:** 2026-12-09 09:34:13 EST · **Closed:** 2026-12-09 18:22:59 EST
**Plan:** [202612/require\_ref\_capture\_parent\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)

## Description

ref-refusal: refuse the whole batch in the capture planner when a ref item would queue a job with a default parent source. Emit the fixed `ref_parent_required` JSON payload, invert the bare-URL happy-path tests, update the capture/ref docs and clap help, and ship as `feat(capture)!` on the train.

## Notes

[2026-12-09T23:22:32Z · bob-cli-w6.3] PROPOSED FOLLOW-UP: docs-check budget overages pre-exist on clean base (configuration.md 6031, json-outputs.md 6042 words, cap 6000); current tree keeps same failing set (configuration 6031, json-outputs 6052) — needs a docs budget pass or cap adjustment

[2026-12-09T23:22:59Z · bob-cli-w6.3] ref_parent_required planner refusal live: whole-batch exit-2 refusal with fixed JSON payload (items/item/url/display/verdict/line/insert_at, null for templates); splicing @route at insert_at re-queues. Verified: 32/32 capture::r#ref green, 2455/2455 capture:: green, 80/80 ref+template+open_notes green on final tree; clippy clean; dry-run-link bench before 2619.6ms p50 / after 2538.4ms p50 (both debug, ~3% faster, no 20% regression). Docs+capture help updated; docs-gen regenerated cli reference. docs-check still red only on pre-existing budget overages (configuration, json-outputs — same failing set as clean base, noted as follow-up). Changes uncommitted for land agent as feat(capture)!.

## Dependencies

- **Depends on:** [bob-cli-w6.2](bob-cli-w6.2.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.3/README.md) | [bob-cli-w6.3](bob-cli-w6.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5e5a1b0`](https://github.com/bobs-org/bob-cli/commit/5e5a1b0dbbfaa43742c88079600e67c88da4055d) | feat(capture)!: refuse queued references without a named parent | [bob-cli-w6.3](bob-cli-w6.3.md) | 2026-12-09 18:24:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w6.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-w6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.land.md

<!-- sase:referenced-by:end -->
