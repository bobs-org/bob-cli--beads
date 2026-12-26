# Bead: bob-cli-16l.1.1 — Fix what \`bob task merge\` gets wrong for sections

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.1` · **Size:** medium
**Created:** 2026-12-25 09:40:12 EST · **Closed:** 2026-12-25 11:30:29 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

repair: bob-cli fix(task-merge) so a task filed into a section leaves Today in the same write, quoted headings keep their exact spelling in every note type, bullets land above the first subheading, repeats name the real heading, and custom merge labels work. Ships on its own.

## Notes

[2026-12-25T16:29:56Z · bob-cli-16l.1.1] PROPOSED FOLLOW-UP: `bob task restore` and the mail-close card do not recognize custom merge labels — `task_block_has_merge_tombstone` (src/native/task_move/plan.rs) and `is_merge_retirement` (src/native/capture/mail_close.rs) look for the literal "merged into", while capture `>` (already) and `bob task merge` (since this phase) write the first `relations.merge_labels` entry. A merged source under a custom label can be restored as open, or counted as a lost mail watch. Gmail archive scan already handles this in `merge_hold_keys`. No effect with the default label.

[2026-12-25T16:30:13Z · bob-cli-16l.1.1] PROPOSED FOLLOW-UP: a bullet captured into a section whose heading is followed directly by prose swallows that prose — with `## Ideas` then `Prose.` and no blank line or bullets, `@dev#ideas x` writes `- x` immediately above `Prose.`, which Markdown reads as part of the bullet. Reproduced with bob 0.10.0+253. Merges into area and project sections now share this, because this phase matches plain capture placement. The fix belongs in `plan_bullet_insertion` (src/native/capture/sections.rs) and the matching slot helper: add a blank line when prose follows.

[2026-12-25T16:30:29Z · bob-cli-16l.1.1] All five fixes in src/native/task_merge, with docs/task-merge.md and --section help updated. (1) A section, notebook, record, or prose filing cancels before it logs, so the source leaves today's Pomodoros in the same write; capture > shares it. (2) -s '"Title"' keeps its exact spelling in areas, records, notebooks, and prose. (3) Area and project bullets land where plain capture puts them, above the first subheading. (4) Repeats name the real section heading (bob-cli-161), and the same slip for drawers is fixed. (5) bob task merge writes the first relations.merge_labels entry. Verified: five new CLI tests (MG57-MG61) fail on the pre-fix bob and pass now, including live bob task reconcile changing no file after filing into a section, notebook, record, and prose note from a source linked in Today, by merge and by capture. sase tool run check passed (run 3a43c8513f2c141fb2fe138d3167bd7e); just docs-check passed.

## Dependencies

- **Blocks:** [bob-cli-16l.1.3](bob-cli-16l.1.3.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.1/README.md) | [bob-cli-16l.1.1](bob-cli-16l.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2b75690`](https://github.com/bobs-org/bob-cli/commit/2b756907cd43e798500387f1cd902529a4f02295) | fix(task-merge): file tasks into sections where and as asked | [bob-cli-16l.1.1](bob-cli-16l.1.1.md) | 2026-12-25 11:31:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-16l.1.5][2] | Need prior phase results and notes for the picker phase | 1 |
| read-by | [agent:bob-cli-16l.1.6][3] | Need prior and later phase notes for the preview phase | 1 |
| read-by | [agent:bob-cli-16l.1.7][4] | Need earlier phase notes before the tasks phase | 1 |
| read-by | [agent:bob-cli-16l.1.8][5] | Need what earlier phases built so the docs match | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->
