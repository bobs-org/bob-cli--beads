# Bead: bob-cli-lj.5 — Bank Period Charts docs and vocabulary

[Bead Pages](../README.md) / [bob-cli-lj](README.md) / bob-cli-lj.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.4m.linker.w0` · **Assignee:** `bob-cli-lj.5` · **Size:** small
**Created:** 2026-11-14 09:39:38 EST · **Closed:** 2026-11-14 14:55:40 EST
**Plan:** [202611/bank\_period\_charts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bank_period_charts.md)

## Description

docs: document the behavior contract and config in bob-cli and plugin docs, apply only the accepted memory decisions, and record follow-up proposals.

## Notes

[2026-11-14T19:54:42Z · bob-cli-lj.5] PROPOSED FOLLOW-UP: re-scope bob-cli-ku now that a week-note money view has shipped as Bank Period Charts; comparisons, typicals, payees, per-row drilldown, and Stats/Mac surfaces stay gated

[2026-11-14T19:55:00Z · bob-cli-lj.5] PROPOSED FOLLOW-UP: per-account coverage quality object for Bank Period Charts, since the coverage envelope is not proof of gap-free history

[2026-11-14T19:55:15Z · bob-cli-lj.5] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md is over the reference word budget (6003/6000) on the clean base tree, so just docs-check stays red independent of this phase

[2026-11-14T19:55:40Z · bob-cli-lj.5] Docs phase done: Bank period charts section in docs/bank.md, badge-adjacent sentences in docs/periods.md and docs/stats.md, stats.bank_period in configuration.md, Bank Period Charts section in plugin docs/bob-ledger-tools.md. No memory edits (both decisions answered no by reviewer). just docs-check and plugin docs:check pass except pre-existing json-outputs.md word-budget failure verified on clean tree; bob plugins sync ok; inventory check ok

## Dependencies

- **Depends on:** [bob-cli-lj.4](bob-cli-lj.4.md) ✓ · ⧖ 2026-11-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-lj.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-lj.5/README.md) | [bob-cli-lj.5](bob-cli-lj.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e221958`](https://github.com/bobs-org/bob-cli/commit/e221958e5dab8733b04d067f754724cd7f11f2de) | docs(bank): document Bank Period Charts panel and stats.bank\_period | [bob-cli-lj.5](bob-cli-lj.5.md) | 2026-11-14 14:58:14 EST |
| bob-plugins | [`bob-plugins@5672727`](https://github.com/bobs-org/bob-plugins/commit/56727271d9edb143a616d2a2b5e777d4af28a87e) | docs(ledger-tools): document Bank Period Charts panel | [bob-cli-lj.5](bob-cli-lj.5.md) | 2026-11-14 14:59:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lj.5][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-lj.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lj.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lj.land/README.md

<!-- sase:referenced-by:end -->
