# Bead: bob-cli-27.2 — Expose and document the adjustment contract

[Bead Pages](../README.md) / [bob-cli-27](README.md) / bob-cli-27.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.21` · **Assignee:** `bob-cli-27.2` · **Size:** medium
**Created:** 2026-09-26 19:06:51 EDT · **Closed:** 2026-09-26 19:35:28 EDT
**Plan:** [202609/adjust\_pomodoro\_duration.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/adjust_pomodoro_duration.md)

## Description

editor_contract: expose additive parse and capture JSON semantics, clear human output, help, docs, and protocol tests for adjustment items.

## Notes

[2026-09-26T23:35:28Z · bob-cli-27.2] editor_contract done: pomodoro_adjust mode/span/spec plus invalid_pomodoro_adjustment diagnostics in capture_language/capture_parse, capture/capture-parse/complete help with +5/-2/mixed-draft examples, docs/capture.md and README, protocol tests for exact/whitespace/mixed/declarations/near-miss/errors/JSON. Verified: 3 new cli protocol tests pass, all 483 cli tests pass, all 903 lib tests pass, clippy clean; no epic-symbol leftovers

## Dependencies

- **Depends on:** [bob-cli-27.1](bob-cli-27.1.md) ✓ · ⧖ 2026-09-26
- **Blocks:** [bob-cli-27.3](bob-cli-27.3.md) ✓ · ⧖ 2026-09-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-27.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-27.2/README.md) | [bob-cli-27.2](bob-cli-27.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`13a212a`](https://github.com/bobs-org/bob-cli/commit/13a212a1a9faa4a550baa1cd90c1c62a863c4013) | feat(capture): expose and document Pomodoro adjustment contract | [bob-cli-27.2](bob-cli-27.2.md) | 2026-09-26 19:36:47 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-27.1][1] | Need next phase scope to avoid overlap | 1 |
| read-by | [agent:bob-cli-27.2][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-27.3][3] | Need prior phase contract to implement mac presentation | 1 |
| read-by | [agent:bob-cli-27.4.land][4] | Recheck parent descendant scope and notes before parent landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-27.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-27.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-27.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-27.4.land/README.md

<!-- sase:referenced-by:end -->
