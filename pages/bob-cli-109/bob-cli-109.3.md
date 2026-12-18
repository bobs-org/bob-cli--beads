# Bead: bob-cli-109.3 — past\_record dry-run offer table

[Bead Pages](../README.md) / [bob-cli-109](README.md) / bob-cli-109.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.3` · **Size:** medium
**Created:** 2026-12-16 15:56:07 EST · **Closed:** 2026-12-17 09:09:46 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

## Description

took-offer: add the additive past_record object to !note:id dry runs (capability flag, eligibility reason, slot table with per-digit verdicts, answers, teaching copy, gap annotations, ribbon beads, default, manual draft), golden-test every answer against -T, and bench the dry-run lane.

## Notes

[2026-12-17T14:09:46Z · bob-cli-109.3] past_record dry-run offer lands: per-item offer on whole-item !note:id dry runs (eligibility reason or full slot table with per-digit verdicts/answers/windows/manuals, trim teaching, gap notes, ribbon beads, default), golden-tested against -T and manual drafts, docs in json-capture.md/capture.md, bench numbers in capture-performance.md. Verified: 7 took_offer tests, 2578 capture CLI tests, 10324 lib tests, full clippy gate, fmt, docs-check. Also repaired two 109.2 leftovers blocking compile/trim: TookSettleInput capture-state wiring and Trimmed block refs for -T trims. Bench: new lane paired +41-66% debug scratch (design-mandated per-candidate planner cost); existing bench lanes provably unaffected; Mac p95 owed.

## Dependencies

- **Depends on:** [bob-cli-109.2](bob-cli-109.2.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-109.4](bob-cli-109.4.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-109.6](bob-cli-109.6.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.3/README.md) | [bob-cli-109.3](bob-cli-109.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6b29097`](https://github.com/bobs-org/bob-cli/commit/6b290975028ed385a898778498b9b2692cb880e9) | feat(capture): add past\_record offer for dry-run whole-item closes | [bob-cli-109.3](bob-cli-109.3.md) | 2026-12-17 09:54:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.3][1] | Need phase scope and design file | 2 |
| read-by | [agent:bob-cli-109.6.1.land][2] | Check whether the CLI dry-run offer promises to withhold per-item past_record in a mixed batch | 1 |
| read-by | [agent:bob-cli-109.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md

<!-- sase:referenced-by:end -->
