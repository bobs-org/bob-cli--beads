# Bead: bob-cli-s9.10.1.2 — Cache note facts without freezing cross-note classification

[Bead Pages](../README.md) / [bob-cli-s9.10.1](bob-cli-s9.10.1.md) / bob-cli-s9.10.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.2` · **Size:** medium
**Created:** 2026-11-30 18:29:59 EST · **Closed:** 2026-11-30 22:06:51 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

## Description

snapshot-facts: add reusable note-local frontmatter and body facts; migrate VaultSnapshot loading while rebuilding album claims, role classification, links, and overlays from current inputs; verify props and notebook consumers.

## Notes

[2026-12-01T03:06:51Z · bob-cli-s9.10.1.2] snapshot-facts done: VaultSnapshot::load now uses shared vault-cache namespace snapshot-facts with per-file frontmatter/body facts; album declarations and role classification rebuilt from current inputs every load. Added vault_cache::load_namespace_lenient for partial-snapshot error policy. Verified: 9 new tests/snapshot_cache.rs pass (warm poison, cross-binary, album-only/delete reclassification, malformed schema, retention transition, invalid UTF-8 parity, concurrent envelope, props parity); notebooks/albums/records/props suites pass (559 lib tests); tasks_cache still green; cargo fmt + project clippy gate pass. Measured (debug bin, 301-note synth vault): notebooks list cold 120ms/warm 89ms/bypass 91ms with identical outputs; props show parity cold==warm==bypass; snapshot-facts envelope 257KB. No epic-symbol leftovers.

## Dependencies

- **Depends on:** [bob-cli-s9.10.1.1](bob-cli-s9.10.1.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10.1.5](bob-cli-s9.10.1.5.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10.1.6](bob-cli-s9.10.1.6.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.2/README.md) | [bob-cli-s9.10.1.2](bob-cli-s9.10.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3a7d4ab`](https://github.com/bobs-org/bob-cli/commit/3a7d4ab3bd187c2518bcf634ad022c29dd9ee651) | feat(notebooks): lenient vault cache with snapshot facts and parity tests | [bob-cli-s9.10.1.2](bob-cli-s9.10.1.2.md) | 2026-11-30 22:08:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.10.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-s9.10.1.3][2] | Need parent DECISIONS and prior phase close notes to check landed work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.3/README.md

<!-- sase:referenced-by:end -->
