# Bead: bob-cli-t6.1 — bob-cli learns the vault root

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.1` · **Size:** medium
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-02 17:44:48 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

## Description

cli-root: one vault-root identity module; period notes expect [[root]] (temporarily also [[org]]); props NoteKind::Root with stray-key diagnostics; the @root capture refusal; docs and tests.

## Notes

[2026-12-02T22:44:30Z · bob-cli-t6.1] PROPOSED FOLLOW-UP: HEAD carries both src/native/vault_cache.rs and src/native/vault_cache/mod.rs (duplicate landed with 855d084f), so cargo check/clippy/test and even rustfmt module resolution fail with E0761 on the clean base tree; just check cannot pass until one copy is removed (callers use the .rs API: CacheError, load_namespace_lenient, inventory)

[2026-12-02T22:44:35Z · bob-cli-t6.1] PROPOSED FOLLOW-UP: clippy -D gates fail on the clean base tree in files untouched by cli-root: collapsible_if in src/native/capture_drawers.rs and src/native/relation_labels/scan.rs (x2) plus ref_tasks/walk.rs, and items_after_test_module in capture_complete/cli.rs/clip_sites.rs; just check cannot pass until those are fixed

[2026-12-02T22:44:39Z · bob-cli-t6.1] PROPOSED FOLLOW-UP: just docs-check fails on the clean base tree with 5 word-budget errors (all six listed files already over cap on base, e.g. vault-format.md at 6095 > 6000 by the repo counter); cli-root net delta on vault-format.md is -3 words, other edited docs stay under cap

[2026-12-02T22:44:48Z · bob-cli-t6.1] cli-root implemented and verified as far as the broken base tree allows: vault_root identity module (path-exact root.md, case-insensitive root route); periods expect [[root]] with temporary [[org]] acceptance and root-naming fix hint; NoteKind::Root with type/parent stray-key diagnostics; @root refusal (root_holds_no_tasks, @mac_inbox rewrite) in plan + live preview; docs in periods/vault-format/capture/props; fixtures renamed to hub.md and scaffold updated. Passing: cargo check --all-targets, fmt, focused lib units (vault_root, periods 103, props 74, capture_language 1004), cli integration (root_home 3, props::contract 10 incl. new root test, multi_target+bank_hub 19, periods 49+44). Mac Capture renders unknown diagnostic codes generically (CaptureDiagnostic code/message/rewrite are free strings; only album_holds_no_tasks has bespoke UI) so no Swift change. Full just check / docs-check cannot pass on clean base: duplicate vault_cache module (E0761), 5 clippy errors in untouched files, 5 docs budget errors — all recorded as PROPOSED FOLLOW-UP notes. Breaking commits (periods!, capture!) flagged for the land agent; no version/CHANGELOG edits.

## Dependencies

- **Blocks:** [bob-cli-t6.5](bob-cli-t6.5.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t6.6](bob-cli-t6.6.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.1/README.md) | [bob-cli-t6.1](bob-cli-t6.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`496add7`](https://github.com/bobs-org/bob-cli/commit/496add7b94de300410737a1f366c34a6adfda36b) | feat(periods,capture)!: learn the vault root (root.md identity, @root refusal) | [bob-cli-t6.1](bob-cli-t6.1.md) | 2026-12-02 17:46:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-t6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
