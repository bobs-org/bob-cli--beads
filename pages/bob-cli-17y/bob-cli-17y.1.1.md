# Bead: bob-cli-17y.1.1 — Ledger Tools taskAgents API

[Bead Pages](../README.md) / [bob-cli-17y.1](bob-cli-17y.1.md) / bob-cli-17y.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.1` · **Size:** small
**Created:** 2026-12-26 13:23:43 EST · **Closed:** 2026-12-26 13:40:37 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

## Description

agents_api: add a read-only, versioned API that lists a task's agents in attention order, says which allow a new run, and opens the Agent Card.

## Notes

[2026-12-26T18:40:25Z · bob-cli-17y.1.1] PROPOSED FOLLOW-UP: bob-cli docs gate is red on clean master — docs/develop/decisions.md is out of date after d345828de recorded a decision without `just docs-gen`; run `just docs-gen` and commit. Reproduces with no plugin change, and it stops docs:check in bob-plugins at the generated-drift step.

[2026-12-26T18:40:31Z · bob-cli-17y.1.1] For phase runs: api.taskAgents v1 is in Ledger Tools 1.223.0; contract in bob-plugins docs/develop/plugin-apis.md#taskagents-v1. entry.pathPart is the link identity. A pending redo ranks with running/queued and its text says Changes requested while state keeps the old word. A change_request left on a dropped or accepted note is spent (sase-bob REDOABLE_NOTES), so canRunAgain stays true there. gateReady also needs agent_card.gateway_answers on desktop. machine is {name, kind, color} or null.

[2026-12-26T18:40:37Z · bob-cli-17y.1.1] Added api.taskAgents v1 (forTask, open, subscribe) to bob-ledger-tools 1.223.0 with its API table row and contract section. Verified: 15 new tests plus one Agent Card open/close test; test:unit 0 failures of 14966; test:perf 74/74; validate and build:check pass; docs strict build, URLs and links pass (docs:check itself stops at drift in bob-cli decisions.md that predates this work, noted as a follow-up); deployed with bob plugins sync and the vault files match byte for byte; read-only run over the 37 open vault tasks with agents gave the expected states.

## Dependencies

- **Blocks:** [bob-cli-17y.1.5](bob-cli-17y.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.1/README.md) | [bob-cli-17y.1.1](bob-cli-17y.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@1e08441`](https://github.com/bobs-org/bob-plugins/commit/1e084415b19fc839645c7e8baf546e30102918ca) | feat(ledger-tools): list a task's agents for other plugins | [bob-cli-17y.1.1](bob-cli-17y.1.1.md) | 2026-12-26 13:41:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17y.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-17y.1.5][2] | See what sibling phases landed and noted | 1 |
| read-by | [agent:bob-cli-17y.1.6][3] | Sibling phase notes for the linked phase | 1 |
| read-by | [agent:bob-cli-17y.1.7][4] | Sibling phase notes for docs and proof phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md

<!-- sase:referenced-by:end -->
