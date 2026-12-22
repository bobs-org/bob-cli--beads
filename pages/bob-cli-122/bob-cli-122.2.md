# Bead: bob-cli-122.2 — Give every request one owning machine

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.2` · **Size:** medium
**Created:** 2026-12-21 16:10:17 EST · **Closed:** 2026-12-21 18:01:09 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

ownership: report each request's owner in bob agents requests schema 3, limit dispatch writes to the owner, and stamp the claiming machine on the agent note.

## Notes

[2026-12-21T23:00:47Z · bob-cli-122.2] PROPOSED FOLLOW-UP: just docs-check fails on untouched pages: docs/develop/plugins/plugin-apis.md 10737/8000 (bob-cli-zb), docs/reference/mac-capture/capture-panel.md 6022/6000 (bob-cli-wt), and docs/reference/plugins/bob-navigation-hotkeys.md 6026/6000 (bob-cli-rs).

[2026-12-21T23:01:09Z · bob-cli-122.2] Implemented schema 3 machine ownership in requests, owner checks for dispatch mutations and guarded reads, claim dispatch_host pinning, docs and authorized decision/glossary updates. cargo check --tests and git diff --check pass; memory initialization completes. just docs-check reports only untouched word-budget failures recorded in PROPOSED FOLLOW-UP. epic-symbols reported none.

## Dependencies

- **Depends on:** [bob-cli-122.1](bob-cli-122.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.3](bob-cli-122.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.7](bob-cli-122.7.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-122.9](bob-cli-122.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.2/README.md) | [bob-cli-122.2](bob-cli-122.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`203dbe4`](https://github.com/bobs-org/bob-cli/commit/203dbe4adeec8960dcab0a0b743235ee362c2cdd) | feat(agents)!: route requests by machine owner | [bob-cli-122.2](bob-cli-122.2.md) | 2026-12-21 18:02:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.2][2] | Need to check existing phase notes and remaining work before modifying the implementation | 2 |
| read-by | [agent:bob-cli-122.3][3] | Need ownership phase close note and landed contract so bridge can consume schema 3 | 1 |
| read-by | [agent:bob-cli-122.6][4] | Check whether earlier phases recorded the same test failures | 1 |
| read-by | [agent:bob-cli-122.7][5] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][6] | Check follow-ups already recorded by sibling phases | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
