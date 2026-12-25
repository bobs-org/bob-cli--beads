# Bead: bob-cli-15m.1.5 — Mac relation card rows, naming question, and hover text

[Bead Pages](../README.md) / [bob-cli-15m.1](bob-cli-15m.1.md) / bob-cli-15m.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.5` · **Size:** medium
**Created:** 2026-12-23 23:46:41 EST · **Closed:** 2026-12-25 10:02:04 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

## Description

mac: give the Mac relation card 48-point two-line rows and the naming question, handle an undescribed label typed straight into a draft, and show meanings on hover in the preview line and the already-linked badge.

## Notes

[2026-12-24T11:28:01Z · bob-cli-15m.1.5] PROPOSED FOLLOW-UP: Mac relation rename skips labels in multi-task drafts — finishRelationLabelRename (CapturePanelModel.swift) rewrites the open draft from parse.relations only, but bob files a multi-item draft's relations under items[].relations and omits the top-level key (see Tests/Fixtures/relation-describe-parse-list.json), so the draft keeps the old label after a rename. Found by reading the code, not reproduced in the app; it predates this phase.

[2026-12-24T11:28:06Z · bob-cli-15m.1.5] PROPOSED FOLLOW-UP: bob debug build panics on a relation capture into a named parent — `bob capture -d -f json -- "Note @tasks+owner ~tasks:source"` in a scratch vault hits debug_assert "sub-bullet parent missing in post-state" at src/native/capture/plan.rs:8852 (from 00d49417e). The release build answers normally, so either the assertion or the planned parent is wrong.

[2026-12-25T15:01:51Z · bob-cli-15m.1.5] PROPOSED FOLLOW-UP: Flaky Mac test CaptureRangeSelectionHostedTests.testShiftLeftExtendsRangeWithoutCollapse — it failed on master run 51655993275 (a6bb21ca, "Condition not met before timeout", CaptureRangeSelectionHostedTests.swift:55) but passed in precommit run 51649659936, whose git tree (8522a79a) is identical. Not caused by this phase: it passed on f2189e95 (run 51594005430). No existing bead mentions the test.

[2026-12-25T15:02:04Z · bob-cli-15m.1.5] Landed in bob-mac-capture as f2189e95 on 2026-12-24; this run only finished verification and cleanup, with no code changes. VERIFIED: Scripts/macos-ci-check --landed f2189e95 exits 0 against that commit's own master run 51594005430 (build, both test shards, format lint, bundle, signature, launch and install all passed), covering the hosted keyboard, VoiceOver and render tests on the combined code. Recorded by the earlier sessions before landing: portable suite 4055 tests with 0 failures, docs gate, script tests and Mac typecheck passed, and all 20 relation-describe renders reviewed (light, dark, increased contrast). Current master 2e5fd291 has the same tree as green precommit run 51661521376. PANEL TIMINGS: only a before exists, from the installed a9e58662 app's 24 h log: apply-parse-ui p50 0.54 ms, p95 0.78 ms; preview p50 12.83 ms, p95 174.49 ms; panel-order p50 32.43 ms, p95 50.48 ms. No after was measured, because the new build was never driven in a desktop session. NOT DONE: no hands-on use of the card on the Mac. Scratch copy mac:~/tmp/bmc-15m15 deleted after confirming it held only this commit's files and build output. Three PROPOSED FOLLOW-UP notes await triage.

## Dependencies

- **Depends on:** [bob-cli-15m.1.2](bob-cli-15m.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15m.1.6](bob-cli-15m.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15m.1.5.md) | [bob-cli-15m.1.5](bob-cli-15m.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f2189e9`](https://github.com/bobs-org/bob-mac-capture/commit/f2189e9563d1c39187dbbedbe3b6bcadf4d2ac3f) | feat(capture): show what relation labels mean and ask about new ones | [bob-cli-15m.1.5](bob-cli-15m.1.5.md) | 2026-12-24 08:23:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15m.1.5--2][1] | Finish the mac phase: confirm its acceptance criteria and recorded notes before landing | 1 |
| read-by | [agent:bob-cli-15m.1.7][2] | Check what earlier phases landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15m.1.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.7/README.md

<!-- sase:referenced-by:end -->
