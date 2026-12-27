# Bead: bob-cli-17y.1 — One Agent key on the Task Card

[Bead Pages](../README.md) / [bob-cli-17y](README.md) / bob-cli-17y.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.land`
**Created:** 2026-12-26 13:23:43 EST · **Closed:** 2026-12-26 19:42:13 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_card_agent_stage.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md

<!-- sase:links:end -->

## Description

Pressing `a` on the Task Card always answers "what about an agent for this task?". A task with no SASE metadata gets a fast recipe composer that shows exactly what it will write. A task with a waiting, running or finished agent shows that agent and the right next step. No retired tag or macro is ever offered.

## Notes

[2026-12-27T00:25:52Z · bob-cli-17y.1.land] FOLLOW-UP TRIAGE (land agent). Filed: bob-cli-18j (.1.6 #1, a failed Task Card write runs twice), bob-cli-18k (.1.4 #2, undo on line 1), bob-cli-18l (.1.4 #1, cold wikilink index perf flake), bob-cli-18m (.1.6 #2, Task Card on a link to a closed task). Corroborated: bob-cli-11a and bob-cli-126 (.1.2 #2, red sase-bob main); CI fails the same 88 nodes at 392f904, bae7908 and 5a97f65, so this epic added none. Declined as already resolved: the stale docs/develop/decisions.md (.1.1 #1, .1.2 #1, .1.3 #2), because e72c21618 regenerated it and docs:check passes in full; the Obsidian start failure (.1.4 #3 and #4), because 99df9d80 starts the app directly and four groups started together all passed; the Mac's sase-bob update (.1.7 #1), because its installed bridge is now at 5a97f65 and has the arming check. Kept as epic work: .1.3 #1, switching the workflow of a framed recipe.

[2026-12-27T00:25:59Z · bob-cli-17y.1.land] LANDING CHECK (land agent) at bob-plugins 99df9d80, sase-bob 5a97f65, chezmoi 021a9b08 and bob-cli f70364193. Passed: unit 15,057 pass, 0 fail, 8 skipped; perf 74 of 74; validate 15 of 15; docs:check in full; real Obsidian 33 of 33 (agent 12, todos 7, runs 6, linked 8); a paints in a median of 39.3 ms, p95 49.3 ms over 32 opens, with the check starting 19 ms later or more; the gallery renders 212 images, and the 14 I looked at, across all three faces, match the plan's drawings; vault files match the repo for bob-navigation-hotkeys, bob-ledger-tools and bob-sase; the agent_card config is applied; sase-bob's preview tests pass in CI. No epic symbols. Integration: nothing landed since the epic started needs a change here. Bob's new machine hosts list is resolved inside bob, and the plugins match machines by name. The Agent stage parts of dev-2c.1.6 and bob-cli-183.1.6 belong to those open epics. REMAINING: on a recipe such as '#research_swarm(plan=true):: text', the Plan and Fix rows compose '#plan:: text' and '#if_so_plan:: text'. The real sase lsp refuses both with too_many_args, so those rows can never launch, and Do is refused outright. '#plan text' passes. A tale fixes this and closes the epic.

[2026-12-27T00:42:13Z · bob-cli-17y.1.land--code] All seven phases verified against the plan and its decisions; follow-ups triaged (see the FOLLOW-UP TRIAGE note). Framed recipes now switch to Do, Plan and Fix. Checks on bob-plugins 99df9d80 plus this change: unit 15,057 pass, 0 fail, 8 skipped; validate 15 of 15; docs:check in full; real Obsidian 34 of 34 (agent 13, todos 7, runs 6, linked 8); the real sase lsp confirms too_many_args on '#plan::' and '#if_so_plan::' and no issue on '#plan Mulch' or a framed #research_swarm. Perf passed 74 of 74 on its second run; the first missed one block-id-prompt keystroke budget under load, a known flake (bob-cli-pg). Deployed bob-navigation-hotkeys 2.142.2; its vault files match the repo.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.1.land.md) | [bob-cli-17y.1](bob-cli-17y.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@1373b9a`](https://github.com/bobs-org/bob-plugins/commit/1373b9afc84da85ff76ff56584c6a275e56f8da0) | fix(task-card): let framed recipes switch to Do, Plan and Fix | [bob-cli-17y.1](bob-cli-17y.1.md) | 2026-12-26 19:43:16 EST |
| bob-cli--plans | [`bob-cli--plans@c946a53`](https://github.com/bobs-org/bob-cli--plans/commit/c946a53d528a685450b44439b5410c8e5a770c43) | chore(plans): mark the Task Card Agent stage epic plan done | [bob-cli-17y.1](bob-cli-17y.1.md) | 2026-12-26 19:44:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17y.1.2][1] | epic phases | 1 |
| read-by | [agent:bob-cli-17y.1.4][2] | See epic notes | 1 |
| read-by | [agent:bob-cli-17y.1.6][3] | Epic notes | 1 |
| read-by | [agent:bob-cli-17y.1.7][4] | epic notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md

<!-- sase:referenced-by:end -->
