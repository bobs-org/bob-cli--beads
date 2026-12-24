# Bead: bob-cli-15g.1.1 — Keep shared notes and typed tags from launching agents

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.1` · **Size:** small
**Created:** 2026-12-23 21:07:31 EST · **Closed:** 2026-12-23 21:55:38 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

shared: fix bob-cli-15h so a cached note still knows it is shared, and escape a typed request tag in imported Keep text.

## Notes

[2026-12-24T02:55:26Z · bob-cli-15g.1.1] PROPOSED FOLLOW-UP: close bob-cli-15h as fixed by this phase — scripts/gkeep_adapter.py now caches the raw roleInfo/shareRequests, drops unstamped caches once, and reports shared:true when evidence is missing; I left that bead open because a phase worker closes only its own

[2026-12-24T02:55:38Z · bob-cli-15g.1.1] Shared notes: sharing evidence survives cache reloads, older caches are dropped once, missing or malformed evidence counts as shared, and a restored note sends the same payload as a fresh one. Tags: #agent, #agent_plan and #agent_research are escaped in the shared escaper by agent_tags' own token scan; Calendar and Gmail fixtures unchanged. Verified: sase tool run check eaa621fd913510233fb32892bb9bf2a4 succeeded, just docs-check, just check-scripts and just check-adapter pass, and an offline run of real bob gkeep pull through the real adapter kept a pending and an established shared note in Keep over repeated cached syncs. No live Keep account was used.

## Dependencies

- **Blocks:** [bob-cli-15g.1.5](bob-cli-15g.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.1/README.md) | [bob-cli-15g.1.1](bob-cli-15g.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ada0801`](https://github.com/bobs-org/bob-cli/commit/ada0801c9992ade7a4cf3a0a831e4f19b5fabeef) | fix(gkeep): keep shared notes and typed request tags from launching agents | [bob-cli-15g.1.1](bob-cli-15g.1.1.md) | 2026-12-23 21:56:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-15g.1.5][2] | Predecessor's notes | 1 |
| read-by | [agent:bob-cli-15g.1.7][3] | Need earlier phases' notes and follow-ups | 1 |
| read-by | [agent:bob-cli-15g.1.8][4] | Need earlier phase notes for the drill | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.8/README.md

<!-- sase:referenced-by:end -->
