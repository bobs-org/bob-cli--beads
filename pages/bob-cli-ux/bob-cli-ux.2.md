# Bead: bob-cli-ux.2 — bob projects sync cascades and restores

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.2` · **Size:** medium
**Created:** 2026-12-06 09:02:25 EST · **Closed:** 2026-12-06 11:24:05 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

sync: Wire the planner into bob projects sync. Cascade when a ^prj turns canceled, restore on every run, and keep a refused project pending. Add JSON events and human lines, add -o/--offline, and rewrite the docs/projects.md cancel contract as a ! break.

## Notes

[2026-12-06T16:24:05Z · bob-cli-ux.2--1] Closed by explicit `sase stitch create -B close` after create_commit landed e2e9705a ("feat(projects)!: cancel a project's open work with it"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-ux.2` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-ux.1](bob-cli-ux.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.4](bob-cli-ux.4.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.5](bob-cli-ux.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ux.2.md) | [bob-cli-ux.2](bob-cli-ux.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e2e9705`](https://github.com/bobs-org/bob-cli/commit/e2e9705a45884862f9e88ddd65c5bf55165bed03) | feat(projects)!: cancel a project's open work with it | [bob-cli-ux.2](bob-cli-ux.2.md) | 2026-12-06 11:23:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.2--1][1] | Check notes and remaining work before final submit | 2 |
| read-by | [agent:bob-cli-ux.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ux.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
