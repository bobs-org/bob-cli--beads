# Bead: bob-cli-sg.1 — bob capture-parse reports close-line newline edits

[Bead Pages](../README.md) / [bob-cli-sg](README.md) / bob-cli-sg.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gp.f0.f0` · **Assignee:** `bob-cli-sg.1` · **Size:** medium
**Created:** 2026-11-30 17:12:46 EST · **Closed:** 2026-11-30 18:06:33 EST
**Plan:** [202611/ctrl\_j\_close\_log\_bullet.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/ctrl_j_close_log_bullet.md)

## Description

bob_newline_edits: add the additive top-level `newline_edits` array to `capture-parse` JSON. Each entry moves a lone inline Work Log entry on a close or past line onto its own bullet. bob verifies every edit by re-parsing the edited draft. Includes tests, help text, and docs.

## Notes

[2026-11-30T23:06:13Z · bob-cli-sg.1] PROPOSED FOLLOW-UP: just lint fails on unused BTreeSet import in src/native/task_dependencies/moved_tests.rs:11 — reproduces on clean master 8f14d096

[2026-11-30T23:06:19Z · bob-cli-sg.1] PROPOSED FOLLOW-UP: just docs-check fails on docs/reference/mac-capture/capture-panel.md (6010/6000 words) and protocol.md (6025/6000) — reproduces on clean master 8f14d096

[2026-11-30T23:06:33Z · bob-cli-sg.1] Verified capture-parse newline_edits: unit tests for worked examples, dangling, omit list including x foo = x bar, bulk offsets, and CRLF; cargo test --lib capture_language (969 ok); cargo test --lib native::capture_parse (46 ok including json_shape_is_stable); cargo test --test cli capture (2299 ok including parse_newline_edits and dry-run match); cargo test --test cli docs_reference; cargo check; just fmt; just docs-gen. Manual: capture-parse -f json -- 'x=build3 2 athena agent' reports one close_log_entry_bullet edit (caret 23..23, range 8..23, replacement newline-bullet, cursor 28). just lint and just docs-check fail identically on clean master 8f14d096 (recorded as PROPOSED FOLLOW-UP). Did not run full just test. Grammar 40 unchanged. Did not close parent bob-cli-sg.

## Dependencies

- **Blocks:** [bob-cli-sg.2](bob-cli-sg.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sg.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.1/README.md) | [bob-cli-sg.1](bob-cli-sg.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ce353b`](https://github.com/bobs-org/bob-cli/commit/9ce353b8073b3b7fb91bedf9d48dcb8274613b77) | feat(capture): report newline edits that move an inline Work Log entry onto its own bullet | [bob-cli-sg.1](bob-cli-sg.1.md) | 2026-11-30 18:07:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.10.1.1][1] | Check whether an existing task tracks the clean-base unused BTreeSet lint failure | 1 |
| read-by | [agent:bob-cli-sg.1][2] | Need the phase scope, design file, DECISIONS, and notes before continuing leftover work | 3 |
| read-by | [agent:bob-cli-sg.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md

<!-- sase:referenced-by:end -->
