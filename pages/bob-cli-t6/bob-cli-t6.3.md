# Bead: bob-cli-t6.3 — Open vault root, and Ctrl+- at the root

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.3` · **Size:** small
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-02 17:22:44 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

## Description

nav-root: add the Open vault root command on Ctrl+Alt+-, and make Ctrl+- on root.md report that you are already at the vault root.

## Notes

[2026-12-02T22:19:55Z · bob-cli-t6.3] PROPOSED FOLLOW-UP: Restore clean-base docs-check word-budget headroom — this run reproduces five unrelated over-budget pages: docs/develop/plugins/validation.md (9,281/8,000), docs/reference/configuration.md (6,044/6,000), docs/reference/json-outputs.md (6,105/6,000), docs/reference/mac-capture/capture-previews.md (6,253/6,000), and docs/reference/vault-format.md (6,095/6,000). Prior clean-base evidence overlaps in bob-cli-t1.11.1.2 (validation, configuration, json-outputs, capture-previews) and bob-cli-t2 (configuration, vault-format).

[2026-12-02T22:22:44Z · bob-cli-t6.3] Implemented Open vault root with exact root.md lookup, missing-file notice, and Ctrl+- at-root notice. Kept the command unbound because macOS Option matching could not be verified locally; documented the reason. Focused navigation tests (4/4), plugin build/build:check, docs inventory check, and git diff --check passed; bob plugins sync deployed main.js and byte comparison passed. docs:check reproduced five unrelated clean-base word-budget errors, recorded as a proposed follow-up citing bob-cli-t1.11.1.2 and bob-cli-t2. Epic symbols: none.

## Dependencies

- **Blocks:** [bob-cli-t6.6](bob-cli-t6.6.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.3/README.md) | [bob-cli-t6.3](bob-cli-t6.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@4fc2d01`](https://github.com/bobs-org/bob-plugins/commit/4fc2d01b77138b323a93a9758e29b3d61e5547c5) | feat(navigation): add open vault root command | [bob-cli-t6.3](bob-cli-t6.3.md) | 2026-12-02 17:29:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.3][1] | Need the phase scope, design file, decisions, and prior work notes | 1 |
| read-by | [agent:bob-cli-t6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
