# Bead: bob-cli-13o.1 — Make snipstop add and edit safe for a GUI caller

[Bead Pages](../README.md) / [bob-cli-13o](README.md) / bob-cli-13o.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.1` · **Size:** medium
**Created:** 2026-12-22 15:37:32 EST · **Closed:** 2026-12-22 16:09:18 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

## Description

snipstop-edits: in the snipstop repo, stop half-saves and hand-edit loss, make retries idempotent, keep an entry's other fields on edit, add literal text conversion, and return the facts the card shows as JSON.

## Notes

[2026-12-22T20:57:18Z · bob-cli-13o.1] PROPOSED FOLLOW-UP: a snippet saved with a missing #[name] target freezes the Obsidian snippet catalog — add now warns and saves (as planned), but bob-snippets gates each reload on `snipstop check --strict`, which exits 1 for missing_target, so Obsidian keeps its last-good snapshot until the target exists. Either let that gate accept missing_target, or have the card say so. Confirmed in a throwaway catalog.

[2026-12-22T20:57:24Z · bob-cli-13o.1] For snipstop-publish and mac-authoring-core: (1) JSON contract is docs/wire-contract.md "Authoring replies"; error.detail and check.existing[].via (trigger|alias|capital) are additions beyond the plan. (2) crates/snipstop-core/src/process.rs run_limited closes stdin and enforces a time limit but kills only the direct child, so publish still needs a process-group kill. (3) Beyond the plan: chezmoi status leaves column 1 blank when chezmoi has no record of the file (seen on v2.13.1 and v2.52.1), so that case is also refused as target_edited. (4) SNIPSTOP_TEST_CHEZMOI=<path> runs crates/snipstop/tests/save.rs against a real chezmoi.

[2026-12-22T21:09:18Z · bob-cli-13o.1--1] Landed as snipstop 744f5a09761d44e480271718a69d0a2ffa907d9a on main. CI run 51168189054 passed on that SHA: lint and drift, test (ubuntu-latest), test (macos-latest), msrv 1.89. Verified before the push: just check; save tests with the fake chezmoi and with real chezmoi v2.13.1 and v2.52.1 in throwaway homes; Rust 1.89 tests; sase_core and sase_macro_lsp compile against the changed snipstop-core; on the real catalog, read-only, export differs only by the added authoring field and check --strict is byte-identical in four scopes. No epic symbols left.

## Dependencies

- **Blocks:** [bob-cli-13o.2](bob-cli-13o.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.1.md) | [bob-cli-13o.1](bob-cli-13o.1.md) | 0 |
