# Bead: bob-cli-su.3 — Obsidian Pomodoro pickers stop offering non-type names

[Bead Pages](../README.md) / [bob-cli-su](README.md) / bob-cli-su.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.3` · **Size:** medium
**Created:** 2026-12-01 14:58:16 EST · **Closed:** 2026-12-01 16:21:02 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

## Description

plugin-closure: in bob-plugins, add a Ledger Tools vocabulary-name predicate. Use it to remove non-type new, split, rename, Recent, and ⇧↵ create paths from the block-id-prompt and bob-navigation-hotkeys pickers when a vocabulary is configured. Then sync the shared vectors, run tests, and deploy with `bob plugins sync`.

## Notes

[2026-12-01T21:21:02Z · bob-cli-su.3] plugin-closure done in bob-plugins: added api.themes.isVocabularyName predicate (279b fragment + api entry, mirrors Catalog::mintable_name; inventory labels fail); gated typed new/suggested-create/Recent/shift-enter/api-pick paths in block-id-prompt (075/076/085/126) and new/split/rename/Recent paths in nav-hotkeys (160/165/200) with Notice refusals; synced name-closure vectors byte-identically into both plugin copies. Verified: npm run build, build:check, validate 12/12, docs:check, docs:inventory:check, test:unit 10808 pass 0 fail, test:perf 30 pass; bob plugins sync deployed (4 copied). No epic-symbol entries remain.

## Dependencies

- **Depends on:** [bob-cli-su.1](bob-cli-su.1.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.3/README.md) | [bob-cli-su.3](bob-cli-su.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@52934af`](https://github.com/bobs-org/bob-plugins/commit/52934af1650fbb01060701047cf6e42ec8239ffd) | feat(pickers): close Pomodoro-name minting to the configured vocabulary | [bob-cli-su.3](bob-cli-su.3.md) | 2026-12-01 16:21:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-su.3][1] | check notes for prior work | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.3/README.md

<!-- sase:referenced-by:end -->
