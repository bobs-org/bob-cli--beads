# Bead: bob-cli-tk.2 — Mac Capture: item-start \`.\` opens the type menu with its escapes

[Bead Pages](../README.md) / [bob-cli-tk](README.md) / bob-cli-tk.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jd](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jd.md) · **Assignee:** `bob-cli-tk.2` · **Size:** medium
**Created:** 2026-12-03 06:42:52 EST
**Plan:** [202612/slash\_goto\_dot\_hash\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md)

## Description

mac_capture: arm the item-start restore from bob's echoed alias key, keep the fast `..` literal after `#`, regenerate fixtures, rework alias tests and mounted docs, and land through macOS CI.

## Notes

[2026-12-03T14:55:51Z · bob-cli-tk.2] Correction to tk.1 note #1: Mac commit fde82116 (open Go To with backslash) is from 2026-11-04 and was reversed by later commits (df08e6f5 et al.); Mac origin/master b05e8c2f still opens Go To on a blank / and // with Notes, so there was no backslash Go To to revert here. The Mac master did hardcode the grammar-41 item-start backslash restore arm; this phase generalizes it to bob's echoed alias.key. Verified so far (uncommitted, bob-mac-capture on b05e8c2f): just portable-check green (3049 tests); scratch bundle.sh + Scripts/typecheck-tests.sh green on the mac (all 4 test targets); bob-cli just docs-check green with BOB_DOCS_BOB_MAC_CAPTURE_DIR pointing at this checkout; fixtures regenerated from a grammar-43 bob built from bob-cli 2cd09bff. Base master CI run 47121576929 was cancelled for hosted-runner capacity, not a failure; its identical-tree precommit snapshot 456265f4 passed.

## Dependencies

- **Depends on:** [bob-cli-tk.1](bob-cli-tk.1.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tk.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tk.2.md) | [bob-cli-tk.2](bob-cli-tk.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@58b5cfd`](https://github.com/bobs-org/bob-mac-capture/commit/58b5cfd5e3ede0fda4200cfd650e6e6840d34237) | feat(mac-capture)!: type # from an item-start dot | [bob-cli-tk.2](bob-cli-tk.2.md) | 2026-12-03 10:32:03 EST |
