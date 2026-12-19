# Bead: bob-cli-114 — Ship bob-snippets for Snipstop snippets in Obsidian

[Bead Pages](../README.md) / bob-cli-114

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7a.plan.md) · **Assignee:** `bob-cli-114.land`
**Created:** 2026-12-19 10:25:32 EST · **Closed:** 2026-12-19 16:41:13 EST
**Plan:** [202612/bob\_snippets\_obsidian.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_snippets_obsidian.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_snippets_obsidian.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_snippets_obsidian.md

<!-- sase:links:end -->

## Description

Expand Snipstop snippets with nested tabstops, a Prose Guard, a searchable Picker, and zero-I/O Tab lookup in desktop Obsidian via a standalone bob-snippets plugin.

## Notes

[2026-12-19T20:57:44Z · bob-cli-114.land] FOLLOW-UP TRIAGE (bob-cli-114.land): (1) bob-cli-114.4 note #1 (nav-groups 8,000-file tree-index 30 ms CPU gate at 35.75 ms in full npm test, passed isolated rerun) -> corroborated semantic duplicate bob-cli-vi (+1 recorded, now +6). (2) bob-cli-114.3 note #2, bob-cli-114.5 note #1, and bob-cli-114.5 note #2 (sase-rustc-wrapper/sccache SUN_LEN socket-path error failing rustc -vV during bob-plugins test-ledger-tools-task-tags.cjs and docs:check tutorial under affected muse workspaces) -> consolidated into new ready task(bug) bob-cli-116 (size: large), linked related to bob-cli-10f and bob-cli-np; verified test-ledger-tools-task-tags.cjs passes 15/15 in bob-cli_11.

[2026-12-19T21:41:13Z · bob-cli-114.land--code] Verified all five phases. Fixed Picker typing, close keys, focus restoration and navigation through the full catalog. Fixed Settings path reloads, banner and hint refresh, the Ctrl+G pending Vim guard, failed export retention and redacted reload notices. Corrected plugin API docs and regenerated the decisions page. Expanded real Obsidian coverage to 168 assertions including typing, q outside the modal, Shift-Tab, two-stage Vim Escape and single-step Undo. Plugin validate, unit, performance, E2E, startup smoke and docs checks passed. The six optional tests passed on rerun with BOB_BIN. Registered the existing free-text behavior of agents requests --expect and --image-index after reproducing the missing completion decisions on 0fd86da8. The full just check rerun passed with 16,657 tests and just docs-check passed. Synced bob-snippets and verified zero warnings after the earlier chezmoi update. Prior triage on bob-cli-114 covered bob-cli-114.4 #1 via bob-cli-vi (+1) and bob-cli-114.3 #2 and bob-cli-114.5 #1–2 via bob-cli-116.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-114.1](bob-cli-114.1.md) | Core catalog, session, Prose Guard, and snapshot store | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-114.2](bob-cli-114.2.md) | CodeMirror 6 Tab/Vim extension, decorations, and status pill | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-114.3](bob-cli-114.3.md) | Snippet Picker modal, Ctrl+G leader, Settings, and api.snippets v1 | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-114.4](bob-cli-114.4.md) | Headless Obsidian CDP E2E and startup smoke verification | ✓ closed | medium | 2026-12-19 | 1 | 8 |
| [bob-cli-114.5](bob-cli-114.5.md) | Documentation, chezmoi sync config, and vault rollout | ✓ closed | small | 2026-12-19 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-114: Ship bob-snippets for Snipstop snippets in Obsidian [closed]"]
    n1["bob-cli-114.1: Core catalog, session, Prose Guard, and snapshot store [closed]"]
    n2["bob-cli-114.2: CodeMirror 6 Tab/Vim extension, decorations, and status pill [closed]"]
    n3["bob-cli-114.3: Snippet Picker modal, Ctrl+G leader, Settings, and api.snippets v1 [closed]"]
    n4["bob-cli-114.4: Headless Obsidian CDP E2E and startup smoke verification [closed]"]
    n5["bob-cli-114.5: Documentation, chezmoi sync config, and vault rollout [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-114.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.1/README.md) | [bob-cli-114.1](bob-cli-114.1.md) | 1 |
| [bbugyi200.athena.bob-cli-114.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.2/README.md) | [bob-cli-114.2](bob-cli-114.2.md) | 1 |
| [bbugyi200.athena.bob-cli-114.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.3/README.md) | [bob-cli-114.3](bob-cli-114.3.md) | 1 |
| [bbugyi200.athena.bob-cli-114.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-114.4.md) | [bob-cli-114.4](bob-cli-114.4.md) | 8 |
| [bbugyi200.athena.bob-cli-114.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.5/README.md) | [bob-cli-114.5](bob-cli-114.5.md) | 3 |
| [bbugyi200.athena.bob-cli-114.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-114.land.md) | [bob-cli-114](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@71dad31`](https://github.com/bobs-org/bob-plugins/commit/71dad31d43c71526da98603453568f730d42f9f4) | feat(snippets): add catalog, session, Prose Guard, and snapshot store | [bob-cli-114.1](bob-cli-114.1.md) | 2026-12-19 11:05:28 EST |
| bob-plugins | [`bob-plugins@ff0db7e`](https://github.com/bobs-org/bob-plugins/commit/ff0db7e54533ba7df72a1aaf44305c812f556a4b) | feat(bob-snippets): add CM6 Tab/Vim extension and status pill | [bob-cli-114.2](bob-cli-114.2.md) | 2026-12-19 11:25:47 EST |
| bob-plugins | [`bob-plugins@6ea5832`](https://github.com/bobs-org/bob-plugins/commit/6ea58325194dca969ead5736a8a5785dc339de02) | feat(bob-snippets): add Snippet Picker modal, Ctrl+G leader, Settings tab, and api.snippets v1 | [bob-cli-114.3](bob-cli-114.3.md) | 2026-12-19 11:56:12 EST |
| bob-plugins | [`bob-plugins@fef8827`](https://github.com/bobs-org/bob-plugins/commit/fef88273f9b25d2ad979bec607bc43bd48f7f139) | feat(bob-snippets): add isolated real-Obsidian E2E harness | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 12:13:55 EST |
| bob-plugins | [`bob-plugins@c110948`](https://github.com/bobs-org/bob-plugins/commit/c1109480fcda3af85f52fd255f1031ca74cbb21f) | fix(bob-snippets): shorten Electron temp socket path | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 12:36:01 EST |
| bob-plugins | [`bob-plugins@fafade2`](https://github.com/bobs-org/bob-plugins/commit/fafade2ef55f7499957cb3f7d3227af6d3794ece) | test(bob-snippets): assert status pill visibility in e2e | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 12:49:04 EST |
| bob-plugins | [`bob-plugins@6867efb`](https://github.com/bobs-org/bob-plugins/commit/6867efbc2ac29bdb973b009dfd8fac3f956ba2a8) | fix(bob-snippets): preserve continuation indentation and picker shortcut | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 13:21:57 EST |
| bob-plugins | [`bob-plugins@59763fd`](https://github.com/bobs-org/bob-plugins/commit/59763fdad21bfa5993cfc1ed6f48c5d623c6c994) | test(bob-snippets): type emoji trigger in Obsidian E2E | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 13:34:44 EST |
| bob-plugins | [`bob-plugins@293dcd4`](https://github.com/bobs-org/bob-plugins/commit/293dcd46588bec4cbbfefe77c3a701d85acbc758) | test(bob-snippets): assert emoji popup blocks snippet expansion | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 13:50:51 EST |
| bob-plugins | [`bob-plugins@a1d34a6`](https://github.com/bobs-org/bob-plugins/commit/a1d34a67bc5ad1ff5843030d17c4f24359319ed1) | test(bob-snippets): dismiss suggestions between e2e cases | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 14:07:52 EST |
| bob-plugins | [`bob-plugins@92bf1dd`](https://github.com/bobs-org/bob-plugins/commit/92bf1dde2c8812b448c92fa3561755eaf65632fd) | test(obsidian): isolate startup smoke temp files | [bob-cli-114.4](bob-cli-114.4.md) | 2026-12-19 15:02:09 EST |
| bob-cli | [`0fd86da`](https://github.com/bobs-org/bob-cli/commit/0fd86da8633da10448d47af08a77d29f45919b2a) | docs(memory): record Obsidian warm snipstop snapshot decision for bob-snippets | [bob-cli-114.5](bob-cli-114.5.md) | 2026-12-19 15:37:34 EST |
| bob-plugins | [`bob-plugins@9c9f9a5`](https://github.com/bobs-org/bob-plugins/commit/9c9f9a502c526b1b4033d8337bad73e0dace5386) | docs(snippets): finish bob-snippets reference, nav, inventory, and bundle baseline for docs-and-rollout | [bob-cli-114.5](bob-cli-114.5.md) | 2026-12-19 15:38:18 EST |
| chezmoi | [`chezmoi@3e3ceda`](https://github.com/bbugyi200/dotfiles/commit/3e3ceda91dba343acac3004832bab640d25e6e20) | feat(config): add bob-snippets to plugins.sync | [bob-cli-114.5](bob-cli-114.5.md) | 2026-12-19 15:38:55 EST |
| bob-cli | [`8dd9c34`](https://github.com/bobs-org/bob-cli/commit/8dd9c34d2d9e4ddc2fcd740bd6190d22044ee0f0) | fix: refresh the snippets decision index and register agent image argument completions | [bob-cli-114](README.md) | 2026-12-19 16:43:15 EST |
| bob-plugins | [`bob-plugins@89167da`](https://github.com/bobs-org/bob-plugins/commit/89167da4fa8884ddab2fb6d22ba1f5a141fa64b0) | fix(bob-snippets): restore picker typing, full navigation and live settings updates | [bob-cli-114](README.md) | 2026-12-19 16:44:31 EST |
| bob-cli--plans | [`bob-cli--plans@dc4bc82`](https://github.com/bobs-org/bob-cli--plans/commit/dc4bc821632663ee66353275379546670b2055a6) | docs(plans): mark the Obsidian snippets epic done | [bob-cli-114](README.md) | 2026-12-19 16:45:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-114.2][1] | Need parent epic context and plan details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-114.2/README.md

<!-- sase:referenced-by:end -->
