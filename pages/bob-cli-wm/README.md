# Bead: bob-cli-wm — Task-home route scopes (@4 leaf projects, @5 root notes, @6 projects, @7 areas)

[Bead Pages](../README.md) / bob-cli-wm

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8w.plan.md) · **Assignee:** `bob-cli-wm.land`
**Created:** 2026-12-10 09:09:11 EST · **Closed:** 2026-12-10 16:20:46 EST
**Plan:** [202612/task\_home\_route\_scopes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_home_route_scopes_1.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-wr][2] | Sibling epic adds @4-@7 scoped lanes with the same Mac-measure follow-up |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wr/README.md

<!-- sase:links:end -->

## Description

With capture.route_scopes mapping 4 leaf, 5 root, 6 project, and 7 area, typing @4 through @7 in a capture route slot opens a route menu narrowed to that set of task homes. Each menu has a header that says what the filter means, and each row shows where the work will go (breadcrumb, summary, role). A provably unique query expands at once, and fast typing can never mint a misspelled note. Roles agree with Stats and keep-moving by construction. The glossary gains one meaning of Root Note, and capture type filter becomes an alias of Route Scope. Unconfigured vaults behave exactly as before, and an unresolved scope never writes.

## Notes

[2026-12-10T18:44:45Z · bob-cli-we.land] DISCOVERED ISSUE (bob-cli-we land agent, from bob-cli-we.7 note #3, for home-config / bob-cli-wm.5): route_scope_expand: unique does nothing on any host whose resolved bob predates bob-cli 91f1a2dd (rule-B auto-apply). apollo's ~/.cargo/bin/bob was built before it and returned auto_apply null until bob-cli-we.7 ran just install from master b6d4d437; athena and the Mac probably need chezmoi update plus a bob reinstall too. When wm.5 probes each host's resolved bob for keys 4-7, also check rule-B for keys 1-3: 'bob capture-complete -f json --cursor 3 -- @1z' must return auto_apply index 0 with the sase_blog_zettel/ row, and '@2py' must return overtype. Older bob fails safe (menus or ignored keys, never a wrong write), so this is a rollout check, not a defect. Recorded here instead of filed as a task because wm.5 already owns the per-host probe of this same capture.route_scopes block.

[2026-12-10T21:20:46Z · bob-cli-wm.land] Landing verification (bob-cli-wm land agent, 2026-12-10).

STEP 1, VERIFY. All 5 phases closed and checked against source and commits.
- wm.1 home-scopes (2459b827): RouteScopeKind gains Leaf/Root/Project/Area with as_str/menu_label/description/broader, loader slugs, and refusal rows exactly as the contract specifies. HomeRoleClassifier uses HomeResolver over IndexedHomeSource::from_snapshot, gated by CompletionInventoryOptions.with_roles (needs_roles = leaf/root/project only). home_in_scope classifies by note. Breadcrumb is bounded at 16, stops on cycles, and excludes root.md. route_scope carries description, broader, and legend.
- wm.2 home-expand (db436aa3): scoped_row_kind accepts home rows. The destination proof is a plain @stem route span. Overtype uses the no-continuation predicate (segment_overtype=yes). Digit-led accelerators are skipped. Decision record decisions:route-scopes-cover-task-homes exists, and the we.4 record is marked partly superseded.
- wm.3 root-glossary (b6d4d437, plus bob-plugins 140fe104): Root Note strand added and Route Scope widened with the capture type filter and digit scope aliases (filter_term_headline=route_scope). Root Card, Root Parent, Leaf Project, and Top-Level Project are consolidated. The docs sweep has no stale root-note senses left in docs or user-visible strings. Memory edits stayed in the authorized set (memory_glossary=yes, memory_home_scope_decision=yes).
- wm.4 mac-home-rows: bob-mac-capture 18f8b442 is on master. Its tree da13fab2 is byte-identical to macos-ci-check snapshot c1ef8e75, whose run 48636026294 was all green. The master push run 48641862612 failed only on hosted-runner acquisition (no job ran); I re-queued it. home_row_detail=yes: crumbs, summary, role badge, header, and legend all come from Bob JSON.
- wm.5 home-config: chezmoi cc24028a on origin/master enables 4 leaf, 5 root, 6 project, 7 area.
- Live apollo smoke: @4/@5/@6/@7 return 38/27/47/18 rows with the correct kind and label; broader is 6 for @4 and 5 for @7. @7c auto-applies cash with overtype "ash". @4mon overtypes "itor". 'bob capture --dry-run "@4sa test"' refuses with exit 2. Epic note #1's rule-B check for keys 1-3 also passes: @1z gives auto_apply index 0 (sase_blog_zettel/) and @2py gives overtype "thon". wm.5 reinstalled bob on all three hosts from 1fdef9b1.
- Tests: on master 1fdef9b1, cargo test filtered to home_scopes/home_expand/route_scope/home_roles passed (66 lib + 10 CLI). just docs-check passed.

STEP 2, INTEGRATE. Non-epic commits since the epic started: ea2924d4, 91f1a2dd (we.4, which wm.1 rebased onto and wm.2 extended), c5d3eaf7, 46bcbf76, 126810c0, 2687e202, e567457e, and 1fdef9b1. The docs refreshes 2687e202 and 1fdef9b1 already document the seven kinds and the description/broader/legend/role fields in the configuration, json-outputs, and capture-syntax references. The book commits add no competing role logic: book projects under gtd classify as root with crumb [gtd]. No bob-plugins code consumes route_scope. bob-cli-we is closed. No integration edits were needed.

STEP 3, FOLLOW-UPS (7 proposals plus epic note #1):
- wm.1 #1, bench_capture cold A/B caches: new task bob-cli-ww (bug, small), related to bob-cli-ug.
- wm.2 #1 and wm.4 #1, Mac-measured @4-@7 lanes: duplicates of bob-cli-wr. Recorded one +1 with both phases' evidence. The M1 ~155 ms subprocess floor was added as a note on bob-cli-tg.
- wm.3 #1, bob-plugins docs-check.sh poisons CARGO_TARGET_DIR: new task bob-cli-wx (bug, small).
- wm.4 #2, RenderFixtureWriter blank list and inverted light styles: new task bob-cli-wy (bug, medium).
- wm.5 #1, hosts' path-installed bob never auto-advances: new task bob-cli-wz (feature, medium).
- wm.5 #2, chezmoi sources lag and settings.json clobber risk: duplicate of bob-cli-wv. Recorded a +1 with the athena/Mac lag evidence.
- Epic note #1 (rule-B on old host bob): resolved by wm.5's reinstall and re-verified above.
None of these was caused by the epic. epic-symbols: none.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-wm.1](bob-cli-wm.1.md) | Four task-home scope kinds, role classifier, and home row detail in bob | ✓ closed | medium | 2026-12-10 | 1 | 1 |
| [bob-cli-wm.2](bob-cli-wm.2.md) | Continuation-less overtype and home-scope auto-apply proofs | ✓ closed | small | 2026-12-10 | 1 | 1 |
| [bob-cli-wm.3](bob-cli-wm.3.md) | Root Note and Route Scope glossary consolidation plus root-note docs sweep | ✓ closed | small | 2026-12-10 | 1 | 2 |
| [bob-cli-wm.4](bob-cli-wm.4.md) | Mac presents task-home scoped menus with crumbs, summaries, and hints | ✓ closed | medium | 2026-12-10 | 1 | 1 |
| [bob-cli-wm.5](bob-cli-wm.5.md) | Probe every host and enable @4 through @7 in Bryan's bob config | ✓ closed | small | 2026-12-10 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wm: Task-home route scopes (@4 leaf projects, @5 root notes, @6 projects, @7 areas) [closed]"]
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
| [bbugyi200.apollo.bob-cli-wm.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.3/README.md) | [bob-cli-wm.3](bob-cli-wm.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-wm.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.4/README.md) | [bob-cli-wm.4](bob-cli-wm.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-wm.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.5/README.md) | [bob-cli-wm.5](bob-cli-wm.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-wm.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.land/README.md) | [bob-cli-wm](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2459b82`](https://github.com/bobs-org/bob-cli/commit/2459b82755ff0c5bf9250179bc37c9fe15dc17dd) | feat(capture): add leaf, root, project, and area route scopes | [bob-cli-wm.1](bob-cli-wm.1.md) | 2026-12-10 11:31:55 EST |
| bob-cli | [`b6d4d43`](https://github.com/bobs-org/bob-cli/commit/b6d4d43702f8543ebeea0a5c29658b26d66d96bf) | docs(glossary): add Root Note, widen Route Scope, retire other root-note senses | [bob-cli-wm.3](bob-cli-wm.3.md) | 2026-12-10 12:16:41 EST |
| bob-plugins | [`bob-plugins@140fe10`](https://github.com/bobs-org/bob-plugins/commit/140fe104ba11a9ab6be4eaefcdb5e4b2b30df2bd) | docs(ref-reparent): say vault-root and vault root instead of root note | [bob-cli-wm.3](bob-cli-wm.3.md) | 2026-12-10 12:17:19 EST |
| bob-cli | [`db436aa`](https://github.com/bobs-org/bob-cli/commit/db436aa379a20e59f0d503125bec736423855167) | feat(capture): expand task-home route scopes and overtype segment matches | [bob-cli-wm.2](bob-cli-wm.2.md) | 2026-12-10 13:11:12 EST |
| bob-mac-capture | [`bob-mac-capture@18f8b44`](https://github.com/bobs-org/bob-mac-capture/commit/18f8b442c92bda45d6653b20b965cdd05aac6c9a) | feat(capture): present task-home route-scope menus with crumbs, summaries, and hints | [bob-cli-wm.4](bob-cli-wm.4.md) | 2026-12-10 15:36:14 EST |
| chezmoi | [`chezmoi@cc24028`](https://github.com/bbugyi200/dotfiles/commit/cc24028ad8bc173066eff2652c4f6165a78c72eb) | feat(bob-config): enable @4 leaf, @5 root, @6 project, @7 area route scopes | [bob-cli-wm.5](bob-cli-wm.5.md) | 2026-12-10 15:59:38 EST |
| bob-cli--plans | [`bob-cli--plans@d157dec`](https://github.com/bobs-org/bob-cli--plans/commit/d157decfebdf531f56820f44c55ebeb9a7497ee4) | chore(plans): mark task\_home\_route\_scopes\_1 done after bob-cli-wm landed | [bob-cli-wm](README.md) | 2026-12-10 16:21:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-we.land][1] | Sibling epic building on route scopes; check integration overlap with bob-cli-we | 1 |
| read-by | [agent:bob-cli-wm.1][2] | Need epic context and notes | 2 |
| read-by | [agent:bob-cli-wm.3][3] | Check sibling phase status | 1 |
| read-by | [agent:bob-cli-wm.4][4] | Need epic notes and phase status for mac-home-rows | 1 |
| read-by | [agent:bob-cli-wm.5][5] | Check epic phase statuses for home-config gating | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-we.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.5/README.md

<!-- sase:referenced-by:end -->
