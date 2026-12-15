# Bead: bob-cli-4q.2 — Route gate on Ctrl+Shift+P Task Card commits

[Bead Pages](../README.md) / [bob-cli-4q](README.md) / bob-cli-4q.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0xh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0xh.md) · **Assignee:** `bob-cli-4q.2` · **Size:** medium
**Created:** 2026-10-06 14:57:17 EDT · **Closed:** 2026-10-06 15:32:41 EDT
**Plan:** [202610/inbox\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/inbox_routing.md)

## Description

task-card-gate: route every non-closing single and counted Task Card commit on an inbox task through one picker gate (prompt, write, move, settle the walk once), show the Inbox header chip, and add the action-by-action conformance matrix; nav 2.10.0.

## Notes

[2026-10-06T19:32:41Z · bob-cli-4q.2] task-card-gate done: nav 2.10.0 with inboxRoute gate on all non-closing Task Card commits, Inbox chip, conformance matrix test-navigation-inbox-route-card.cjs 50/50; full npm test 1975/1975; deployed bob-navigation-hotkeys via bob plugins sync

## Dependencies

- **Depends on:** [bob-cli-4q.1](bob-cli-4q.1.md) ✓ · ⧖ 2026-10-06
- **Blocks:** [bob-cli-4q.4](bob-cli-4q.4.md) ✓ · ⧖ 2026-10-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-4q.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4q.2/README.md) | [bob-cli-4q.2](bob-cli-4q.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@73cd4b0`](https://github.com/bobs-org/bob-plugins/commit/73cd4b0c0cba6cb06a01b5016b670b9a4265ca87) | feat(nav): route Task Card commits on inbox tasks via picker gate | [bob-cli-4q.2](bob-cli-4q.2.md) | 2026-10-06 15:33:43 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4q.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-4q.3][2] | Check sibling phase status for parallel-safety | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4q.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4q.3/README.md

<!-- sase:referenced-by:end -->
