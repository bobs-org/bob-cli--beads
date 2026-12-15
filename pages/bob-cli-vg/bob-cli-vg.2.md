# Bead: bob-cli-vg.2 — The bob ref reparent command

[Bead Pages](../README.md) / [bob-cli-vg](README.md) / bob-cli-vg.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8b.plan` · **Assignee:** `bob-cli-vg.2` · **Size:** large
**Created:** 2026-12-06 21:46:06 EST · **Closed:** 2026-12-07 02:02:32 EST
**Plan:** [202612/ref\_reparent\_residence\_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-vs][1] | Proposing phase: PROPOSED FOLLOW-UP note #1 asked for this skill update after the reparent command contract landed |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vs/README.md

<!-- sase:links:end -->

## Description

reparent-command: add the reference-addressed `bob ref reparent` facade over the Rust engine for live v2 and frontmatter-owned references, with batch, dry-run, JSON, same-parent repair, undo argv, completion, and docs.

## Notes

[2026-12-07T07:02:11Z · bob-cli-vg.2--1] PROPOSED FOLLOW-UP: Teach bob_ref the reparent command and specific birth parents — update the agent skill after the command contract lands.

[2026-12-07T07:02:32Z · bob-cli-vg.2--1] Shipped bob ref reparent for single and batch parent moves with guarded writes, live-task/embed/parent repairs, optional follow-up moves, structured archive refusal, completions, and docs. Gate repair: clippy denials in reparent/completion/residence, catalog exclusion of ref reparent until vg.3, grouped bob ref help snapshot. Verified: just docs-gen, just docs-check (449 passed, 1 optional skip), just check (fmt, clippy, workspace tests). Parent epic left open. PROPOSED FOLLOW-UP recorded for bob_ref skill; epic-symbols empty.

## Dependencies

- **Depends on:** [bob-cli-vg.1](bob-cli-vg.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vg.3](bob-cli-vg.3.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vg.4](bob-cli-vg.4.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.2.md) | [bob-cli-vg.2](bob-cli-vg.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`54e5f56`](https://github.com/bobs-org/bob-cli/commit/54e5f56fd93e2ec9cf40921188327c2083cbe5e4) | feat(ref): add safe reference reparent command | [bob-cli-vg.2](bob-cli-vg.2.md) | 2026-12-07 01:14:38 EST |
| bob-cli | [`1300db2`](https://github.com/bobs-org/bob-cli/commit/1300db265884d90c7d564972613cecb684c3ead5) | fix(ref): satisfy reparent check gate | [bob-cli-vg.2](bob-cli-vg.2.md) | 2026-12-07 02:03:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.2--1][1] | Confirm phase closed with follow-up note and remaining parent open | 1 |
| read-by | [agent:bob-cli-vg.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vg.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->
