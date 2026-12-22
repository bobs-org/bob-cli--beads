# Bead: bob-cli-11y.1 — bob-cli relation closed scope, vectors, and contract docs

[Bead Pages](../README.md) / [bob-cli-11y](README.md) / bob-cli-11y.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.1` · **Size:** medium
**Created:** 2026-12-21 10:35:44 EST · **Closed:** 2026-12-21 11:25:19 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

## Description

cli-relation-closed: `~` / `~~` `-C` order newest close first with additive `closed` / `closed_at`. `~~ -C` admits editable closed living-note sources. Add closed-scope parity vectors, the Task picker scope docs section, and bench.

## Notes

[2026-12-21T16:24:57Z · bob-cli-11y.1] PROPOSED FOLLOW-UP: (( -O capture-complete payload is 309725 bytes vs the 300 KB budget (identical on the clean-tree before binary; 665 rows) — trim or raise the budget, do not treat as a regression of this phase

[2026-12-21T16:25:19Z · bob-cli-11y.1] Verified ~ / ~~ -C uses order_closed_for_picker (newest close first, #hide last) with additive closed/closed_at; ~~ -C keeps editable living-note Done/Cancelled sources and omits done/, daily notes, and read-only files. Flagless/-O JSON omits the new fields. Shared vectors closed-scope-order and closed-scope-score-first pass; capture-complete relations unit tests, CLI dry-run ~~work:closed-id, wikilink -C/-O/-L -T -C, just docs-gen, and just docs-check all pass. Bench A/B on ~/bob (2 runs): ~ -C 6073 rows 2.90MB after vs 2.76MB before; ~~ -C 763 rows 374KB after vs 5310 rows 2.38MB before (CS7 omit); (( -O 665 rows 309725 bytes both binaries (over 300KB, identical on base — proposed follow-up). schema_version stays 1. Did not change & / dependency_candidates, bob-plugins, or decisions:task-pickers-toggle-closed-with-cmd-x.

## Dependencies

- **Blocks:** [bob-cli-11y.2](bob-cli-11y.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11y.5](bob-cli-11y.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.1/README.md) | [bob-cli-11y.1](bob-cli-11y.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c06fb5b`](https://github.com/bobs-org/bob-cli/commit/c06fb5b2e7037703bce80f2e7e9340f0dcb83007) | feat(capture): order ~ / ~~ -C newest close first with closed fields | [bob-cli-11y.1](bob-cli-11y.1.md) | 2026-12-21 11:26:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.1][1] | Need the phase scope, design file, notes, and DECISIONS before implementing | 4 |
| read-by | [agent:bob-cli-11y.8][2] | Sibling phase outcomes for the docs sweep | 1 |
| read-by | [agent:bob-cli-11y.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md

<!-- sase:referenced-by:end -->
