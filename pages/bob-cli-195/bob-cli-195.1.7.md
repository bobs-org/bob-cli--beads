# Bead: bob-cli-195.1.7 — The Mac panel shows the badge and what closed

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.7` · **Size:** small
**Created:** 2026-12-27 23:04:04 EST · **Closed:** 2026-12-28 08:03:37 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

mac: add the completes-later badge to the relation card and show bob's closed and held lines in the capture preview, using bob's text as sent.

## Notes

[2026-12-28T13:03:37Z · bob-cli-195.1.7--4] Landed bob-mac-capture 16060aa93c5dd254a1d58a0befb0ca9d09340828 on master. The neutral ✓ completes later badge uses Bob’s flag and the preview displays Bob’s closed and held text verbatim. Tests cover old and new JSON, malformed optional fields, and per-link and batch messages. Monitor twqrnj51dtz8 passed athena just portable-check (4,120 tests, 2 skipped, 0 failures), the scratch Mac debug bundle and just typecheck-tests, mounted just docs-check with the prebuilt Bob, and pre-landing Scripts/macos-ci-check at https://github.com/bobs-org/bob-mac-capture/actions/runs/52293208586. Post-push monitor fgxhkjwwj3ht ran Scripts/macos-ci-check --landed and exited 0. It verified the exact tree 6a4352f81c54eb9005c1ab2d286eff3c171fe0ab against that passing run on snapshot 6f5b5e23b087f7e533dc4ecf7becb9be5fd6216a. A local git diff also confirmed identical files. The separate master run https://github.com/bobs-org/bob-mac-capture/actions/runs/52299630108 checks the landed bundle stamp. No epic symbols remain for this phase.

## Dependencies

- **Depends on:** [bob-cli-195.1.2](bob-cli-195.1.2.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-195.1.4](bob-cli-195.1.4.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.8](bob-cli-195.1.8.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.7.md) | [bob-cli-195.1.7](bob-cli-195.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@16060aa`](https://github.com/bobs-org/bob-mac-capture/commit/16060aa93c5dd254a1d58a0befb0ca9d09340828) | feat(capture): show when a relation will finish a waiting task | [bob-cli-195.1.7](bob-cli-195.1.7.md) | 2026-12-28 07:56:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.7--3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.7.md

<!-- sase:referenced-by:end -->
