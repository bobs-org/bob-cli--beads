# Bead: bob-cli-t2.11 — Mac idle ribbon rings

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.11` · **Size:** small
**Created:** 2026-12-02 13:32:21 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

mac_ribbon: decode gap segment notes in Bob Mac Capture and draw the hollow ring and noted count on the idle day ribbon.

## Notes

[2026-12-02T20:25:42Z · bob-cli-t2.11] PROPOSED FOLLOW-UP: Bring the existing Bob Mac Capture docs word-budget failures back under their caps — docs-check is blocked by unrelated pages at 9,268/8,000, 6,044/6,000, 6,017/6,000, and 6,095/6,000 words; none is idle-agenda.md.

[2026-12-02T21:47:10Z · bob-cli-t2.11--3] CI comparison unresolved; leaving this phase open. Exact-parent bob-mac-capture run 46973183413 @ 6e50efe and snapshot run 46962262098 @ 4e790307 fail the same seven Swift tests with the same assertions: three pending-preview button labels return Capture instead of Close/Start; testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal records one dry-run instead of two; testUpdatingCueAppearsOnlyAfterGrace times out with idle rather than cueVisible and no held-card cue; testRelationCardRenamePreviewKeepsLatest times out with nil rather than prompted by now. The parent log's last invocation before the count failure is capture-templates; the snapshot log's is capture-parse, but both show the same dry-run count failure. The snapshot diff is limited to CaptureAgendaDayRibbonView, CaptureAgendaDaySpan, ribbon tests/fixtures, and idle-agenda docs; it does not change this test or CapturePanelModel. This invocation-order difference remains unexplained, so no closure or follow-up proposal yet. Also, unrelated bob-cli clean-base run 46968030145 failed Ubuntu test/lint and macOS lint; it cannot serve as Mac Capture evidence. Verified /tmp/bob-mac-capture-clean-base-469622 was removed; primary workspace's pre-existing src/native/vault_cache/ remains untracked.

## Dependencies

- **Blocks:** [bob-cli-t2.12](bob-cli-t2.12.md) ◐ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t2.2](bob-cli-t2.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.11.md) | [bob-cli-t2.11](bob-cli-t2.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`855d084`](https://github.com/bobs-org/bob-cli/commit/855d084f480450b6d5d62bde47b1ace7f5eeead9) | feat(native): add shared vault cache module | [bob-cli-t2.11](bob-cli-t2.11.md) | 2026-12-02 16:48:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.11--3][1] | Verify the recorded CI comparison note and phase status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.11.md

<!-- sase:referenced-by:end -->
