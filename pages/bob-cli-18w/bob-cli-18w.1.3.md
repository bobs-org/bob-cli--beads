# Bead: bob-cli-18w.1.3 — Capture: ^ names the row it ends

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.3` · **Size:** medium
**Created:** 2026-12-27 13:49:16 EST · **Closed:** 2026-12-27 18:26:13 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

capture-ids: let a trailing ^id name any requirement or nested note in task drafts, open the ID prompt for that row on a lone ^, and refuse clashes with a free name. Breaking grammar change.

## Notes

[2026-12-27T22:21:25Z · bob-cli-18w.1.3] PROPOSED FOLLOW-UP: bob capture can file a new task inside a code fence — in a note with no "## Tasks" heading whose last task-looking line sits in a fenced example, "Ship import @db" is written after that line, before the closing ```, so it is never a live task. Reproduces on 6dd8bd9e7 without this phase: db.md with one "- [ ] #task Ship export ^export" row followed by a fence holding "- [ ] #task Only an example ^fenced".

[2026-12-27T22:21:33Z · bob-cli-18w.1.3] PROPOSED FOLLOW-UP: scripts/dev/bench_capture is slow and noisy on athena — it copies the whole live Bob cache once per binary before timing (21 lanes at 10 runs did not finish in 4m40s; the same suite on a cloned vault with a small cache took 20-60s), and it times all of one binary before the other, so one burst of host load showed the (( lane +54% when interleaved runs put it at -1%.

[2026-12-27T23:26:13Z · bob-cli-18w.1.3] A trailing ^id names the requirement or nested note it ends in all four task drafts (single task, list, existing task, new project), and in templates and target runs. A lone ^ reports block_id and prompts for that row: its own owner_line, an in-place splice, and used = the IDs of the note plus the other IDs of the draft. A clash with the note or the draft is refused as block_id_in_use with a free name, by one function behind capture-parse, --dry-run, and the commit. Lines that arrive with a paste or an earlier move are checked once planned. Grammar 65.

Also changed by the one name rule: a new task ID is now refused when any row uses it in another case, or a quoted row uses it.

Verified: sase tool run check passed (c4d2de41eaa4a01c22b3b1fa32d25d9c) on 97863cafc plus this phase. After that, only docs/reference/compatibility.md and its docs test stub changed, and b74eb4582 (templates) was merged in: the template, row ID, and CLI reference tests and just docs-check pass on that tree.

Bench, athena release A/B on a clone of the vault, p50 before -> after ms: parse-plain 8.8 -> 9.3, parse-link 9.1 -> 9.3, complete-caret 28.2 -> 27.5, dry-run-plain 15.9 -> 15.6, dry-run-routed 33.6 -> 33.0; a draft with two named rows: parse 20.2 -> 22.2, dry run 70.0 -> 71.6. No lane is over the 20% gate. IDs come from the note-block-ids cache. Full table in docs/develop/capture-performance.md. No Mac run was made.

## Dependencies

- **Depends on:** [bob-cli-18w.1.1](bob-cli-18w.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.11](bob-cli-18w.1.11.md) ◐ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.4](bob-cli-18w.1.4.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.3/README.md) | [bob-cli-18w.1.3](bob-cli-18w.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f227f55`](https://github.com/bobs-org/bob-cli/commit/f227f55760b84df7bfe59a2469ee24a933919e67) | feat(capture)!: let a trailing ^id name any requirement or nested note | [bob-cli-18w.1.3](bob-cli-18w.1.3.md) | 2026-12-27 18:27:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.3][1] | Check for changes before closing | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.3/README.md

<!-- sase:referenced-by:end -->
