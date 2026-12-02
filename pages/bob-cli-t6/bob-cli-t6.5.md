# Bead: bob-cli-t6.5 — Migrate the live vault from org.md to root.md

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.5` · **Size:** small
**Created:** 2026-12-02 17:06:37 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

## Description

vault-root: rename and rewrite the root note, move the zorg hubs under legacy_org, re-parent the root's children, retarget templates and links, delete the empty stray note, and remove org.zo from the converter manifest.

## Notes

[2026-12-02T22:57:00Z · bob-cli-t6.5] BEFORE: vault-sync healthy (local=remote 5c889d4, no conflicts). git -C ~/bob clean. org.md present, root.md/legacy_org.md absent, Untitled 3.md empty. rg [[org]] = 20 live files (14 zorg hubs + type.md + all_time.md + 2 templates + bob.md + Untitled 3.md). periods list -p: 4 pre-existing problems (2 dangling_period_link, 2 unscaffolded years); no all_time parent problem. areas check: match contract. props all_time parent [[org]]. New bob (cli-root SHA 496add7b, built hiding duplicate vault_cache/mod.rs) already refuses @root with root_holds_no_tasks.

## Dependencies

- **Depends on:** [bob-cli-t6.1](bob-cli-t6.1.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t6.7](bob-cli-t6.7.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t6.5/README.md) | [bob-cli-t6.5](bob-cli-t6.5.md) | 0 |
