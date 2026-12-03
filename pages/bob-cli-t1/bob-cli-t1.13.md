# Bead: bob-cli-t1.13 — App-memory snapshots for open-task pickers and type menus

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.13` · **Size:** medium
**Created:** 2026-12-02 09:13:16 EST · **Closed:** 2026-12-03 03:00:59 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-snapshots: extend the CaptureTargetsCache/NoteGotoSnapshotStore pattern to the open-task picker pools (+, :, /) and the empty-query # and = catalogs, so pickers open from memory and bob stays authoritative. Opt into bob's open-first &/~/(( payloads with lazy closed history and an older-bob fallback.

## Notes

[2026-12-02T16:31:43Z · bob-cli-t1.6] bob-cli-t1.6 adds `-O/--open-first` for `&`, `~`, `~~`, and `((` completion. It returns open non-archive rows plus additive `omitted_closed_tasks` (count of closed/archive rows omitted); `-C/--closed-tasks` returns closed/archive history and conflicts with `-O`. Omitting both flags preserves the default payload. Please wire Mac Capture to request `-O`, lazily request `-C` for history, and retain your documented fallback for older Bob binaries.

[2026-12-03T07:58:08Z · bob-cli-t1.13] PROPOSED FOLLOW-UP: Bring the unrelated Bob CLI docs pages reported by just docs-check under their word budgets; docs/reference/mac-capture/protocol.md is within its cap, but the combined docs check remains red.

[2026-12-03T08:00:59Z · bob-cli-t1.13] Implemented bounded completion snapshots, cache-backed picker pools, open-first fallback, and lazy closed history. Verified CaptureCore build, Swift syntax parse, diff check, and protocol word budget. just docs-check remains red on unrelated docs budgets; Mac typecheck was unavailable.

## Dependencies

- **Depends on:** [bob-cli-t1.11](bob-cli-t1.11.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.12](bob-cli-t1.12.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.6](bob-cli-t1.6.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.13/README.md) | [bob-cli-t1.13](bob-cli-t1.13.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@5b326c4`](https://github.com/bobs-org/bob-mac-capture/commit/5b326c4f220851d6093fb7f5cc45c4fec6005349) | feat(capture): cache completion snapshots and lazy history | [bob-cli-t1.13](bob-cli-t1.13.md) | 2026-12-03 03:02:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.13][1] | Need the phase scope, design file, notes, and epic decisions before continuing assigned work | 2 |
| read-by | [agent:bob-cli-t1.6--2][2] | Confirm the capture parser open-first contract handoff note before closing related phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.6.md

<!-- sase:referenced-by:end -->
