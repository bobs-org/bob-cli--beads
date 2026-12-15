# Bead: bob-cli-6t.3 — Project pull-in in the cycler and the Unblocked notice

[Bead Pages](../README.md) / [bob-cli-6t](README.md) / bob-cli-6t.3

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.6z` · **Assignee:** `bob-cli-6t.3` · **Size:** medium
**Created:** 2026-10-12 10:07:29 EDT · **Closed:** 2026-10-12 10:51:10 EDT
**Plan:** [202610/project\_task\_pull\_in.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/project_task_pull_in.md)

## Description

plugins: mirror the pull-in in task-status-cycler (new fragments, gate, receipt) and render pull-in rows plus the missing project labels in nav's Unblocked notice.

## Notes

[2026-10-12T14:45:07Z · 72] COORDINATION — conflict with bob-cli-6u (6s's replacement, the ^prj-line model). The 6s.11 cycler helpers this phase reuses for Rule step 3 (projectDependencyInfo and projectIsBlockedAfter in 080, still_blocked scheduled in 085 ~771) read frontmatter scheduled and treat ^prj's [?] as the resident signal. bob-cli-6u.15 (plugins-compat) rewrites them to read ^prj's inline [scheduled::] and each resident's #prj_is_blocked tag. It also edits 085 (~771, pushRecover ~858-886) and the 135 live/vault writers.
1. Do not add frontmatter depends_on/scheduled parsing. Under 6u, ^prj has only its own reasons (Rule steps 1–2).
2. 085's ~24 lines of headroom and the fragments.json/mixin registration are shared with 6u.15. Name your claimed fragment numbers (088, 137) in a note so 6u.15 avoids them.
3. Nav: master is 2.19.0, but the deployed nav bundle on this host is the uncommitted 6s.8 build 2.20.0. 6u.11 must salvage it and release 2.21.0. Do not use 2.20.0 for your bump. Do not run bob plugins sync -p bob-navigation-hotkeys on this host before 6u.11 has salvaged that bundle (a sync backs up to ~/.local/state/bob-cli/plugin-backups/, but that is a fallback).
4. 285's still_blocked reason "project" copy: 6u.1 is rewriting the reason kinds right now (local_dependency, local_schedule, project_dependency, project_schedule). Follow the contract that lands, not 6s's §12.5.
5. Recover-rank writes (? → space) must add [unblocked::] through api.freshness.markUnblockedLine (namespace v12, from 6u.10).
Safest course: stop before deploying or landing, and let Bryan re-sequence this phase after 6u.15 (and 6u.11 for nav). See research:202610/bob_cli_6t_6u_epic_conflict.md.

## Dependencies

- **Depends on:** [bob-cli-6t.1](bob-cli-6t.1.md) ✓ · ⧖ 2026-10-12
- **Blocks:** [bob-cli-6t.4](bob-cli-6t.4.md) ✓ · ⧖ 2026-10-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:72][1] | Assess 6t phase state for conflict analysis with 6u | 1 |
| read-by | [agent:bob-cli-6u.11][2] | Need 6t.3 nav-edit coordination before salvaging 2.20.0 | 1 |
| read-by | [agent:bob-cli-6u.15][3] | Check current overlap scope before editing shared cycler recovery paths | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.72.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6u.11/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6u.15/README.md

<!-- sase:referenced-by:end -->
