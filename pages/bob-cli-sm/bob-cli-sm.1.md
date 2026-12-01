# Bead: bob-cli-sm.1 — Default-fit rule, JSON contract, vectors, and docs in bob-cli

[Bead Pages](../README.md) / [bob-cli-sm](README.md) / bob-cli-sm.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ii](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ii.md) · **Assignee:** `bob-cli-sm.1` · **Size:** medium
**Created:** 2026-12-01 09:55:55 EST · **Closed:** 2026-12-01 10:46:07 EST
**Plan:** [202612/bare\_start\_fits\_before\_next\_event.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bare_start_fits_before_next_event.md)

## Description

cli-default-fit: implement the default-fit rule at every start site, add pomodoro_start.default_fit and the pomodoro_fits_before_event warning and human line, extend the shared meet_event_run vectors, retarget existing tests to counted lengths, and update capture docs and CLI help.

## Notes

[2026-12-01T15:46:07Z · bob-cli-sm.1] Implemented default-fit behavior and JSON/docs coverage; just check, just docs-gen, just docs-check, and git diff --check passed; epic-symbol check is clear.

## Dependencies

- **Blocks:** [bob-cli-sm.2](bob-cli-sm.2.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sm.3](bob-cli-sm.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sm.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.1/README.md) | [bob-cli-sm.1](bob-cli-sm.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c0f1db2`](https://github.com/bobs-org/bob-cli/commit/c0f1db2aeff1bedad2b0754dd607fd7822201ed0) | feat(capture)!: fit default-length Pomodoros before events | [bob-cli-sm.1](bob-cli-sm.1.md) | 2026-12-01 10:47:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sm.1][1] | Need all phase notes and attachments to detect prior unfinished work | 2 |
| read-by | [agent:bob-cli-sm.3][2] | Need phase 1 close notes and what landed so this phase can copy vectors instead of redoing CLI work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sm.3/README.md

<!-- sase:referenced-by:end -->
