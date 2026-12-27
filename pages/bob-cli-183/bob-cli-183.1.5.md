# Bead: bob-cli-183.1.5 — The home and name card in Mac Capture

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.5` · **Size:** medium
**Created:** 2026-12-26 16:16:15 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

mac_card: adapt the File under card to ask for a home, a name or both, show Bob's link line in the preview and notice, and drop Keep for tasks being handed over.

## Notes

[2026-12-27T09:25:52Z · bob-cli-183.1.5--1] PROPOSED FOLLOW-UP: Mac clip expansion test failed again, already tracked by bob-cli-16x — hosted macOS run 52078942821 (job 161041809977, shard 2, 2026-12-27) had one failure in 7,666 results: CaptureClipExpansionHostedTests.testACopyDuringTheReadKeepsTheStar, line 194, "Not met before timeout", after 6.194 s. Same line and message as the two failures recorded on bob-cli-16x. The change under test was the agent home card, which does not touch the clip read. All 35 agent home tests passed in that run, and the light and dark renders were looked at and are fine. The pre-landing check is being rerun on the same files.

## Dependencies

- **Depends on:** [bob-cli-183.1.4](bob-cli-183.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.7](bob-cli-183.1.7.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-183.1.5.md) | [bob-cli-183.1.5](bob-cli-183.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@8ca55d2`](https://github.com/bobs-org/bob-mac-capture/commit/8ca55d248e6363264a6e51ad361695e4e9eb699c) | feat(capture): ask for a home and a name before tagging #agent | [bob-cli-183.1.5](bob-cli-183.1.5.md) | 2026-12-27 05:10:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.4][1] | Sibling phase notes for capture_home | 1 |
| read-by | [agent:bob-cli-183.1.6][2] | Sibling phase notes for the task_card phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md

<!-- sase:referenced-by:end -->
