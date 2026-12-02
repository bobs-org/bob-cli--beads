# Bead: bob-cli-s9.15.1.7 — Audit card hosts and remaining editor extensions

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.7` · **Size:** medium
**Created:** 2026-12-01 16:52:06 EST · **Closed:** 2026-12-01 19:34:48 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

card-hosts: bound the remaining card, catalog, heading, banner, and editor-host parsing paths; document necessary whole-document work and preserve layout ownership.

## Notes

[2026-12-02T00:34:48Z · bob-cli-s9.15.1.7] card-hosts audit complete. Only unbounded path was the 242k record-sheet unconditional selection rebuild; now pure cursor motion rebuilds only on walk-line reveal-boundary crossings via recordSheetSelectionNeedsRebuild (242v), with walk range+reveal stored in the editor cache. Verified: new selection-gate suite 10/10, focused card/record battery green, full test:unit 10878 pass/0 fail, test:perf 37/37, CPU gate typing best 11.67/cursor best 4.15/selection-only 0.99-1.22ms (all <=14ms best-of-batch), validate + docs:check green. Inventory updated with all card-host dispositions; everything else was already selection-independent or behavioral (documented). Merged upstream sibling phases 22c3cf62+dd116906 (conflict-free except one inventory hunk, kept both), deployed bob-ledger-tools via clean sync recipe (no -F). Real-Obsidian acceptance left to bob-cli-s9.15.1.8.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.7/README.md) | [bob-cli-s9.15.1.7](bob-cli-s9.15.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@db304fa`](https://github.com/bobs-org/bob-plugins/commit/db304fafef2cdd23aefa3277ecc01536679c1b5a) | perf(ledger-tools): rebuild record sheet only on walk-line reveal crossings | [bob-cli-s9.15.1.7](bob-cli-s9.15.1.7.md) | 2026-12-01 19:35:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.7][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.7/README.md

<!-- sase:referenced-by:end -->
