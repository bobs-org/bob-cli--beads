# Bead: bob-cli-t6.8.1.2 — Plugins and config follow the re-rooted tree

[Bead Pages](../README.md) / [bob-cli-t6.8.1](bob-cli-t6.8.1.md) / bob-cli-t6.8.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.md) · **Assignee:** `bob-cli-t6.8.1.2` · **Size:** medium
**Created:** 2026-12-02 20:20:57 EST · **Closed:** 2026-12-02 21:15:45 EST
**Plan:** [202612/areas\_reroot.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/areas_reroot.md)

## Description

plugins-reroot: give top-level areas a real up stop to root.md under a "Top level" ring, keep the vault root out of crumbs, move the areas-report fallback and the JS area-hue map to the vault root, prove the live Areas cabinet on the Root Card in isolated Obsidian, add the bob-areas-vault-root-v1 marker, and open root Areas by default in Bryan's chezmoi config.

## Notes

[2026-12-03T02:15:19Z · bob-cli-t6.8.1.2] PROPOSED FOLLOW-UP: bob-cli docs-check word budgets — npm run docs:check from bob-plugins fails lint on five bob-cli reference pages already over cap on clean HEAD 9ad2f2c (configuration 6044, json-outputs 6117, bob-ledger-tools 6340, bob-navigation-hotkeys 6077, vault-format 6092; cap 6000). Plugin inventory is current; this phase did not grow those pages.

[2026-12-03T02:15:33Z · bob-cli-t6.8.1.2] PROPOSED FOLLOW-UP: @codemirror/state missing in this environment — scripts/test-ledger-tools-daily-context-incremental.cjs and scripts/test-editor-update-cpu-performance.cjs fail MODULE_NOT_FOUND; reproduced on the clean stashed tree. 11115 other unit tests and 35/36 perf tests passed.

[2026-12-03T02:15:45Z · bob-cli-t6.8.1.2] Verified plugins-reroot: ledger-tools 1.187.0 with marker bob-areas-vault-root-v1; live root-card e2e GO (41/41 including Areas cabinet -2 and -- ladder, LIFE, ↑ root.md, no root crumb, 32 shots); tree-walk e2e GO (mixed vault leftover [[area]] ring); chezmoi cabinets.root.areas open; focused suites pass; bob plugins sync deployed from 13e52c5 without -F. npm test and docs:check failures reproduce on clean HEAD (PROPOSED FOLLOW-UP). Memory writes left to vault-reroot.

## Dependencies

- **Blocks:** [bob-cli-t6.8.1.3](bob-cli-t6.8.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.2/README.md) | [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@c30348e`](https://github.com/bobs-org/bob-plugins/commit/c30348e43368113e867a7964e1b31c6ec29d6eb7) | feat(ledger-tools): hang top-level areas from the vault root | [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) | 2026-12-02 21:17:36 EST |
| chezmoi | [`chezmoi@8af73c6`](https://github.com/bbugyi200/dotfiles/commit/8af73c6641aa084f94835d1f5e5ae7332e1d9c3e) | feat(bob): open the Root Card Areas cabinet by default | [bob-cli-t6.8.1.2](bob-cli-t6.8.1.2.md) | 2026-12-02 21:18:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.8.1.2][1] | Need remaining notes, children, and full description after truncated first read | 7 |
| read-by | [agent:bob-cli-t6.8.1.3][2] | Check what prior phases landed and their notes | 1 |
| read-by | [agent:bob-cli-t6.8.1.3--1][2] | Need the plugins-reroot commit and marker version to cite as evidence in decisions:areas-hang-from-the-vault-root | 1 |
| read-by | [agent:bob-cli-t6.8.1.land--1][3] | Re-read phase .2 notes for new follow-ups and required triage before closing Areas re-root | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.8.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md

<!-- sase:referenced-by:end -->
