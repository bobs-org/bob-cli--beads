# Bead: bob-cli-17y.1.2 — Recipe highlighting and read-only arming checks

[Bead Pages](../README.md) / [bob-cli-17y.1](bob-cli-17y.1.md) / bob-cli-17y.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.2` · **Size:** medium
**Created:** 2026-12-26 13:23:44 EST · **Closed:** 2026-12-26 14:37:51 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

## Description

recipe_check: expose safe arming checks for a desktop that does not own dispatch in sase-bob preview, and add the bob-sase API for recipe highlighting and unknown macros.

## Notes

[2026-12-26T19:37:34Z · bob-cli-17y.1.2] PROPOSED FOLLOW-UP: bob-cli just docs-check fails on master since d345828de — docs/develop/decisions.md was not regenerated after decisions:walk-landings-take-half-a-second was added. Regenerating it then fails the published URLs gate, because that record cites docs/develop/profiler.md, which lives in bob-plugins and has no page at /develop/profiler/. Every other docs gate passes with the drift step skipped. No open bead found for it.

[2026-12-26T19:37:39Z · bob-cli-17y.1.2] PROPOSED FOLLOW-UP: sase-bob main is red before this change — the same 95 tests (51 failed, 44 errors in test_harvest, test_reactions, test_macro_workflow and test_draft) fail on clean 392f904 with sase and sase-core built from master. Research and planning swarm cases dominate; bob-cli-11a already tracks the research_swarm part, but it names only three tests.

[2026-12-26T19:37:45Z · bob-cli-17y.1.2] For compose: check() resolves with state ok or unavailable and never rejects; unavailable means nothing was checked. Issue severity is the word error or warning, and unknown_macro is a warning, so test the code. paint() adds class bob-sase-recipe and leaves the font size to the host. In preview, modes[mode].arming stays refused for an unknown machine and when Bob lists no configured machines. The installed sase-bob on each host needs updating before arming appears.

[2026-12-26T19:37:51Z · bob-cli-17y.1.2] sase-bob: modes[mode].arming added to preview JSON, documented and tested for owner, non-owner, unknown and unconfigured machines; a blocked task, private source, public or unknown store and disabled mode behind wrong_machine are named. sase tool run check: lint and mypy clean, new tests pass, and all 95 failures also fail on the clean base. bob-sase 0.5.0: api.recipes v1 paint and check. npm unit suite passes after raising the bob-sase bundle ceiling (137597 to 144774 bytes), perf 74/74, validate 15/15, real sase lsp test and the full real-Obsidian sase run pass in both themes. docs:check passes except the decisions.md drift already on master. Deployed with bob plugins sync -p bob-sase.

## Dependencies

- **Blocks:** [bob-cli-17y.1.4](bob-cli-17y.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.2/README.md) | [bob-cli-17y.1.2](bob-cli-17y.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b7a3d8d`](https://github.com/bobs-org/bob-plugins/commit/b7a3d8d133321bcadbc2535f855c0eeaba70c0c8) | feat(bob-sase): paint and check a recipe that is in no note yet | [bob-cli-17y.1.2](bob-cli-17y.1.2.md) | 2026-12-26 14:38:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17y.1.2][1] | Confirm the close and notes landed | 2 |
| read-by | [agent:bob-cli-17y.1.4][2] | See what the highlighting phase landed | 2 |
| read-by | [agent:bob-cli-17y.1.5][3] | See what sibling phases landed and noted | 1 |
| read-by | [agent:bob-cli-17y.1.6][4] | Sibling phase notes for the linked phase | 1 |
| read-by | [agent:bob-cli-17y.1.7][5] | Sibling phase notes for docs and proof phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md

<!-- sase:referenced-by:end -->
