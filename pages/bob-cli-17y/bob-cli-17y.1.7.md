# Bead: bob-cli-17y.1.7 — Docs, live proof and deploy

[Bead Pages](../README.md) / [bob-cli-17y.1](bob-cli-17y.1.md) / bob-cli-17y.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.7` · **Size:** medium
**Created:** 2026-12-26 13:23:46 EST · **Closed:** 2026-12-26 17:21:50 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:c85f072874d22b858622bf7b | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

finish: finish the docs, prove every state in real Obsidian on a scratch vault, review the screenshots, deploy with bob plugins sync, and gather the bead's evidence.

## Notes

[2026-12-26T22:21:22Z · bob-cli-17y.1.7] PROPOSED FOLLOW-UP: update sase-bob on the Mac — its checkout is at 392f904, two commits behind athena and apollo (eafaa87), and lacks `modes[mode].arming` from bae7908. Until it is updated, the Agent stage on the Mac blocks a task that another machine runs and says "This task runs on <machine>. Update sase-bob to launch it from here". `bob plugins sync` does not update sase-bob.

[2026-12-26T22:21:28Z · bob-cli-17y.1.7] Resolved here, no bead needed: the live-suite start failure that .1.4 noted (#3, #4). The cause is not xvfb-run. snap's launcher copies every start's X cookie to one shared file, /run/user/1000/.Xauthority, so runs that start together overwrite each other's cookie. scripts/obsidian-task-reqs-e2e.cjs now starts /snap/obsidian/current/app/obsidian directly. Four groups started at the same instant passed 33 of 33 cases. The stale docs/develop/decisions.md that .1.1 and .1.3 noted is regenerated too.

[2026-12-26T22:21:34Z · bob-cli-17y.1.7] Evidence for the land agent.
Versions: bob-navigation-hotkeys 2.142.1 is built and deployed with bob plugins sync (no -F); manifest.json, main.js and styles.css match the vault byte for byte, and all 15 plugins are synced.
Live proof, real Obsidian on scratch vaults with a stand-in sase: 33 of 33 cases (agent 12, todos 7, runs 6, linked 8). They cover launch from an empty task, extras and model, queued Enter, take back, refusal and repair, a non-owner desktop (allowed, refused behind wrong_machine, and an older sase-bob), a running epic 4/6 to 5/6, a research swarm that becomes an epic, review to the Agent Card and back, run again, a Task Link target, and one-step editor undo.
Speed, measured alone: a to first paint over 32 opens on a note with 1,651 tasks, 3,961 lines and 326 kB is median 38.5 ms, p95 48.0 ms, max 115.6 ms. The check starts 20 ms after the paint or later, so no subprocess runs before it.
Checks: unit 15,057 pass, 0 fail, 8 skipped; perf 74 of 74; validate 15 of 15; build check clean; docs-check, cargo doc and doc tests pass in bob-cli with this plugin checkout. sase tool run check was not run, because bob-cli changes only docs and memory.
Installed preview, separate from the stand-in: sase bob preview on athena, on a scratch vault task that apollo owns, returns refusal wrong_machine with arming.allowed true. apollo's checkout has the change too. The Mac's does not; see the follow-up.
Gallery: 212 final images (53 cases in light, dark, narrow and forced colors), all looked at in full size; no overflow, no clipping, no text under 4.5:1. Fixed: weak light-theme colors for macros, warnings and machine pills, a clipped waiting stage for a linked task, uneven state glyphs, the Alt+N key column, and narrow footers.
Attached sheets: file:explicit:c85f072874d22b858622bf7b, file:explicit:353a6bcabe2ce1256a2e5be0, file:explicit:ceda4c64dcd86b4221095c81, file:explicit:6cc0a8fe9096a4e08837599a, file:explicit:54b6fc84f94958b3d39c3d52, file:explicit:d39dc48f8f7f619c40872080, file:explicit:974bafc1e3f089eb872cf3f3, file:explicit:158a0e063ecf713552ad5bd5, file:explicit:49059a9692416cc78bce9dd9.
Decision: decisions:task-card-agent-stage is recorded and sase memory init was run. Docs: Agent section and check reasons in task-card.md, waiting moved to task-card-agent-runs.md, links from bob-sase.md, agent-chips.md, agent-walk.md and bob-cli's agents.md.

[2026-12-26T22:21:50Z · bob-cli-17y.1.7] Docs, live proof and deploy are done. 33 of 33 live cases pass in real Obsidian on scratch vaults; a paints in a median of 38.5 ms (p95 48.0 ms) over 32 opens on a 3,961-line note, before any check starts. Unit 15,057 pass and 0 fail, perf 74 of 74, validate 15 of 15, docs-check passes. All 212 gallery images were reviewed and attached. bob-navigation-hotkeys 2.142.1 is deployed and matches the vault. decisions:task-card-agent-stage is recorded. The installed preview on athena reports arming; the Mac's sase-bob does not yet (follow-up noted).

## Dependencies

- **Depends on:** [bob-cli-17y.1.6](bob-cli-17y.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md) | [bob-cli-17y.1.7](bob-cli-17y.1.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e72c216`](https://github.com/bobs-org/bob-cli/commit/e72c21618bb1e74e27819e36e0abc5d813842e24) | docs(memory): record the Task Card's Agent stage as a decision | [bob-cli-17y.1.7](bob-cli-17y.1.7.md) | 2026-12-26 18:17:13 EST |
| bob-plugins | [`bob-plugins@99df9d8`](https://github.com/bobs-org/bob-plugins/commit/99df9d80a27a7bb416eab6cfb0f12b51f6f2027f) | fix(task-card): polish the Agent stage and finish its docs | [bob-cli-17y.1.7](bob-cli-17y.1.7.md) | 2026-12-26 18:21:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-17y.1.6][1] | Sibling phase notes for the linked phase | 1 |
| read-by | [agent:bob-cli-17y.1.7][2] | Review the phase scope before declaring its remaining bob-plugins work | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.7/README.md

<!-- sase:referenced-by:end -->
