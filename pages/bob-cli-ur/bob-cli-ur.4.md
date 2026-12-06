# Bead: bob-cli-ur.4 — Bob Mac Capture: the field list and every active field show their rule

[Bead Pages](../README.md) / [bob-cli-ur](README.md) / bob-cli-ur.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ht](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ht.md) · **Assignee:** `bob-cli-ur.4` · **Size:** medium
**Created:** 2026-12-06 03:36:48 EST · **Closed:** 2026-12-06 08:38:51 EST
**Plan:** [202612/described\_album\_fields.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md)

## Description

mac: decode field-key descriptions, give the Record Card field list two-line rows, paint the field rule under every active non-choice field, extend fixtures and tests, and update the Mac docs.

## Notes

[2026-12-06T13:38:28Z · bob-cli-ur.4] PROPOSED FOLLOW-UP: flaky MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration fails intermittently on identical binary (2/5 Linux reruns, same waitUntil-timeout signature as macOS CI runs 47647729882/47653804399); needs a flake task bead (quarantine or harden the 0.2s/250ms timing assumptions)

[2026-12-06T13:38:51Z · bob-cli-ur.4] Mac Record Card shows field descriptions: CompletionRowContent.recordField carries description as detailText (hint extended); RecordCardFieldCandidateRow renders two-line rows with fixed 48pt geometry whenever any candidate is described (VoiceOver label+rule, .help); active non-choice fields paint field_description as a rule line under the row even with zero candidates (choices keep the choice-well rule); RecordCardHeightPolicy adds fieldDescribedRowHeight/fieldRuleHeight with CapturePanelView kept in sync via recordFieldListHasDescriptions/recordFieldRuleDescription; empty-insert value rows paint no capsule. Fixtures regenerated from a fresh bob build (field descriptions on 7/8 field rows, field_description on value responses) after adding category/location/companions/visited/url copy to generate-record-fixtures.sh; extended CompletionRowContent/CaptureRecord/CaptureRecordCardDesign/CaptureRecordPanel tests plus field-rule render fixture; docs updated within word budgets (bob-docs lint ok). Verified: athena portable swift build+test 3089 pass 0 fail; mac bundle.sh build ok; mac typecheck-tests PASS all 4 targets; just check-scripts ok; macOS CI exact-SHA runs green on lint+build with only failure the pre-existing flaky MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration (proven nondeterministic: 2/5 fail on identical Linux binary with identical signature; no shared code path; recorded as PROPOSED FOLLOW-UP). No memory edits; no commits (land flow owns commit/push).

## Dependencies

- **Depends on:** [bob-cli-ur.1](bob-cli-ur.1.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ur.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.4/README.md) | [bob-cli-ur.4](bob-cli-ur.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@ed8fccc`](https://github.com/bobs-org/bob-mac-capture/commit/ed8fccc14bf11f3c3cab66cd3a203f27ff68c904) | feat(record-card): render field descriptions in candidate rows and rule lines | [bob-cli-ur.4](bob-cli-ur.4.md) | 2026-12-06 08:39:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-ur.5][2] | Need the current Mac Capture acceptance status to report in the backfill hand-off | 3 |
| read-by | [agent:bob-cli-ur.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
