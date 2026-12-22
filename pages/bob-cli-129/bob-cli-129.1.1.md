# Bead: bob-cli-129.1.1 — Make Bob report Today link excess

[Bead Pages](../README.md) / [bob-cli-129.1](bob-cli-129.1.md) / bob-cli-129.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.md) · **Assignee:** `bob-cli-129.1.1` · **Size:** medium
**Created:** 2026-12-21 21:58:32 EST · **Closed:** 2026-12-21 22:49:16 EST
**Plan:** [202612/today\_walk\_attention.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md)

## Description

report: Share the saved TODAY budget projection across the walk report and idle agenda. Pin the additive contract, parity vectors, fixtures, help and docs in bob-cli.

## Notes

[2026-12-22T03:48:55Z · bob-cli-129.1.1] PROPOSED FOLLOW-UP: just docs-check is red on clean master d68ca210, two independent causes — (1) lint: mounted bob-plugins pages docs/reference/plugins/bob-ledger-tools.md (6029 words) and bob-navigation-hotkeys.md (6026 words) exceed the 6000-word cap, reproduced in a clean worktree of the base; trim them in bob-plugins (phase bob-cli-129.1.2 edits both pages and will add words). (2) published URLs: the decision record behind docs/develop/decisions.md "Evidence: plan:202612/task_picker_closed_scope.md" cites docs/block-id-prompt.md, which does not exist; the text is already in the committed base page. See also the docs-check follow-up notes on bob-cli-122.2 and bob-cli-122.5.

[2026-12-22T03:49:02Z · bob-cli-129.1.1] Client fixtures for phases 2-4: tests/fixtures/walks/today-attention.json (T1-T7 as step-by-step vaults with the exact today_walk object), tests/fixtures/capture_pomodoros/agenda-today-over.json plus the matching tests/fixtures/walks/walks-today-over.json (T8, all four families lit, 4/2 links). walks-clear.json, walks-all.json and walks-bank-unavailable.json are unchanged three-family compatibility inputs. just docs-gen also refreshed docs/develop/decisions.md and docs/reference/glossary.md from memory notes that were already committed; no memory note was edited.

[2026-12-22T03:49:16Z · bob-cli-129.1.1] bob walks reports t as today_walk (walks array unchanged at s,w,b, schema 1) and capture-pomodoros --tasks emits the identical object only when today's links exceed the cap; one Rust projection from the plan_budget meter. Verified: fmt and just lint pass; full workspace tests pass (lib 10671, cli 5352, every other binary, doctests), run as parallel groups equal to just check; T1-T8 vectors agree across walks, agenda and bob plan, with byte-equal objects and unchanged vault bytes. Real CLI at 12/10 prints 'Today: 12/10 links · 2 over limit', at 10/10 it is calm and the agenda omits the key. On the live vault s/w/b matched the old binary exactly. just docs-gen is current; just docs-check itself exits 1 on lint and one published URL, both already on master and noted as follow-ups; every other docs stage and all docs unit tests pass.

## Dependencies

- **Blocks:** [bob-cli-129.1.2](bob-cli-129.1.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-129.1.3](bob-cli-129.1.3.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-129.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.1/README.md) | [bob-cli-129.1.1](bob-cli-129.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`55bf149`](https://github.com/bobs-org/bob-cli/commit/55bf1493ee4c767cce0453f3bdd04b0b703325f5) | feat(walks): report Today link excess to both walk clients | [bob-cli-129.1.1](bob-cli-129.1.1.md) | 2026-12-21 22:50:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-129.1.2][2] | Need the dependency phase's landed contract and notes | 1 |
| read-by | [agent:bob-cli-129.1.4][3] | Need the notes and results of the earlier phases to verify parity | 1 |
| read-by | [agent:bob-cli-12c.1.1][4] | Check its docs-check follow-up note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12c.1.1/README.md

<!-- sase:referenced-by:end -->
