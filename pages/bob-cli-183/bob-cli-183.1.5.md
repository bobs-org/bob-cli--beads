# Bead: bob-cli-183.1.5 — The home and name card in Mac Capture

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.5` · **Size:** medium
**Created:** 2026-12-26 16:16:15 EST · **Closed:** 2026-12-27 05:15:39 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

mac_card: adapt the File under card to ask for a home, a name or both, show Bob's link line in the preview and notice, and drop Keep for tasks being handed over.

## Notes

[2026-12-27T09:25:52Z · bob-cli-183.1.5--1] PROPOSED FOLLOW-UP: Mac clip expansion test failed again, already tracked by bob-cli-16x — hosted macOS run 52078942821 (job 161041809977, shard 2, 2026-12-27) had one failure in 7,666 results: CaptureClipExpansionHostedTests.testACopyDuringTheReadKeepsTheStar, line 194, "Not met before timeout", after 6.194 s. Same line and message as the two failures recorded on bob-cli-16x. The change under test was the agent home card, which does not touch the clip read. All 35 agent home tests passed in that run, and the light and dark renders were looked at and are fine. The pre-landing check is being rerun on the same files.

[2026-12-27T10:15:27Z · bob-cli-183.1.5--3] CI cost of bob-mac-capture 8ca55d24. Pre-landing run 52078942821: macos job 40 min after a 36 min queue, red only on the bob-cli-16x flake. Rerun 52087977351 on the same files: macos job 38 min, no queue, green. The landed check took 7 s because master has the same tree (817918c0) as the green rerun. It does not verify the landed commit's bundle stamp; master run 52092876543 still checks that and its macos job was in progress when this was written.

[2026-12-27T10:15:33Z · bob-cli-183.1.5--3] PROPOSED FOLLOW-UP: Assert the agent home card's VoiceOver text in tests. The labels were read in the source and are right, but none of the 35 agent home tests asserts them. Two would go wrong silently if nearby wording changed, because they are made by replacing a phrase: `mustMoveAccessibilityText` (drops the Shift-Return sentence from the inbox card's text) and the preview line's "press Return to choose". `CapturePullInRequirementCardTests` already tests a footer's text this way. Small, test-only.

[2026-12-27T10:15:39Z · bob-cli-183.1.5--3] Landed as bob-mac-capture 8ca55d24 on origin/master (feat(capture): ask for a home and a name before tagging #agent); checkout clean.
- CI: rerun 52087977351 is green on the same tree. The first run, 52078942821, failed only on the known flake bob-cli-16x. `Scripts/macos-ci-check --landed` passed by matching the green tree.
- Tests: all 35 agent home tests passed in the green run (19 in CaptureAgentHomePanelTests, 16 in CaptureAgentHomeTests), including Return asking once, Escape leaving the draft alone, a used name holding Return, several tasks asked one at a time, an inbox task that cannot be kept, and an older Bob without the handoff.
- Renders: the light and dark agent-card and agent-panel images from the first run were looked at and are fine; the files have not changed since.
- VoiceOver: labels were checked by reading the source, not by a test or with VoiceOver running. See the proposed follow-up.
- No epic-symbol entries for this bead.

## Dependencies

- **Depends on:** [bob-cli-183.1.4](bob-cli-183.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.7](bob-cli-183.1.7.md) ✓ · ⧖ 2026-12-26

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
| read-by | [agent:bob-cli-183.1.5--2][2] | Confirm scope and notes before committing the phase work | 1 |
| read-by | [agent:bob-cli-183.1.6][3] | Sibling phase notes for the task_card phase | 1 |
| read-by | [agent:bob-cli-183.1.7][4] | Sibling phase notes for the finish phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-183.1.5.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->
