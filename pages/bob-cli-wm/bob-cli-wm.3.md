# Bead: bob-cli-wm.3 — Root Note and Route Scope glossary consolidation plus root-note docs sweep

[Bead Pages](../README.md) / [bob-cli-wm](README.md) / bob-cli-wm.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8w.plan.md) · **Assignee:** `bob-cli-wm.3` · **Size:** small
**Created:** 2026-12-10 09:09:12 EST · **Closed:** 2026-12-10 12:15:08 EST
**Plan:** [202612/task\_home\_route\_scopes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md)

## Description

root-glossary: after bob-cli-we.4's Route Scope strand lands, add the Root Note strand, widen Route Scope to seven kinds with the capture type filter alias, consolidate Root Card, Root Parent, Leaf Project, Top-Level Project, Event Task, and Task Split, and retire the other root-note senses in docs and user-visible strings.

## Notes

[2026-12-10T17:14:51Z · bob-cli-wm.3] PROPOSED FOLLOW-UP: bob-plugins docs:check poisons the caller's cargo target dir — scripts/docs-check.sh runs bob-cli's just docs-check from the ~/.cache/bob-plugins-docs master clone with the inherited CARGO_TARGET_DIR; cargo dep-info is workspace-relative, so the clone's newer build made this workspace's edited bob_cli look fresh and the first just docs-gen silently regenerated docs/reference/cli from master code (caught only because capture-task-id.md did not change; fixed by touching sources). The script (or bob-docs) should give the cache clone its own CARGO_TARGET_DIR.

[2026-12-10T17:15:08Z · bob-cli-wm.3] Glossary (memory_glossary=yes, filter_term_headline=route_scope): new Root Note strand (structural, no duration language, Not list: root.md, vault-root file, [root::] override, ROOT pill); Route Scope widened in place to seven kinds with aliases capture type filter + digit scope (kept scope digit), not-a-type-lead/not-creation opener, route_scope span + needs, zero-write refusal, rule-B full-domain uniqueness, opt-in expansion, Mac thin client, 4|5 role vs 6|7 type; Leaf Project opens 'not a root note' and drops its duplicated H1 and Requested line; Root Parent rule is 'first root note on the walk'; Top-Level Project 'every top-level project is a root note'; Root Card says 'the vault root, root.md' and its Not list gains root note. Deviation: Event Task and Task Split now name the '[root::] note' instead of linking [[root-note]], because that note can be a leaf project and Root Note excludes the [root::] override. Docs sweep: vault-root-file sense -> 'vault-root file' in capture.md (6), records.md, ref.md, task-dependencies.md (2), highlights-ref-sync.md (2), capture-task-id --route help + generated CLI page, ref_residence warning; root.md sense -> 'the vault root (root.md)' in areas/graph.rs error and bob-plugins docs/develop/ref-reparent.md (mounted source; plugins synced). pomodoro-homes.md and plan.md keep reporting-root wording (no glossary links on those pages). Two 'not a root note' tests updated. Verified: sase memory init, just docs-gen (glossary + CLI reference regenerated), just docs-check pass, bob-plugins npm run docs:check pass, cargo fmt clean, just check exit 0. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-we.4](../bob-cli-we/bob-cli-we.4.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wm.1](bob-cli-wm.1.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-wm.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.3/README.md) | [bob-cli-wm.3](bob-cli-wm.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b6d4d43`](https://github.com/bobs-org/bob-cli/commit/b6d4d43702f8543ebeea0a5c29658b26d66d96bf) | docs(glossary): add Root Note, widen Route Scope, retire other root-note senses | [bob-cli-wm.3](bob-cli-wm.3.md) | 2026-12-10 12:16:41 EST |
| bob-plugins | [`bob-plugins@140fe10`](https://github.com/bobs-org/bob-plugins/commit/140fe104ba11a9ab6be4eaefcdb5e4b2b30df2bd) | docs(ref-reparent): say vault-root and vault root instead of root note | [bob-cli-wm.3](bob-cli-wm.3.md) | 2026-12-10 12:17:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wm.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.3/README.md

<!-- sase:referenced-by:end -->
