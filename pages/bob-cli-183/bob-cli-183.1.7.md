# Bead: bob-cli-183.1.7 — End-to-end proof, guides and evidence

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.7` · **Size:** medium
**Created:** 2026-12-26 16:16:17 EST · **Closed:** 2026-12-27 06:01:11 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:72467750755b3a8fbc236a32 | attached via sase artifact create --bead |
| related | file:explicit:adaa1c35656f31b6395d23ce | attached via sase artifact create --bead |
| related | file:explicit:b1c54baaca8a4d495b43c674 | attached via sase artifact create --bead |
| related | file:explicit:c5b70f7b9b90da2d88e611f1 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

finish: prove every launch path in throwaway vaults, finish the cross-surface guides, apply the memory decision if approved, and gather the bead's evidence.

## Notes

[2026-12-27T11:00:57Z · bob-cli-183.1.7] EVIDENCE for the land agent.
Commits:
- bob-cli: 72f6cad1f (planner, bob agents today), 2e8afc695 (tick step), 9fa6f6ee0 (capsule docs), d536b97c1 (link in Capture), ecb4316d5 (home and block ID), plus this phase's commit (guides, help text, decision record).
- bob-plugins: 327dfce3. Deployed on athena: the vault has bob-ledger-tools 1.227.0 and bob-navigation-hotkeys 2.145.0, the same as master. That repository has no CI workflows.
- bob-mac-capture: 8ca55d24. Its master run 52092876543 is green.
CI in bob-cli: Linux CI is green for all of these up to 32af21da7. The macOS workflow is red, before and after this epic, on one test only (unresolved_links::each_target_and_id_is_reported_once_in_draft_order), which bob-cli-14e already tracks. Its run for 32af21da7 was still going when this was written.
Paths proven, 29 of 29 checks in throwaway vaults with a throwaway config (file:explicit:72467750755b3a8fbc236a32, script file:explicit:c29fabcd0588f9efa05e83bf): a new task; one missing its home and ID; an inbox task; two Blocked tasks, one of them picked up on its day and linked by the next tick; a Keep-style pickup with a running session open; a removed link that stays removed, before and after pickup. No real agent was launched and Bryan's vault was not written.
Task Card in scratch Obsidian with a real bob built from 32af21da7: today 2 of 2, agent 13 of 13, linked 8 of 8 (file:explicit:adaa1c35656f31b6395d23ce).
Screenshots: Task Card file:explicit:c5b70f7b9b90da2d88e611f1. Mac card and preview file:explicit:b1c54baaca8a4d495b43c674, from Mac CI run 52087977351.
Bench: recorded on bob-cli-183.1.3 note 1 and bob-cli-183.1.4 note 1. Untagged drafts are level. A draft that newly tags #agent costs about 30-35 ms more for the link and up to about 9 ms for the home check; the slowest p50 was 94.5 ms, against a 150 ms budget.
Not covered here: a real Keep note through to a pickup on the Mac, and Mac Capture used by hand. Those are steps 1 to 3 of How you check it, for Bryan.
Still open from bob-cli-183.1.6 note 2: athena's live bob config is still the 251-byte test JSON, so Bryan needs to restore it.

[2026-12-27T11:01:11Z · bob-cli-183.1.7] Proved every launch path in throwaway vaults (29 of 29 checks) and the Task Card in scratch Obsidian with a real bob (23 of 23 cases). Both guides now say that today's note gets the task by itself and link to Today links; stale text in capture --help, the SASE recipe section and gkeep.md is fixed. Added decisions:agent-tasks-land-in-today and marked the three older records as superseded in part. Verified: sase tool run check passed (run b17cacf663691c4bd4bf0944dea6b972) and just docs-check passed, both on base 32af21da7. No epic-symbol entries. Commits, bench numbers and screenshots are in the note above.

## Dependencies

- **Depends on:** [bob-cli-183.1.2](bob-cli-183.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [bob-cli-183.1.5](bob-cli-183.1.5.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [bob-cli-183.1.6](bob-cli-183.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md) | [bob-cli-183.1.7](bob-cli-183.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`735ed67`](https://github.com/bobs-org/bob-cli/commit/735ed67b81b734c262b9353fd2cd696fe7b75286) | docs(agents): say that an agent's task lands in today's note by itself | [bob-cli-183.1.7](bob-cli-183.1.7.md) | 2026-12-27 06:01:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.6][1] | Sibling phase notes for the task_card phase | 1 |
| read-by | [agent:bob-cli-183.1.7][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->
