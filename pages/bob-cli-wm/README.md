# Bead: bob-cli-wm — Task-home route scopes (@4 leaf projects, @5 root notes, @6 projects, @7 areas)

[Bead Pages](../README.md) / bob-cli-wm

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8w.plan.md) · **Assignee:** `bob-cli-wm.land`
**Created:** 2026-12-10 09:09:11 EST
**Plan:** [202612/task\_home\_route\_scopes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_home_route_scopes_1.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-wr][2] | Sibling epic adds @4-@7 scoped lanes with the same Mac-measure follow-up |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wr/README.md

<!-- sase:links:end -->

## Description

With capture.route_scopes mapping 4 leaf, 5 root, 6 project, and 7 area, typing @4 through @7 in a capture route slot opens a route menu narrowed to that set of task homes. Each menu has a header that says what the filter means, and each row shows where the work will go (breadcrumb, summary, role). A provably unique query expands at once, and fast typing can never mint a misspelled note. Roles agree with Stats and keep-moving by construction. The glossary gains one meaning of Root Note, and capture type filter becomes an alias of Route Scope. Unconfigured vaults behave exactly as before, and an unresolved scope never writes.

## Notes

[2026-12-10T18:44:45Z · bob-cli-we.land] DISCOVERED ISSUE (bob-cli-we land agent, from bob-cli-we.7 note #3, for home-config / bob-cli-wm.5): route_scope_expand: unique does nothing on any host whose resolved bob predates bob-cli 91f1a2dd (rule-B auto-apply). apollo's ~/.cargo/bin/bob was built before it and returned auto_apply null until bob-cli-we.7 ran just install from master b6d4d437; athena and the Mac probably need chezmoi update plus a bob reinstall too. When wm.5 probes each host's resolved bob for keys 4-7, also check rule-B for keys 1-3: 'bob capture-complete -f json --cursor 3 -- @1z' must return auto_apply index 0 with the sase_blog_zettel/ row, and '@2py' must return overtype. Older bob fails safe (menus or ignored keys, never a wrong write), so this is a rollout check, not a defect. Recorded here instead of filed as a task because wm.5 already owns the per-host probe of this same capture.route_scopes block.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-wm.1](bob-cli-wm.1.md) | Four task-home scope kinds, role classifier, and home row detail in bob | ✓ closed | medium | 2026-12-10 | 1 | 1 |
| [bob-cli-wm.2](bob-cli-wm.2.md) | Continuation-less overtype and home-scope auto-apply proofs | ✓ closed | small | 2026-12-10 | 1 | 1 |
| [bob-cli-wm.3](bob-cli-wm.3.md) | Root Note and Route Scope glossary consolidation plus root-note docs sweep | ✓ closed | small | 2026-12-10 | 1 | 1 |
| [bob-cli-wm.4](bob-cli-wm.4.md) | Mac presents task-home scoped menus with crumbs, summaries, and hints | ✓ closed | medium | 2026-12-10 | 1 | 0 |
| [bob-cli-wm.5](bob-cli-wm.5.md) | Probe every host and enable @4 through @7 in Bryan's bob config | ✓ closed | small | 2026-12-10 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wm: Task-home route scopes (@4 leaf projects, @5 root notes, @6 projects, @7 areas) [in_progress]"]
    n1["bob-cli-wm.1: Four task-home scope kinds, role classifier, and home row detail in bob [closed]"]
    n2["bob-cli-wm.2: Continuation-less overtype and home-scope auto-apply proofs [closed]"]
    n3["bob-cli-wm.3: Root Note and Route Scope glossary consolidation plus root-note docs sweep [closed]"]
    n4["bob-cli-wm.4: Mac presents task-home scoped menus with crumbs, summaries, and hints [closed]"]
    n5["bob-cli-wm.5: Probe every host and enable @4 through @7 in Bryan's bob config [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-wm.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.1/README.md) | [bob-cli-wm.1](bob-cli-wm.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-wm.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.2/README.md) | [bob-cli-wm.2](bob-cli-wm.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-wm.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.3/README.md) | [bob-cli-wm.3](bob-cli-wm.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-wm.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.4/README.md) | [bob-cli-wm.4](bob-cli-wm.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-wm.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.5/README.md) | [bob-cli-wm.5](bob-cli-wm.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-wm.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.land/README.md) | [bob-cli-wm](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2459b82`](https://github.com/bobs-org/bob-cli/commit/2459b82755ff0c5bf9250179bc37c9fe15dc17dd) | feat(capture): add leaf, root, project, and area route scopes | [bob-cli-wm.1](bob-cli-wm.1.md) | 2026-12-10 11:31:55 EST |
| bob-cli | [`b6d4d43`](https://github.com/bobs-org/bob-cli/commit/b6d4d43702f8543ebeea0a5c29658b26d66d96bf) | docs(glossary): add Root Note, widen Route Scope, retire other root-note senses | [bob-cli-wm.3](bob-cli-wm.3.md) | 2026-12-10 12:16:41 EST |
| bob-cli | [`db436aa`](https://github.com/bobs-org/bob-cli/commit/db436aa379a20e59f0d503125bec736423855167) | feat(capture): expand task-home route scopes and overtype segment matches | [bob-cli-wm.2](bob-cli-wm.2.md) | 2026-12-10 13:11:12 EST |
| chezmoi | [`chezmoi@cc24028`](https://github.com/bbugyi200/dotfiles/commit/cc24028ad8bc173066eff2652c4f6165a78c72eb) | feat(bob-config): enable @4 leaf, @5 root, @6 project, @7 area route scopes | [bob-cli-wm.5](bob-cli-wm.5.md) | 2026-12-10 15:59:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.land][1] | Sibling epic building on route scopes; check integration overlap with bob-cli-we | 1 |
| read-by | [agent:bob-cli-wm.1][2] | Need epic context and notes | 2 |
| read-by | [agent:bob-cli-wm.3][3] | Check sibling phase status | 1 |
| read-by | [agent:bob-cli-wm.4][4] | Need epic notes and phase status for mac-home-rows | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.4/README.md

<!-- sase:referenced-by:end -->
