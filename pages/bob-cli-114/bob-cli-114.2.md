# Bead: bob-cli-114.2 — CodeMirror 6 Tab/Vim extension, decorations, and status pill

[Bead Pages](../README.md) / [bob-cli-114](README.md) / bob-cli-114.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7a.plan.md) · **Assignee:** `bob-cli-114.2` · **Size:** medium
**Created:** 2026-12-19 10:25:34 EST · **Closed:** 2026-12-19 11:24:55 EST
**Plan:** [202612/bob\_snippets\_obsidian.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_snippets_obsidian.md)

## Description

cm6-editor-and-pill: implement the CodeMirror 6 Prec.high Tab/Shift-Tab extension, Vim Insert/Normal two-stage Esc lifecycle with 1-char stepback grace, zero-shift tabstop decorations, expansion shimmer, idle-hidden status-bar capsule, and CM6 + bob-ledger-tools coexistence tests.

## Notes

[2026-12-19T16:24:55Z · bob-cli-114.2] Implemented CM6 Prec.high snippet extension (060-cm6-extension.js), status-bar capsule (070-status-pill.js), plugin/bundle wiring, CSS styles, and CM6 coexistence/Vim/shimmer/pill unit tests (test-bob-snippets-cm6.cjs) in linked repo bob-plugins. Verified npm run validate (13/13 plugins valid), npm run test:unit (13106 pass, 0 fail, 6 pre-existing skips), targeted bob-snippets/build/budget suite (65 pass, 0 fail), and npm run test:perf (53 pass, 0 fail); sase bead epic-symbols bob-cli-114.2 reported no entries; did not run bob plugins sync (phases 1-4).

## Dependencies

- **Depends on:** [bob-cli-114.1](bob-cli-114.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-114.3](bob-cli-114.3.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-114.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.2/README.md) | [bob-cli-114.2](bob-cli-114.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ff0db7e`](https://github.com/bobs-org/bob-plugins/commit/ff0db7e54533ba7df72a1aaf44305c812f556a4b) | feat(bob-snippets): add CM6 Tab/Vim extension and status pill | [bob-cli-114.2](bob-cli-114.2.md) | 2026-12-19 11:25:47 EST |
