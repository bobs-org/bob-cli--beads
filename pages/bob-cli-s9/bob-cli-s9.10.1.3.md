# Bead: bob-cli-s9.10.1.3 — Cache project parsing and preserve current schedule judgments

[Bead Pages](../README.md) / [bob-cli-s9.10.1](bob-cli-s9.10.1.md) / bob-cli-s9.10.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.3` · **Size:** medium
**Created:** 2026-11-30 18:29:59 EST · **Closed:** 2026-11-30 22:46:46 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

## Description

project-facts: migrate projects list and typed-note parsing to shared per-file facts, recompute schedule and cross-note results after load, and measure projects, plan, and walks without weakening writer preimages.

## Notes

[2026-12-01T03:46:46Z · bob-cli-s9.10.1.3] Migrated projects list and walk_typed_notes onto the shared project-facts namespace (schema 1, input project-facts-v1). Byte-derived frontmatter, task candidates, raw schedules, typed-note membership, and diagnostics are cached; dash visibility and parent resolution recompute after load. Catalogs still re-parse from cached typed-note bytes. Writer sync keeps VaultSnapshot preimages.

Verified: cargo test --test projects_cache (9: poison warm-hit + BOB_NO_CACHE, copied-binary identity, midnight shown recount, parent-only edits, archive/_templates/uppercase exclusions, terminal status, vault isolation, concurrent envelope, invalid UTF-8); cargo test --lib native::projects::tests (70, including dash_visible_count_follows_today_without_reparsing); just lint; just docs-check. CLI held-lock miss is in-process only (core vault_cache unit tests; same skip as snapshot-facts).

Release benches on athena against /home/bryan/bob (7628 notes), private XDG_CACHE_HOME, 3 runs + 1 warmup: projects 170.9→125.5 ms, plan 391.9→214.0 ms, walks 569.4→397.5 ms (cold→warm median). Residual warm plan/walks still pay freshness, homes, and bank scans; caching project metadata does not remove that cost.

## Dependencies

- **Depends on:** [bob-cli-s9.10.1.2](bob-cli-s9.10.1.2.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10.1.4](bob-cli-s9.10.1.4.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10.1.8](bob-cli-s9.10.1.8.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.3/README.md) | [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4454c23`](https://github.com/bobs-org/bob-cli/commit/4454c239178d62552b855afd8dd3dff8ceebdead) | feat(projects): cache per-file project facts without freezing dash or parents | [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) | 2026-11-30 22:48:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.10.1.3][1] | Need full notes, DECISIONS, design file, and remaining work | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.3/README.md

<!-- sase:referenced-by:end -->
