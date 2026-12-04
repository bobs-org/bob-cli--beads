# Bead: bob-cli-s9.15.1.6 — Cache chip context and update only affected spans

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.6` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST · **Closed:** 2026-12-01 19:19:51 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

chips: remove repeated full-note fence scans and selection rebuilds from bob-chips Live Preview, preserving copy/run payloads and authoring behavior.

## Notes

[2026-12-02T00:19:51Z · bob-cli-s9.15.1.6] bob-chips Live Preview caches fence/frontmatter context once per document (049) and maps decorations through ChangeSets, rebuilding only dirty visible/selection/fence-affected lines (052). 150 focused copy/command chip tests passed including selection-span reuse, off-viewport fence opener refresh, two-view independence, and 35ms incremental viewport/selection budget. npm run build, npm test, npm run validate, and npm run docs:check passed. Combined CPU gate: typing best 9.17ms and cursor 5.55ms under 14ms; chips:livePreview painted 8 decorations. bob-chips bundle 436608 bytes, ceiling 458439. bob plugins sync copied bob-chips; ledger-tools overwrite was refused for concurrent bob-cli_16 uncommitted deploy at 03c68bb (no -F). No leftover --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.6/README.md) | [bob-cli-s9.15.1.6](bob-cli-s9.15.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@dd11690`](https://github.com/bobs-org/bob-plugins/commit/dd1169061f30216f6aaee6bd905c52b821c7f8ac) | perf(bob-chips): cache fence context and update only affected live chips | [bob-cli-s9.15.1.6](bob-cli-s9.15.1.6.md) | 2026-12-01 19:21:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.6][1] | Need the phase scope, design file, notes, and DECISIONS before finishing remaining work | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.6/README.md

<!-- sase:referenced-by:end -->
