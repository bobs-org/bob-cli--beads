# Bead: bob-cli-13r.1.14 — Let a bead require an answer before a done close

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.14

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.14` · **Size:** medium
**Created:** 2026-12-22 20:33:29 EST · **Closed:** 2026-12-23 02:44:09 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

bead-gate: add the per-bead answer requirement and the answer receipt to sase-core and sase, checked in all three done-close paths.

## Notes

[2026-12-23T06:20:35Z · bob-cli-13r.1.14] PROPOSED FOLLOW-UP: sase-core full check fails when its checkout is nested under bob-cli — clippy walks up and finds bob-cli clippy.toml, whose rules fail untouched files (macro_catalog/tests/snippets.rs, catalog_cache.rs). Setting CLIPPY_CONF_DIR to an empty directory matches CI. A clippy.toml in sase-core would fix it for every nested checkout.

[2026-12-23T06:20:43Z · bob-cli-13r.1.14] PROPOSED FOLLOW-UP: sase-core flake agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode — it compares two wall-clock times (22.1ms warm against 20.0ms cold) and failed one full check under host load, then passed 3 of 3 alone and in the next full check on the same tree. No existing flake bead was found.

[2026-12-23T06:20:49Z · bob-cli-13r.1.14] PROPOSED FOLLOW-UP: test_publication_without_target_warns_but_keeps_primary_successful fails in the sase full check from this long checkout path — already tracked by bob-cli-jn, so it needs a +1 there and no new bead.

[2026-12-23T06:20:55Z · bob-cli-13r.1.14] For bob-cli-13r.1.15: create the bead with BeadProject.create(..., close_requires_answer=True) and put the answer command in its description, because the refusal points there. Record the receipt with record_return(..., answer_digest="sha256:<64 lowercase hex>") or `sase bead return -a DIGEST`. Detect support with hasattr(Issue, "close_requires_answer"). A partial or declined return passes without a receipt, and a later return without one keeps the earlier receipt.

[2026-12-23T07:44:09Z · bob-cli-13r.1.14--1] Verified both halves. sase-core c0cf2675 is on origin/master with its full check green, and sase pins it in sase-core-revision.txt. The sase half is committed by this run's finalizer. In sase, all 22 static stages of check pass on 93ebcb354f plus this change. The full test lane ran on 297536e1b4 plus this change: 31,225 passed and 1 failed, test_publication_without_target_warns_but_keeps_primary_successful, which is bob-cli-jn (Rich wraps the long checkout path). After moving to 93ebcb354f, the bead, finalizer, completion, stats and upstream-changed tests pass. The stages were run side by side, not through one 'sase tool run check'. A done close now needs an answer receipt on beads created with close_requires_answer, in all three close paths and in the pre-commit check.

## Dependencies

- **Blocks:** [bob-cli-13r.1.15](bob-cli-13r.1.15.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13r.1.14.md) | [bob-cli-13r.1.14](bob-cli-13r.1.14.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13r.1.14--1][1] | Resume: need notes and remaining sase steps | 2 |
| read-by | [agent:bob-cli-13r.1.15][2] | Upstream dependency of require-answer: what landed and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13r.1.14.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.15/README.md

<!-- sase:referenced-by:end -->
