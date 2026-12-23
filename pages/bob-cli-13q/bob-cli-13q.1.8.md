# Bead: bob-cli-13q.1.8 — Badge the menu bar and idle panel while a conflict is open

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.8` · **Size:** medium
**Created:** 2026-12-22 18:33:41 EST · **Closed:** 2026-12-23 06:58:56 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

capture: In bob-mac-capture, show a red menu-bar badge and an idle-panel band from Bob's conflict report, with one key that opens the Conflict Card in Obsidian.

## Notes

[2026-12-23T11:58:56Z · bob-cli-13q.1.8--2] Landed in bob-mac-capture as 20db131b "feat(conflicts): show what sync set aside in the menu bar and idle panel", confirmed on origin/master.

Verified:
- Portable suite: 3,933 tests, 0 failures, 2 skipped.
- Precommit macOS CI run 51314739017: green (scripts and macos jobs).
- Conflict badge and band renders from that run reviewed in light and dark, at 584 and 724 points.
- Scripts/macos-ci-check --landed (monitor cc3tmz89s3aw): exit 0 for 20db131b. It passed by file match: the landed tree e0e19ecb is identical to the tree run 51314739017 tested.

Not verified:
- Master run 51325972633 for 20db131b had passed its scripts job, but its macos job was still queued at close. The file match does not cover the landed commit bundle stamp, which that job checks.
- No before/after typing latency from real use was measured, because the installed app logged no keystrokes. Tests prove that typing never runs bob conflicts.
- The app was not installed on the Mac.

## Dependencies

- **Blocks:** [bob-cli-13q.1.12](bob-cli-13q.1.12.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13q.1.6](bob-cli-13q.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.8.md) | [bob-cli-13q.1.8](bob-cli-13q.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@20db131`](https://github.com/bobs-org/bob-mac-capture/commit/20db131bbdd70fb2e4881dd79c44f150f4549da2) | feat(conflicts): show what sync set aside in the menu bar and idle panel | [bob-cli-13q.1.8](bob-cli-13q.1.8.md) | 2026-12-23 06:55:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Attribute precommit counts, stops and landed waits for the approved bob-cli-13b comparison | 1 |
| read-by | [agent:bob-cli-13q.1.12][2] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.8--1][3] | Confirm phase scope before landing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.8.md

<!-- sase:referenced-by:end -->
