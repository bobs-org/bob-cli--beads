# Bead: bob-cli-y6.12 — Notes in the birth minute stay unstamped

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.12` · **Size:** medium
**Created:** 2026-12-14 20:23:42 EST · **Closed:** 2026-12-15 05:40:12 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

note-stamp-gate: add one shared gate (Rust + JS twins, shared vectors) so capture and the open-line note scaffold skip the automatic stamp only when the note lands in its task's recorded birth minute.

## Notes

[2026-12-15T10:40:12Z · bob-cli-y6.12] Note-stamp gate landed (strict, per note_gate_grace=strict). Rust: note_stamp.rs gains task_birth_minute / in_birth_minute / stamp_task_note_text; capture's stamp_capture_note_block keeps the same-draft exemption first, then (human runs only) reads the targeted task's valid created_at — behind one substring check for the draft's minute so the common capture never rescans — and leaves a plain note unstamped only when the draft minute equals it exactly. JS: twin stampTaskNoteText/noteStampInBirthMinute in all four byte-identical copies; planOpenLineNoteStamp resolves the owner via new openLineNoteOwnerLine (req notes -> owning task, ^prj sections -> ^prj line) and reads its birth through api.taskInstants.resolve, keeping creationNote first; no ledger-tools means stamp. Shared vectors NS18-NS32 (gate: birth minute, ±1 min, legacy, yesterday same time, backdate, signer, canonical, mismatch, misplaced, recurring, midnight, closed task, no owner) run in Rust and all four bundles; NS33-NS36 (owner) run in the cycler (README explains Rust capture targets by block ID). Verified: just check green (fmt, clippy, all tests incl. 5 new capture gate tests); npm test green (12409 pass, 0 fail); just docs-check and npm run docs:check green; bob plugins sync deployed 4 plugins on athena (apollo and the Mac still need bob plugins sync). Docs: capture.md (new 'A note in its task's birth minute' section + table row), date-marks.md stamps, task-instants.md rollout, plugins task-status-cycler.md. Memory (authorized): glossary:note-bullet Content updated; new decisions strand task-lines-carry-birth-and-close-minutes; sase memory init + just docs-gen rerun.

## Dependencies

- **Depends on:** [bob-cli-y6.11](bob-cli-y6.11.md) ✓ · ⧖ 2026-12-14
- **Depends on:** [bob-cli-y6.9](bob-cli-y6.9.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.12/README.md) | [bob-cli-y6.12](bob-cli-y6.12.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c4aed87`](https://github.com/bobs-org/bob-cli/commit/c4aed87ad94afc80f7508ef21754067236db23bc) | feat(capture)!: leave notes filed in their task's birth minute unstamped | [bob-cli-y6.12](bob-cli-y6.12.md) | 2026-12-15 05:41:23 EST |
| bob-plugins | [`bob-plugins@1b03da7`](https://github.com/bobs-org/bob-plugins/commit/1b03da71532d1de351ce5cd170e7b725a97a647b) | feat(tasks): leave notes finished in their task's birth minute unstamped | [bob-cli-y6.12](bob-cli-y6.12.md) | 2026-12-15 05:42:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.11.1.land][1] | Check sibling phase status for fixture drift and integration | 1 |
| read-by | [agent:bob-cli-y6.12][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.12/README.md

<!-- sase:referenced-by:end -->
