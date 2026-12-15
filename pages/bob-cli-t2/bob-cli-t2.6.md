# Bead: bob-cli-t2.6 — Capture offers, -g, hint, and covered warnings

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.6` · **Size:** medium
**Created:** 2026-12-02 13:32:20 EST · **Closed:** 2026-12-02 17:49:28 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

capture: attach `gap_note` offers to successful captures, add `-g/--gap-note`, the terminal hint, `gap_note_covered` warnings, and the picker suffix.

## Notes

[2026-12-02T22:49:09Z · bob-cli-t2.6] PROPOSED FOLLOW-UP: vault_cache.rs and vault_cache/mod.rs both exist on master (t2.11 added the directory module without deleting the file), so rustc E0761 fails cargo fmt --all and just check identically on the clean base tree.

[2026-12-02T22:49:13Z · bob-cli-t2.6] PROPOSED FOLLOW-UP: just check clippy -D clippy::collapsible_if fails on clean-tree capture_drawers.rs:491/648 and relation_labels/scan.rs:224/490; not caused by this capture phase.

[2026-12-02T22:49:28Z · bob-cli-t2.6] Capture attaches additive gap_note JSON (offer/written), -g/--gap-note stages an upsert in the same batch, human hint/receipt print, gap_note_covered warnings fire on fill, and capture-complete whole-gap rows suffix the first note. Verified: tests/cli/capture/gap_note.rs (12), picker suffix, capture help -g, capture_flag_guard, capture::pomodoro (380), docs-gen CLI reference. Dry-run omits gap_note; existing dry/real JSON helper now allows that additive field. Pre-existing vault_cache.rs vs vault_cache/mod.rs collision and collapsible_if clippy errors fail identically on the clean base tree (PROPOSED FOLLOW-UP notes).

## Dependencies

- **Blocks:** [bob-cli-t2.12](bob-cli-t2.12.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t2.13](bob-cli-t2.13.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t2.5](bob-cli-t2.5.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.6/README.md) | [bob-cli-t2.6](bob-cli-t2.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e0544cd`](https://github.com/bobs-org/bob-cli/commit/e0544cdbee7f18d7148a12ef0ce81bf72ff9ba75) | feat(capture): attach Gap Note offers, -g, hint, and covered warnings | [bob-cli-t2.6](bob-cli-t2.6.md) | 2026-12-02 17:50:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.6][1] | Need the phase scope and remaining notes before compile-fix | 4 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->
