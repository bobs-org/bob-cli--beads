# Bead: bob-cli-tv.1 — Follow engine, pin mover, vectors, capture, contract docs, and memory

[Bead Pages](../README.md) / [bob-cli-tv](README.md) / bob-cli-tv.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jn.md) · **Assignee:** `bob-cli-tv.1` · **Size:** medium
**Created:** 2026-12-03 13:35:05 EST · **Closed:** 2026-12-03 14:33:29 EST
**Plan:** [202612/gap\_notes\_follow\_their\_stretch.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes_follow_their_stretch.md)

## Description

follow-core: pure follow engine (exact write rule plus proven ledger rule), write::move_pin, a Rust-only follow vector fixture, capture staging with additive gap_note.moved JSON and a human line, the Gap Notes contract docs, and the memory decisions.

## Notes

[2026-12-03T19:33:20Z · bob-cli-tv.1] PROPOSED FOLLOW-UP: just check clippy gate still fails on clean base with the three pre-existing collapsible_if errors (pomodoro_close.rs:368,385 and clip_placement.rs:489); tracked by task bead bob-cli-tf. Verified identical on clean worktree at HEAD 617149f8; follow-core adds no new clippy errors.

[2026-12-03T19:33:29Z · bob-cli-tv.1] follow-core done. Engine src/native/gap_notes/follow.rs (exact write + ledger repair, proven_move) and write::move_pin with strict follow_vectors fixture (7 move + 15 follow vectors) all green. Capture reuses before/after joins (zero new DaySpan work), additive gap_note.moved JSON + dim human lines (would-move on dry runs, JSON omits gap_note on dry runs). Tests: lib gap_notes 53 pass, cli capture::gap_note 18 pass (7 new), docs-check 449 pass. Docs: gap-notes Following section + Capture/moved + writer/move_pin + vectors, capture.md filling-gaps line, json-outputs moved. Memory: new decisions:gap-notes-follow-their-stretch, superseded-in-part gap-notes-are-pin-keyed-annotations, rewrote glossary:gap-note; sase memory init + just docs-gen regenerated. Bench dry-run p50 before->after (installed bob, same binary, 3 runs): plain 9.9->10.2, routed 17.3->16.3, typed 20.7->25.8, start 20.6->17.7, link 46.4->53.2 ms; deltas are noise on identical binary (typed/link swing on re-run confirms); follow shares covered_warnings joins so lane gains no extra day-span work. Pre-existing clippy collapsible_if (3 errors) reproduces on clean base, tracked by bob-cli-tf (see PROPOSED FOLLOW-UP note).

## Dependencies

- **Blocks:** [bob-cli-tv.2](bob-cli-tv.2.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tv.3](bob-cli-tv.3.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tv.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.1/README.md) | [bob-cli-tv.1](bob-cli-tv.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`dad9132`](https://github.com/bobs-org/bob-cli/commit/dad9132916866c1991a032d7d24fd76db890b7cd) | feat(gap-notes): Gap Notes follow their stretch (follow-core) | [bob-cli-tv.1](bob-cli-tv.1.md) | 2026-12-03 14:51:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tv.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-tv.3][2] | Need phase 1 follow-up notes for the inherited Clippy failure that blocks this phase's just check | 1 |
| read-by | [agent:bob-cli-tv.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md

<!-- sase:referenced-by:end -->
