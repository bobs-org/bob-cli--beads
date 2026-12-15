# Bead: bob-cli-t2.9 — Obsidian ribbon rings, tooltips, and Stats Dash notes

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.9` · **Size:** medium
**Created:** 2026-12-02 13:32:21 EST · **Closed:** 2026-12-02 18:23:34 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

obsidian_marks: draw rings and noted tooltips on Day Strip and week ribbons, add note actions, and show notes in the Stats Dash gap family.

## Notes

[2026-12-02T23:23:19Z · bob-cli-t2.9] PROPOSED FOLLOW-UP: npm test unit/perf fail MODULE_NOT_FOUND for the locked @codemirror/state dep in test-ledger-tools-daily-context-incremental.cjs and test-editor-update-cpu-performance.cjs — reproduces identically on clean HEAD (this workspace has no node_modules); same report already on closed bob-cli-t2.7

[2026-12-02T23:23:34Z · bob-cli-t2.9] Verified Day Strip rings, noted tooltips, Alt+Click/n/past-day open, GAPS caption, week compact rings plus N of M, Stats note text, Add/Edit chips, and by_note list. Focused tests 36/36 (day-ribbon, stats-span, period-strip-when). npm test: two MODULE_NOT_FOUND failures for the locked CodeMirror state dep reproduce identically on clean HEAD; recorded as PROPOSED FOLLOW-UP citing bob-cli-t2.7. docs/bob-ledger-tools.md updated; bob plugins sync --no-pull deployed bob-ledger-tools.

## Dependencies

- **Blocks:** [bob-cli-t2.10](bob-cli-t2.10.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t2.8](bob-cli-t2.8.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.9/README.md) | [bob-cli-t2.9](bob-cli-t2.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cfffc8b`](https://github.com/bobs-org/bob-plugins/commit/cfffc8b296b76a31e27d8e6f4c30d8e2e3cff301) | feat(gaps): paint Gap Note rings, captions, and Stats Dash notes | [bob-cli-t2.9](bob-cli-t2.9.md) | 2026-12-02 18:24:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.9][1] | Need the phase scope and design file | 5 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.9/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->
