# Bead: bob-cli-s9.14.1.2 — Share config snapshots across the plugin bundles

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.2` · **Size:** medium
**Created:** 2026-12-01 16:48:40 EST · **Closed:** 2026-12-02 00:07:34 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

## Description

shared-config: replace all eighteen synchronous config.yml read sites and duplicated path resolvers with one tested snapshot loader, preserving caller defaults and errors.

## Notes

[2026-12-02T05:07:34Z · bob-cli-s9.14.1.2] Shared config snapshot loader landed: identical 011 twin in all three bundles with versioned renderer-local registry, weak-identity isolation, mtime/size+ctime/ino fingerprints, post-read re-stat and bounded retry; all 18 readers route through it with caller defaults preserved, cycler keeps raw-text scalar contract. Added test-shared-config-snapshot.cjs (twins, resolver table, one-read/one-parse, missing/invalid, isolation, replacement, audit) and wired into test:unit; updated copy-card cache test for weak isolation and raised ledger-tools bundle ceiling to 9212816. Verified: npm run build, build:check, validate, docs:inventory:check pass; targeted suites pass (shared snapshot, copy-card, budgets, cabinet-defaults, stats-data, relation-index/mentions, successors, mail-close, warm twins, plugin-build). bob plugins sync deployed.

## Dependencies

- **Depends on:** [bob-cli-s9.14.1.1](bob-cli-s9.14.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.14.1.3](bob-cli-s9.14.1.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.2/README.md) | [bob-cli-s9.14.1.2](bob-cli-s9.14.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@5a42524`](https://github.com/bobs-org/bob-plugins/commit/5a4252420a8f57c075bba5002d162591f4b65c4d) | feat(plugins): share config snapshots across plugin bundles | [bob-cli-s9.14.1.2](bob-cli-s9.14.1.2.md) | 2026-12-02 00:08:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.14.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-s9.14.1.3][2] | Check predecessor shared-config notes for landed work this phase depends on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.3/README.md

<!-- sase:referenced-by:end -->
