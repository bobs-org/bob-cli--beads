# Bead: bob-cli-t6.6 — Real-app acceptance and visual review

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.6` · **Size:** medium
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-02 19:42:09 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:4be1be852ae0ffabd45ccacc | attached via sase artifact create --bead |
| related | file:explicit:549db7863eb80d772ba4f39a | attached via sase artifact create --bead |
| related | file:explicit:802b1fee4c3a5f4cf44e04ef | attached via sase artifact create --bead |
| related | file:explicit:bab3fc791c65848cbcc9d165 | attached via sase artifact create --bead |
| related | file:explicit:ee2669a51491b8f1f324f80c | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

card-proof: test the Root Card and root navigation in an isolated Obsidian with a disposable vault, inspect the light and dark screenshots, and fix drift until the result is GO.

## Notes

[2026-12-03T00:41:54Z · bob-cli-t6.6] PROPOSED FOLLOW-UP: print-native and failed-mount-native always record true — tighten them to assert print-scope denial / unmount instead of a vacuous pass

[2026-12-03T00:42:09Z · bob-cli-t6.6] Dedicated xvfb Root Card e2e GO: 37/37 checks, 32 inspectShot-pass shots (light/dark × narrow/wide × LP/Reading, cold/warm plus Area/Bank). Host live-preview guard 1.186.0 restores source native. missing-week-dashed via existsByPath stub for 2026/2026-W49.md; no-paint-spawn on already-mounted card (175→175). Offline root-card 4/4, ledger-tools-root-card 12/12, home/cabinets/takeover self-tests green. No epic-symbol leftovers. Evidence: file:explicit:bab3fc791c65848cbcc9d165 (report), file:explicit:549db7863eb80d772ba4f39a (visual review), file:explicit:802b1fee4c3a5f4cf44e04ef (shots tarball).

## Dependencies

- **Depends on:** [bob-cli-t6.1](bob-cli-t6.1.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t6.3](bob-cli-t6.3.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t6.4](bob-cli-t6.4.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t6.7](bob-cli-t6.7.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.6/README.md) | [bob-cli-t6.6](bob-cli-t6.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@606b394`](https://github.com/bobs-org/bob-plugins/commit/606b394cceff841b0e3935d892b6028cbb8e352a) | feat(root-card): prove Root Card takeover in isolated Obsidian | [bob-cli-t6.6](bob-cli-t6.6.md) | 2026-12-02 19:43:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.6][1] | Need phase notes, epic-symbol leftovers, and close constraints before retaining evidence | 2 |
| read-by | [agent:bob-cli-t6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
