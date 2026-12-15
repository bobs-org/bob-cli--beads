# Bead: bob-cli-wm.2 — Continuation-less overtype and home-scope auto-apply proofs

[Bead Pages](../README.md) / [bob-cli-wm](README.md) / bob-cli-wm.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8w.plan` · **Assignee:** `bob-cli-wm.2` · **Size:** small
**Created:** 2026-12-10 09:09:12 EST · **Closed:** 2026-12-10 13:11:43 EST
**Plan:** [202612/task\_home\_route\_scopes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_home_route_scopes_1.md)

## Description

home-expand: after bob-cli-we.4 lands, widen auto-apply overtype to every continuation-less scoped row (segment matches included, per segment_overtype), exclude digit-led accelerators, prove full-domain uniqueness for the four home kinds with the worked queries, and write the gated superseding decision record.

## Notes

[2026-12-10T17:46:41Z · bob-cli-wm.2] PROPOSED FOLLOW-UP: Mac-measured bench for task-home scope expansion lanes — home-expand ran only apollo release process-spawn A/B (bare @4-@7, @4mon, @6sase, @7cash all within ±2.5% p50 of base, reads identical); the <=50 ms p95 route keystroke and <=100 ms picker-first-open budgets for @4-@7 with accelerators (36/21/42/16 rows hinted live) still need Scripts/capture-perf-report on a real Mac session, ideally in mac-home-rows (bob-cli-wm.4).

[2026-12-10T17:47:07Z · bob-cli-wm.2] Verified: route-scope auto-apply now accepts leaf/root/project/area rows (scoped_row_kind arms; destination proof = plain @stem route span, no new need/diagnostic) and overtype is driven by a "row has no continuation" predicate for stem-prefix and segment matches (leftmost matching segment); album/prose keep null. Digit-led accelerators stay excluded (job_2026 -> job_ in @5). Tests: worked-query table built as fixture shapes (all 28 cells incl. 33/35-row sase menus), docs table, job/job_2026 exact-first no-fire, hidden competitor past truncation, domain-only competitor/duplicate/rowless/wrong-kind unit proofs, unreadable inventory never proposes, @4mon -> itor (lib + CLI wire), #f..#b type expansion byte-identical with 1-7 configured. just check exit 0 (15305 passed); just docs-check passed. Live vault re-measure (apollo): @4 38 rows/36 accelerators, @5 27/21, @6 47/42, @7 18/16; every worked-query cell matches the report simulation; @1-@3 JSON byte-identical to base except widened notebook overtype (@2to -> ols, @2sal -> ary_info). Bench interleaved 20 runs: all scoped p50 within ±2.5% of base; openat reads identical. Memory: new decisions:route-scopes-cover-task-homes; route-scopes-expand-unique-word-boundary-matches marked superseded-in-part with back-link; sase memory init + bob-docs gen run. epic-symbols empty.

[2026-12-10T17:48:13Z · bob-cli-wm.2] Live re-measure, per-row accelerators (apollo, live vault, scopes 1-7 + route_scope_expand unique; "-" = none). @4 leaf 38 rows: bob_better_type_descs=ty bob_easy_task_moves=ea bob_git=gi bob_split_big_files=sp job_email_recruiters=j sase_agent_recovery=reco sase_agents_repo=rep sase_art=- sase_art_file=sase_art_f sase_art_links=li sase_better_config=con sase_better_glossary=gl sase_better_installs=i sase_better_macros=ma sase_better_piw=pi sase_better_plans=plans sase_better_tasks=tasks sase_better_tui=tu sase_better_vars=va sase_blog_launch=lau sase_blog_v1_draft=v1 sase_completion=com sase_goals=go sase_memory=- sase_memory_plan=sase_memory_p sase_memory_webs=w sase_monitor=mon sase_more_agent_clis=cl sase_pager=pa sase_polish_proc_lanes=pol sase_post_blog=pos sase_pre_blog=pre sase_projects=proj sase_pypi_releases=py sase_remote=rem sase_skill_bundles=sk sase_toobig_symvision=to sase_usage=u. @5 root 27 rows: mac_inbox=ma abby=- body=bod cash=ca dev=- family=fa fun=fu gkeep_inbox=gkeep_i gmail_inbox=gm gtd=- gtd_daily=da inbox=- job=- kelly=k love=lo meet_inbox=me recur=r vacation=v abby_connect_four=co bob=bob book_algorithms_to_live_by=al book_four_thousand_weeks=w dev_plex_hack_patch=p gkeep_gdocs_inbox_dump=gd job_2026=job_ sase=- sase_blog=bl. @6 project 47 rows: abby_connect_four=ab bob=- bob_better_type_descs=ty bob_easy_task_moves=ea bob_git=gi bob_split_big_files=sp book_algorithms_to_live_by=al book_four_thousand_weeks=th dev_plex_hack_patch=h gkeep_gdocs_inbox_dump=gk job_2026=job_2 job_email_recruiters=em sase=- sase_agent_recovery=reco sase_agents_repo=rep sase_art=- sase_art_file=sase_art_f sase_art_links=lin sase_better_config=conf sase_better_glossary=gl sase_better_installs=ins sase_better_macros=ma sase_better_piw=pi sase_better_plans=plans sase_better_tasks=tasks sase_better_tui=tu sase_better_vars=va sase_blog=- sase_blog_launch=lau sase_blog_v1_draft=v1 sase_completion=com sase_goals=go sase_memory=- sase_memory_plan=sase_memory_p sase_memory_webs=web sase_monitor=mon sase_more_agent_clis=cl sase_pager=pag sase_polish_proc_lanes=pol sase_post_blog=pos sase_pre_blog=pre sase_projects=proj sase_pypi_releases=py sase_remote=rem sase_skill_bundles=sk sase_toobig_symvision=sy sase_usage=u. @7 area 18 rows: mac_inbox=ma abby=a body=b cash=c dev=de family=fa fun=fu gkeep_inbox=gk gmail_inbox=gm gtd=- gtd_daily=da inbox=- job=j kelly=k love=l meet_inbox=me recur=r vacation=v.

[2026-12-10T18:11:43Z · bob-cli-wm.2] Closed by explicit `sase stitch create -B close` after create_commit landed db436aa3 ("feat(capture): expand task-home route scopes and overtype segment matches"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-wm.2` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-we.4](../bob-cli-we/bob-cli-we.4.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wm.1](bob-cli-wm.1.md) ✓ · ⧖ 2026-12-10
- **Blocks:** [bob-cli-wm.4](bob-cli-wm.4.md) ✓ · ⧖ 2026-12-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-wm.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-wm.2/README.md) | [bob-cli-wm.2](bob-cli-wm.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`db436aa`](https://github.com/bobs-org/bob-cli/commit/db436aa379a20e59f0d503125bec736423855167) | feat(capture): expand task-home route scopes and overtype segment matches | [bob-cli-wm.2](bob-cli-wm.2.md) | 2026-12-10 13:11:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wm.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-wm.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.land/README.md

<!-- sase:referenced-by:end -->
