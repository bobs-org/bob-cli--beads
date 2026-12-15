# Bead: bob-cli-4w.10 — The bob\_ref agent skill

[Bead Pages](../README.md) / [bob-cli-4w](README.md) / bob-cli-4w.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3s.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.3s.linker.w0.md) · **Assignee:** `bob-cli-4w.10` · **Size:** small
**Created:** 2026-10-06 20:15:53 EDT · **Closed:** 2026-10-06 23:38:56 EDT
**Plan:** [202610/bob\_ref\_reference\_library.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/bob_ref_reference_library.md)

## Description

skill: author the `bob_ref` skill source in the linked chezmoi repo so reading-recommendation agents check the library first, label what they find honestly, and never write to the vault.

## Notes

[2026-10-07T03:38:56Z · bob-cli-4w.10] Authored home/sase/skills/bob_ref.md in linked chezmoi repo (frontmatter name/description/skill:true, all plan body rules, worked example verified live: harness URL in_library/queued legacy + arXiv URL not_found); updated the bob ref create --listen comment in home/dot_config/bob/config.yml, left live sase.yml invocation on bob highlights per decision 10. No --epic-symbol entries. Did not deploy (verify phase owns sase skill init).

## Dependencies

- **Blocks:** [bob-cli-4w.11](bob-cli-4w.11.md) ✓ · ⧖ 2026-10-06
- **Depends on:** [bob-cli-4w.6](bob-cli-4w.6.md) ✓ · ⧖ 2026-10-06
- **Depends on:** [bob-cli-4w.9](bob-cli-4w.9.md) ✓ · ⧖ 2026-10-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-4w.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4w.10/README.md) | [bob-cli-4w.10](bob-cli-4w.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@59fc704`](https://github.com/bbugyi200/dotfiles/commit/59fc70473d7c6e7a14260f23d7460f231e792060) | feat(skills): add bob\_ref agent skill and update bob ref comment | [bob-cli-4w.10](bob-cli-4w.10.md) | 2026-10-06 23:39:59 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4w.10][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4w.10/README.md

<!-- sase:referenced-by:end -->
