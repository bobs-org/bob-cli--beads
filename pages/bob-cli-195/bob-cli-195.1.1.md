# Bead: bob-cli-195.1.1 — The label setting, the rule, and its shared test vectors

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.1` · **Size:** medium
**Created:** 2026-12-27 23:04:02 EST · **Closed:** 2026-12-28 00:53:41 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

rule: add relations.close_after_labels, the shared replacement follower, a pure planner that decides which waiting tasks close or stay open and why, the close_after vectors, and docs section 25. Nothing calls the planner yet, and nothing changes for a vault without the setting.

## Notes

[2026-12-28T05:53:41Z · bob-cli-195.1.1] Implemented relations.close_after_labels, the shared replacement traversal, task_complete::close_after::plan on staged notes, wording, vectors and §25. No production caller in this phase. SASE check 08bf685158738861b609fe6e4213f365 passed (18,668 tests, 6 ignored), including all 52 planner and 13 configuration cases, CLI regressions and unchanged agent_waits vectors. just docs-check passed with this build's BOB_BIN (449 passed, 1 skipped). git diff --check clean and no epic symbols.

## Dependencies

- **Blocks:** [bob-cli-195.1.2](bob-cli-195.1.2.md) ◐ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.3](bob-cli-195.1.3.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.4](bob-cli-195.1.4.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.1/README.md) | [bob-cli-195.1.1](bob-cli-195.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d149711`](https://github.com/bobs-org/bob-cli/commit/d149711e75eaffbe25c29047b41d4aca7698d93d) | feat(relations): plan task completion for close-after links | [bob-cli-195.1.1](bob-cli-195.1.1.md) | 2026-12-28 00:55:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.1.1/README.md

<!-- sase:referenced-by:end -->
