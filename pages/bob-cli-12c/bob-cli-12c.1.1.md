# Bead: bob-cli-12c.1.1 — Serve Go To rows through an explicit capture-complete flag

[Bead Pages](../README.md) / [bob-cli-12c.1](bob-cli-12c.1.md) / bob-cli-12c.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12c](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.md) · **Assignee:** `bob-cli-12c.1.1` · **Size:** medium
**Created:** 2026-12-21 22:15:48 EST · **Closed:** 2026-12-21 23:00:40 EST
**Plan:** [202612/ctrl\_f\_go\_to.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ctrl_f_go_to.md)

## Description

goto-flag: Add `bob capture-complete -g/--goto tasks|notes` in bob-cli. It serves the existing Go To rows for a plain query, with no draft grammar. Purely additive.

## Notes

[2026-12-22T04:00:23Z · bob-cli-12c.1.1] Contract for mac-ctrl-f: `bob capture-complete -a -g tasks|notes -c <cursor> -f json -- <query>`. replacement, picker.marker_range, and picker.trigger_removal_range all cover the whole TEXT; picker.scope_token is "tasks" or "notes"; query and action_continuation_keys are omitted. An older bob rejects it with exit 2 and "unexpected argument (quoted) --goto found", in the JSON error envelope when -f json comes before --goto on the command line, otherwise as plain stderr. The wrong history flag (-C with notes, -A with tasks) is a JSON usage error under -f json; clap conflicts such as --open-first print plain stderr.

[2026-12-22T04:00:31Z · bob-cli-12c.1.1] PROPOSED FOLLOW-UP: just docs-check is red on clean base d68ca210 for two causes outside this phase — (1) lint word caps on mounted bob-plugins pages bob-ledger-tools.md (6029/6000) and bob-navigation-hotkeys.md (6026/6000), reproduced here with this work stashed; tracked by task beads bob-cli-zb and bob-cli-rs. (2) published URLs: decision strand task-pickers-toggle-closed-with-cmd-x cites docs/block-id-prompt.md, which has no built page; the text is already in the committed docs/develop/decisions.md, and it is also noted on bob-cli-129.1.1. Fixing (2) edits a decision note, which this epic does not authorize.

[2026-12-22T04:00:40Z · bob-cli-12c.1.1] Added capture-complete -g/--goto tasks|notes with help, guard, docs, and tests; grammar stays 54 and /query and //query are unchanged. Verified: cargo fmt --check, the just clippy gate, and the full workspace tests (10668 lib, 5357 cli, every other test binary, doctests) pass, run as the separate parts of just check; just check-scripts passes. just docs-check does NOT pass end to end: lint and published URLs fail for causes already on base (see follow-up note); every other docs gate passes. Bench on athena, 20 runs, installed bob vs new release: complete-slash p50 187.9 -> 182.6 ms, p95 197.1 -> 196.4 ms, identical 684 rows. No Mac bench was run.

## Dependencies

- **Blocks:** [bob-cli-12c.1.2](bob-cli-12c.1.2.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-12c.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12c.1.1/README.md) | [bob-cli-12c.1.1](bob-cli-12c.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`59e2e98`](https://github.com/bobs-org/bob-cli/commit/59e2e985031e0717b390ae510bb6ad67f7b2b253) | feat(capture-complete): search the Go To rows with -g/--goto | [bob-cli-12c.1.1](bob-cli-12c.1.1.md) | 2026-12-21 23:01:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.2--2][1] | This phase added the goto field the new test lacks | 1 |
| read-by | [agent:bob-cli-12c.1.1][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12c.1.1/README.md

<!-- sase:referenced-by:end -->
