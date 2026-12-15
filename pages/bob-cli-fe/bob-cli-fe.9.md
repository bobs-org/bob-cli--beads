# Bead: bob-cli-fe.9 — Present split, merge, merged links, and close names (Bob Mac Capture)

[Bead Pages](../README.md) / [bob-cli-fe](README.md) / bob-cli-fe.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.c4` · **Assignee:** `bob-cli-fe.9` · **Size:** medium
**Created:** 2026-11-01 16:00:44 EST · **Closed:** 2026-11-01 23:01:25 EST
**Plan:** [202611/merged\_pomodoros.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/merged_pomodoros.md)

## Description

mac-capture: decode and present the new span kinds, modes, needs, split/merge preview cards, merged destination rows, and close names; accept grammar 5.

## Notes

[2026-11-02T04:01:25Z · bob-cli-fe.9] Implemented grammar 5 split/merge capture presentation, merged destination and close details, picker needs, and protocol docs. Verified just portable-check (1,942 tests passed) and just docs-check (447 passed, 1 skipped). Mac host-only typecheck was unavailable because mac SSH timed out. epic-symbols reported no leftovers.

## Dependencies

- **Depends on:** [bob-cli-fe.2](bob-cli-fe.2.md) ✓ · ⧖ 2026-11-01
- **Depends on:** [bob-cli-fe.4](bob-cli-fe.4.md) ✓ · ⧖ 2026-11-01
- **Depends on:** [bob-cli-fe.5](bob-cli-fe.5.md) ✓ · ⧖ 2026-11-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-fe.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-fe.9/README.md) | [bob-cli-fe.9](bob-cli-fe.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@72daffb`](https://github.com/bobs-org/bob-mac-capture/commit/72daffb0d106a0f0a2dbed878b71725ea0e2efa6) | feat(capture): present Pomodoro split and merge previews | [bob-cli-fe.9](bob-cli-fe.9.md) | 2026-11-01 23:02:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-fe.9][1] | Check prior phase notes and remaining work | 2 |
| read-by | [agent:bob-cli-fe.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.9/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md

<!-- sase:referenced-by:end -->
