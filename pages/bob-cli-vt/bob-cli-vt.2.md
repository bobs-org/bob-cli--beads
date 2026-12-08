# Bead: bob-cli-vt.2 — block-id-prompt api.blockIdNaming v1

[Bead Pages](../README.md) / [bob-cli-vt](README.md) / bob-cli-vt.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l6.md) · **Assignee:** `bob-cli-vt.2` · **Size:** small
**Created:** 2026-12-08 06:53:33 EST · **Closed:** 2026-12-08 07:10:36 EST
**Plan:** [202612/copy\_card\_bullet\_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md)

## Description

block-id-naming-api: expose a never-rejecting nameLine API that opens the existing Block ID prompt for a given line and settles named, cancelled, or refused, with tests and API docs.

## Notes

[2026-12-08T12:10:36Z · bob-cli-vt.2] api.blockIdNaming v1 landed in bob-plugins block-id-prompt: never-rejecting nameLine ({named|cancelled|refused}) opening the existing Block ID prompt for a given line, with exactly-once settlement via modal onSettled hook; existing Ctrl+6/marker/((/Pomodoro flows byte-identical. Verified: new test-block-id-prompt-naming-api.cjs (10 tests), all 600 block-id-prompt unit tests pass, 121 related incl. nav twins pass, npm run build + build:check + docs:inventory:check + docs:check (449 passed) green, bob plugins sync deployed.

## Dependencies

- **Blocks:** [bob-cli-vt.3](bob-cli-vt.3.md) ◐ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.2/README.md) | [bob-cli-vt.2](bob-cli-vt.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@874b569`](https://github.com/bobs-org/bob-plugins/commit/874b5692563e837f0409a175f66611b56acf8595) | feat(block-id-prompt): add api.blockIdNaming v1 nameLine prompt | [bob-cli-vt.2](bob-cli-vt.2.md) | 2026-12-08 07:11:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vt.2][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.2/README.md

<!-- sase:referenced-by:end -->
