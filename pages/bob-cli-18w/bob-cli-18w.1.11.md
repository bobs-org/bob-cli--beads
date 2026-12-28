# Bead: bob-cli-18w.1.11 — Glossary strand and decision records

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.11` · **Size:** small
**Created:** 2026-12-27 13:49:19 EST · **Closed:** 2026-12-27 22:57:49 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

memory: write the memory changes the approved decisions allow, checked against what actually shipped, and republish.

## Notes

[2026-12-28T02:45:30Z · bob-cli-18w.1.11] PROPOSED FOLLOW-UP: Keep old frontmatter acceptance scratch out of memory checks — on clean 747567317, sase memory init --check rejects four ignored .build/frontmatter-acceptance/clean-base.*/CLAUDE.md copies. Use a scratch directory outside the checkout for these fixtures.

[2026-12-28T02:49:25Z · bob-cli-18w.1.11] PROPOSED FOLLOW-UP: Quote the literal bank flag block link in the summary of decisions:flagged-bank-rows-link-to-flag-tasks — the clean base and regenerated roster both warn that [[<home>#^<id>|⚑]] is unresolved. Two other unchanged warnings in capture-sigils-say-where-what-how are already tracked by bob-cli-ga.

[2026-12-28T03:02:24Z · bob-cli-18w.1.11] PROPOSED FOLLOW-UP: Add Athena evidence to bob-cli-141 — docs-check timed out building Bob after ten minutes with athena-rustc-queue still reporting a wait at 540s. Setting BOB_BIN to the installed 941629f (only docs changed since) let the tutorial and media checks pass.

[2026-12-28T03:57:49Z · bob-cli-18w.1.11] Republished the six authorized strands and regenerated the glossary and decisions pages. Verified the three Nested Block ID aliases, five links, demote write, and partial supersessions including the existing birth-minute record. Matched the Rust and plugin implementations: both cards use Bob's demote planner, which shares source checks and requirement layout with merge. Isolated CLI trials verified exact return, case clashes, struck past Pomodoro refusal, previewed drops, cross-note renames and repaired links, and merge keeping the cancelled source IDs. Memory init --check passed with four ignored scratch copies temporarily isolated and restored. just docs-check passed with the code-equivalent installed Bob (450 tests), sase tool run check 2273778343448a566fdf69b3c7ac5627 passed (18,662 passed, 6 ignored), git diff --check clean, no epic symbols.

## Dependencies

- **Depends on:** [bob-cli-18w.1.3](bob-cli-18w.1.3.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.7](bob-cli-18w.1.7.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.9](bob-cli-18w.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.11/README.md) | [bob-cli-18w.1.11](bob-cli-18w.1.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7aece58`](https://github.com/bobs-org/bob-cli/commit/7aece5868d9bd748176ef9385430ed2528e9b045) | docs(memory): explain nested block IDs and how demotion preserves links | [bob-cli-18w.1.11](bob-cli-18w.1.11.md) | 2026-12-27 22:59:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.11][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.11/README.md

<!-- sase:referenced-by:end -->
