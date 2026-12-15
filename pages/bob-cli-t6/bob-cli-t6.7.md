# Bead: bob-cli-t6.7 — Docs sweep, memory, and skew cleanup

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.7` · **Size:** medium
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-02 20:01:19 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

## Description

finish: sweep the docs in both repos, write the accepted memory changes, drop the temporary [[org]] acceptance once a release allows it, and record follow-ups.

## Notes

[2026-12-03T00:48:21Z · bob-cli-t6.7] PROPOSED FOLLOW-UP: remove the temporary [[org]] parent acceptance and LEGACY_VAULT_ROOT_STEM in src/native/periods/problems.rs once a published bob-cli release contains cli-root (496add7b); v0.6.0 predates it, so the allowance stays for one train

[2026-12-03T00:48:29Z · bob-cli-t6.7] PROPOSED FOLLOW-UP: scoped every-note-reaches-root report with a single quiet chip per research Phase E

[2026-12-03T00:48:36Z · bob-cli-t6.7] PROPOSED FOLLOW-UP: Bryan may close ^ch-jumper-keymaps as superseded by Open vault root (Ctrl+Alt+-)

[2026-12-03T00:48:41Z · bob-cli-t6.7] PROPOSED FOLLOW-UP: ^migrate-org-root is done and ready for Bryan to close

[2026-12-03T00:53:35Z · bob-cli-t6.7] PROPOSED FOLLOW-UP: docs-check lint fails on 5 pre-existing over-budget pages identical on clean base (vault-format 6092/6000, json-outputs, configuration, plugins/bob-ledger-tools, plugins/bob-navigation-hotkeys; plus 2 develop/ warnings); needs a budget-trim pass

[2026-12-03T01:00:31Z · bob-cli-t6.7] PROPOSED FOLLOW-UP: just check clippy gate fails on 8 pre-existing denies identical on clean base (collapsible_if in capture/pomodoro_close.rs etc, items_after_test_module in capture_complete/cli.rs); needs an owner to fix or gate-adjust

[2026-12-03T01:01:19Z · bob-cli-t6.7] finish done: vault guard clean (no tasks in root.md, no live [[org]] links); docs sweep fixed bob-ledger-tools.md org.md->root.md and cross-linked vault-format.md Vault root with plugins root-card.md (net-zero words; over-budget lint failures identical on base); memory strands verified accurate, docs-gen regenerated glossary/decisions pages; temporary [[org]] acceptance kept (v0.6.0 predates cli-root) with follow-up recorded; just-check clippy and docs-check budget failures reproduce identically on clean base and are recorded as PROPOSED FOLLOW-UPs

## Dependencies

- **Depends on:** [bob-cli-t6.5](bob-cli-t6.5.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t6.6](bob-cli-t6.6.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t6.8](bob-cli-t6.8.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.7/README.md) | [bob-cli-t6.7](bob-cli-t6.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ad2f2c`](https://github.com/bobs-org/bob-cli/commit/9ad2f2c88fed59467190c5b4faa251b6a2f9db28) | docs(finish): sweep vault-root docs and regenerate memory pages | [bob-cli-t6.7](bob-cli-t6.7.md) | 2026-12-02 20:02:26 EST |
| bob-plugins | [`bob-plugins@a95fd8a`](https://github.com/bobs-org/bob-plugins/commit/a95fd8a378e0f79ca79bf482f3f909b68837bdb9) | docs(root-card): cross-link vault contract, fix org.md to root.md | [bob-cli-t6.7](bob-cli-t6.7.md) | 2026-12-02 20:02:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.7][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-t6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
