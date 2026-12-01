# Bead: bob-cli-sd.9.1.1 — Parse moving closing-label policies in both plugin consumers

[Bead Pages](../README.md) / [bob-cli-sd.9.1](bob-cli-sd.9.1.md) / bob-cli-sd.9.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.md) · **Assignee:** `bob-cli-sd.9.1.1` · **Size:** medium
**Created:** 2026-12-01 16:41:14 EST · **Closed:** 2026-12-01 16:58:46 EST
**Plan:** [202612/obsidian\_moving\_relations.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md)

## Description

policy: implement long-form label parsing and vector parity in navigation and cycler, with a fail-closed guard until moving-close delegation is installed.

## Notes

[2026-12-01T21:58:46Z · bob-cli-sd.9.1.1] Policy phase done: nav 022 + cycler 089e parse long-form dependents free|move with indexed warnings, duplicate first-wins, 4-list overlap (merge-aware in cycler), moving collections + relationCloseMovesDependents helper; 426 fail-closed guard refuses moving closes with update notice except already-closed link-only; test YAML helpers upgraded to shared parser; 17 moving config vectors pass through both consumers; legacy snapshots preserved. Gates: npm run build clean, npm run validate clean (docs regenerated), test:unit 10815 pass/4 skipped, targeted relation suites 56+22 pass. Manifests bumped nav 2.109.1 cycler 1.65.4, deployed via bob plugins sync.

## Dependencies

- **Blocks:** [bob-cli-sd.9.1.2](bob-cli-sd.9.1.2.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.9.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md) | [bob-cli-sd.9.1.1](bob-cli-sd.9.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@0c6e093`](https://github.com/bobs-org/bob-plugins/commit/0c6e0935692766a4239f498426683fac7a6f54ca) | feat(plugins): parse moving closing-label policies with fail-closed guard | [bob-cli-sd.9.1.1](bob-cli-sd.9.1.1.md) | 2026-12-01 17:02:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.9.1.1][1] | Need full details | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md

<!-- sase:referenced-by:end -->
