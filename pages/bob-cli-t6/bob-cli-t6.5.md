# Bead: bob-cli-t6.5 — Migrate the live vault from org.md to root.md

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.5` · **Size:** small
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-02 18:00:15 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

## Description

vault-root: rename and rewrite the root note, move the zorg hubs under legacy_org, re-parent the root's children, retarget templates and links, delete the empty stray note, and remove org.zo from the converter manifest.

## Notes

[2026-12-02T22:57:00Z · bob-cli-t6.5] BEFORE: vault-sync healthy (local=remote 5c889d4, no conflicts). git -C ~/bob clean. org.md present, root.md/legacy_org.md absent, Untitled 3.md empty. rg [[org]] = 20 live files (14 zorg hubs + type.md + all_time.md + 2 templates + bob.md + Untitled 3.md). periods list -p: 4 pre-existing problems (2 dangling_period_link, 2 unscaffolded years); no all_time parent problem. areas check: match contract. props all_time parent [[org]]. New bob (cli-root SHA 496add7b, built hiding duplicate vault_cache/mod.rs) already refuses @root with root_holds_no_tasks.

[2026-12-02T22:59:59Z · bob-cli-t6.5] AFTER: vault-sync published 1e2b05d43 (24 files, local=remote, no conflicts). org.md and Untitled 3.md gone; root.md rewritten as untyped parentless hub with aliases [org]; legacy_org.md holds the 7 zorg keys and jumper list; 14 hubs parent [[legacy_org]]; type.md and all_time.md parent [[root]]; templates default [[root]]; bob.md three text-only retargets; org.zo removed from selected_sources.txt. Live rg [[org]] (excluding .bob/, _conflicts/, _meta/) is empty. New bob: props show root.md is note_kind root with no diagnostics; capture --dry-run --format json "@root Buy stamps" returns code root_holds_no_tasks and writes nothing; periods list -p matches baseline (no all_time parent problem); areas list JSON and areas check match baseline; all_time parent is now [[root]] (expected). Second pass of steps 2-8 was a no-op (git porcelain empty). This phase changed no repository.

[2026-12-02T23:00:03Z · bob-cli-t6.5] PROPOSED FOLLOW-UP: cargo build --release on clean master still fails E0761 because src/native/vault_cache.rs and src/native/vault_cache/mod.rs both exist (SHA 496add7b / origin e0544cdb) — already recorded on bob-cli-t6.1; this phase built bob by temporarily hiding the directory module so the .rs API remained.

[2026-12-02T23:00:15Z · bob-cli-t6.5] Migrated live vault org.md → root.md. Verified: live [[org]] rg empty (excl .bob/_conflicts/_meta); props show root.md is note_kind root with no diagnostics; capture --dry-run JSON code root_holds_no_tasks; periods list -p unchanged vs baseline with no all_time parent problem; areas list/check match baseline; all_time parent [[root]]; second pass of steps 2–8 was a no-op; vault-sync published 1e2b05d43 local=remote with 24 files and no conflicts. No --epic-symbol leftovers. No repo changes.

## Dependencies

- **Depends on:** [bob-cli-t6.1](bob-cli-t6.1.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t6.7](bob-cli-t6.7.md) ✓ · ⧖ 2026-12-02

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.land/README.md

<!-- sase:referenced-by:end -->
