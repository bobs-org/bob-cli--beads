# Bead: bob-cli-15m.1.7 — Refuse new undescribed labels, then record the rule

[Bead Pages](../README.md) / [bob-cli-15m.1](bob-cli-15m.1.md) / bob-cli-15m.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.7` · **Size:** small
**Created:** 2026-12-23 23:46:42 EST · **Closed:** 2026-12-25 11:56:07 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

## Description

enforce: turn the new-label warning into the relation_label_undescribed refusal in capture and task relate as the one breaking commit, finish the docs, and apply only the accepted memory decisions.

## Notes

[2026-12-25T16:55:30Z · bob-cli-15m.1.7] PROPOSED FOLLOW-UP: `staged_note_index` is an ambiguous glob import in bob-cli unit tests — src/native/capture/note_graph_facts.rs:195 gets it from both `dependencies::*` and `task_complete::*` (src/native/capture/mod.rs:165 and :203). rustc warns that this becomes a hard error in a future release (rust-lang/rust#114095). It is not from this phase; an explicit import fixes it.

[2026-12-25T16:55:37Z · bob-cli-15m.1.7] FOR the land agent: only the first new label is refused, in typed order. `bob capture` exits 2 with top-level `label`, plus `item` and `span` when the draft spells it (not for template rows); `bob task relate` exits 1 with `error.details.label`. Added beyond the plan: the label scan used to skip a note it could not read, which would have made a label used only there look new. Such a label now goes through with a plain warning. That raised the label cache to version 4, so each machine rescans once. `sase memory init` also wanted to refresh sase/memory/sase_beads.md from a newer SASE template; that note is not authorized here, so it was left as it was.

[2026-12-25T16:56:07Z · bob-cli-15m.1.7] A new relation label without a sentence now refuses with relation_label_undescribed in bob capture, its dry run, and bob task relate; the whole batch is refused and no vault file is written. VERIFIED on base 080a0cad1: sase tool run check passed (run 3791cc78ce83319ee617d58d954445ee) and just docs-check passed. Tests cover each standing through capture and relate, `||` and `|` on one new label in a draft, new-project rows, template rows, an unreadable journal, an unreadable note, and a refused batch that leaves the vault byte for byte the same. A scratch-vault run by hand showed the refusal and both ways forward. origin/master has since gained 2b756907c and 6dead4faf: they touch none of these files and the patch applies cleanly, but the check was not rerun on top of them. DOCS: RV9 and RV11 in task-relations.md, capture.md, the capture syntax and JSON references, and the linking guide. MEMORY: only the three authorized notes changed. NOT DONE: the installed apps were not tried against this build; the Mac and Obsidian code already handles the refusal or asks first (read, not run).

## Dependencies

- **Depends on:** [bob-cli-15m.1.6](bob-cli-15m.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.7/README.md) | [bob-cli-15m.1.7](bob-cli-15m.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`787df35`](https://github.com/bobs-org/bob-cli/commit/787df3594577d80b7c91c4cdc53c45f07e9386a5) | feat(relations)!: require a description for new relation labels | [bob-cli-15m.1.7](bob-cli-15m.1.7.md) | 2026-12-25 11:57:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15m.1.7][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.7/README.md

<!-- sase:referenced-by:end -->
