# Bead: bob-cli-t6.4 — Branches cabinet and Areas absorption on the root

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.4` · **Size:** medium
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-02 18:52:40 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

## Description

card-cabinets: add the derived Branches cabinet with the exactly-once rule, let the Areas cabinet absorb a catalog stored on root.md, and register root and branches in the cabinet defaults.

## Notes

[2026-12-02T23:41:00Z · bob-cli-t6.4--1] PROPOSED FOLLOW-UP: Reduce existing word-cap overages blocking `just docs-check` in untouched files: docs/reference/configuration.md (6044/6000), docs/reference/json-outputs.md (6117/6000; related bob-cli-s2), docs/reference/plugins/bob-ledger-tools.md (6189/6000; related bob-cli-il), docs/reference/plugins/bob-navigation-hotkeys.md (6051/6000; related bob-cli-rs), and docs/reference/vault-format.md (6092/6000; related bob-cli-oc). Verified `just docs-check` exits 1 at lint. The two docs/develop/plugins overages were warnings only. None of these files changed in this phase.

[2026-12-02T23:52:40Z · bob-cli-t6.4--2] Root Card/cabinet focused tests passed 80/80. The full npm test run passed build, generated bundle, inventory and unit checks, but its editor-update CPU performance script could not resolve @codemirror/state; this is unrelated to the phase. just docs-check remains blocked by the five untouched reference-page word-cap overages recorded in the existing PROPOSED FOLLOW-UP note. After bob-cli-t2.10's Gaps commit da3fc66b landed, fast-forwarded, synced clean, restored this phase's changes, ran npm run build and npm run build:check successfully, then synced bob-ledger-tools successfully (main.js and styles.css deployed). git diff --check passed and epic-symbols reported no entries. The plugin sync deployment completed successfully.

## Dependencies

- **Depends on:** [bob-cli-t6.2](bob-cli-t6.2.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t6.6](bob-cli-t6.6.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.4.md) | [bob-cli-t6.4](bob-cli-t6.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d845638`](https://github.com/bobs-org/bob-plugins/commit/d8456388bb0837a315d736d950e58c435abaedf3) | feat(cabinets): add root branches and areas absorption | [bob-cli-t6.4](bob-cli-t6.4.md) | 2026-12-02 18:54:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.4--2][1] | Confirm the existing docs word-cap follow-up and current phase state before closing | 1 |
| read-by | [agent:bob-cli-t6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
