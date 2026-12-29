# Bead: bob-cli-19o.1.2 — The Obsidian plugins read the same key

[Bead Pages](../README.md) / [bob-cli-19o.1](bob-cli-19o.1.md) / bob-cli-19o.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19o--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.md) · **Assignee:** `bob-cli-19o.1.2` · **Size:** medium
**Created:** 2026-12-28 16:18:15 EST · **Closed:** 2026-12-28 17:23:43 EST
**Plan:** [202612/vault\_root\_named\_life.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_named_life.md)

## Description

plugins-name: replace the hard-coded root.md in bob-ledger-tools and bob-navigation-hotkeys with the configured name, and relabel the Root Card and its LIFE row.

## Notes

[2026-12-28T22:23:27Z · bob-cli-19o.1.2] PROPOSED FOLLOW-UP: Pre-existing apollo load/compile-lock check failures corroborated during plugins-name verification — (1) bob-cli-w5: scripts/test-editor-update-cpu-performance.cjs "synthetic editor updates fit CPU budgets (typing vs cursor)" exceeded 12.5 ms under load ~10-21 and reproduced identically on clean base c14997c0 (13.01 ms on base vs 13.47 ms on our tree); (2) bob-cli-10f: scripts/test-ledger-tools-task-tags.cjs:180 hit 300 s spawnSync cargo ETIMEDOUT during full test:unit while apollo-rustc-wrapper queued behind another workspace; (3) bob-cli-12q: scripts/test-task-status-cycler-today-links.cjs:435 flaked once under full test:unit load and passed 24/24 on immediate rerun; (4) bob-cli-141: npm run docs:check passed all 7 plugin/docs stages (lint 0 errors, drift, Zensical strict build, 329 published URLs, 125,658 lychee links, 319 edit links, 150 search smoke cases) then hit the 10-minute cargo build timeout on executable first-day tutorial waiting on apollo-rustc-wrapper; (5) bob-cli-z7: test-block-id-prompt-task-links-api-performance.cjs hit 13.00 ms under load 21.8 and passed 4/4 at 10.00 ms on rerun.

[2026-12-28T22:23:43Z · bob-cli-19o.1.2] HANDOFF for cutover (bob-cli-19o.1.3): shipped vault.root_file config support in bob-plugins (base c14997c0, committed by host finalizer): bob-ledger-tools 1.231.0 (marker bob-vault-root-file-v1) and bob-navigation-hotkeys 2.148.0 (marker bob-vault-root-file-v1). Both plugins load byte-identical 012-vault-root-file-twin.js right after 011-shared-config-snapshot-twin.js (reading BOB_CONFIG_FILE -> XDG -> ~/.config/bob/config.yml at module load, validating against the shared table, warning once on invalid values, defaulting to root on missing/unreadable/invalid/mobile), remove all hard-coded root.md literals in plugins/*/src (guarded by test), relabel Root Card kicker/accessible name (LIFE / Life: Bugyi’s Obsidian) and lint chips (<stem> has a type/parent), rename LIFE row to AREAS under every name, render 🌳 LIFE album slice badges while keeping data-album-slice=root and project ROOT pill, name the file in navigation notices (Already at the vault root (life.md)), update 12 docs pages, and bump both manifests + rebuilt bundles (bob-navigation-hotkeys/main.js 6,730,102 <= 6,730,475 ceiling). Verified: npm ci, npm run build, npm run docs:gen, npm run validate (15/15 valid); 217/217 targeted tests across all 15 affected/new suites + both E2E --self-tests; full test:unit (15,526/15,538; only 1 own bug fixed & re-verified + bob-cli-12q & bob-cli-10f) and test:perf (72/75; nav-groups-tree passed, bob-cli-z7 & expanded workload passed on rerun, bob-cli-w5 reproduced identically on clean base c14997c0); docs:check passed all 7 docs/link/build/search stages before hitting bob-cli-141 compile-lock timeout on tutorial cargo build; real isolated Obsidian on athena: obsidian-root-card-e2e.cjs GO 41/41 (32/32 shots, 0 exceptions) for both --root-file root and --root-file life (light & dark wide/narrow screenshots visually inspected), obsidian-tree-walk-e2e.cjs PASS 145/145 (24/24 shots, 0 errors, 0 bob spawns) for both root and life, pre-sync smoke:obsidian PASS (layout-ready 569 ms, heap 73.3 MiB), isolated bob plugins sync --no-pull (dry-run + real, no -F, never touched ~/bob) 43 copied / 0 skipped, post-sync smoke:obsidian --deployed-vault PASS (layout-ready 326 ms, heap 76.1 MiB, deployed vault checked, 0 exceptions).

## Dependencies

- **Blocks:** [bob-cli-19o.1.3](bob-cli-19o.1.3.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19o.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19o.1.2/README.md) | [bob-cli-19o.1.2](bob-cli-19o.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@f1a5ad7`](https://github.com/bobs-org/bob-plugins/commit/f1a5ad710711f2d524bdd57dc3223570339e4a0b) | feat(vault-root): read vault.root\_file from config and relabel Root Card | [bob-cli-19o.1.2](bob-cli-19o.1.2.md) | 2026-12-28 17:25:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19o.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-19o.1.3--4][2] | Get landed plugins-name commit SHA for decision record citations | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19o.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.1.3.md

<!-- sase:referenced-by:end -->
