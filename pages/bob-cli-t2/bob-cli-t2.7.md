# Bead: bob-cli-t2.7 — Obsidian gap note card and writer twin

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.7` · **Size:** medium
**Created:** 2026-12-02 13:32:21 EST · **Closed:** 2026-12-02 17:43:57 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

obsidian_card: add the gap Log Recall kind, the `## Gaps` JS writer twin with vector copies, `GapNoteModal`, and `api.gapNotes` in bob-plugins.

## Notes

[2026-12-02T22:43:43Z · bob-cli-t2.7] PROPOSED FOLLOW-UP: daily-context-incremental test file fails at load with a missing codemirror state module on the clean base tree too; environment issue unrelated to gap notes

[2026-12-02T22:43:57Z · bob-cli-t2.7] obsidian_card done: gap kind in nav LOG_RECALL_KIND_META and BLT LOG_HISTORY_KINDS; Gaps JS parse+write twin (065/066) matches all 11 rows and 16 write vectors with byte-identical fixture copy; GapNoteModal card (kicker/prompt verbatim, mini-ribbon, USED BEFORE kind gap, fill chip via copyChips, q types, Esc/Ctrl-[ skip, blank Enter skips) with view.save plus dry-run validate plus twin write through guarded writer and inline refusals; api.gapNotes v1 open/supported with once-per-session bob gaps probe. Verified: 49 focused tests green, full unit 11057/11063 with 1 pre-existing base failure noted, docs-check at baseline, bob plugins sync deployed BLT+nav

## Dependencies

- **Depends on:** [bob-cli-t2.3](bob-cli-t2.3.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t2.5](bob-cli-t2.5.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t2.8](bob-cli-t2.8.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.7/README.md) | [bob-cli-t2.7](bob-cli-t2.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@872f2fd`](https://github.com/bobs-org/bob-plugins/commit/872f2fddbfd2c67a4d2fe9fede802b394ae213c4) | feat(gaps): add Obsidian gap note card and writer twin | [bob-cli-t2.7](bob-cli-t2.7.md) | 2026-12-02 17:44:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.7][1] | verify follow-up note recorded | 2 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->
