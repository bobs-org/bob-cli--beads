# Bead: bob-cli-ux.9 — Rehearsal, docs pass, and live verification

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.9` · **Size:** small
**Created:** 2026-12-06 09:02:26 EST · **Closed:** 2026-12-06 14:18:38 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

acceptance: Install bob, deploy the plugins, rehearse the whole round trip on a disposable vault clone with the sase_blog_drafts topology, check idempotency and the docs, then do the live step chosen in the live_cancel decision.

## Notes

[2026-12-06T19:17:58Z · bob-cli-ux.9] PROPOSED FOLLOW-UP: Period-brief Dropped grouping — group cascaded cancels in the period brief Dropped list and add a Stats dropped_with_project count (plan out of scope).

[2026-12-06T19:18:04Z · bob-cli-ux.9] PROPOSED FOLLOW-UP: Done leftovers offer — when a project is closed as Done, offer to cancel leftover open residents; Done never cascades (plan out of scope).

[2026-12-06T19:18:09Z · bob-cli-ux.9] PROPOSED FOLLOW-UP: Reconcile cancelled-link notes — reconcile still drops authored notes when removing cancelled Pomodoro links (pre-existing in task_status_hooks/structure.rs; plan out of scope).

[2026-12-06T19:18:14Z · bob-cli-ux.9] PROPOSED FOLLOW-UP: Mac project_cascades rendering — Mac Capture does not yet render the additive project_cascades JSON (plan out of scope; decisions:mac-capture-is-a-thin-client).

[2026-12-06T19:18:19Z · bob-cli-ux.9] PROPOSED FOLLOW-UP: Restore skips inherited project blocking — after bob projects reopen sase_blog_drafts, 31 wave-chain rows returned [?], 4 heads returned Ready [ ] with no #prj_is_blocked, and bob task reconcile --dry-run planned 34 prj_is_blocked_tags_added plus 4 marked_blocked (including sase_blog#^v1-draft); next reconcile heals it, but Design says restore re-derives Blocked in the same pass.

[2026-12-06T19:18:38Z · bob-cli-ux.9] Rehearsed on a disposable vault clone (remotes stripped): cancel dry-run reported 35 tasks/0 subprojects; live cancel wrote 36 [-] lines, 35 📁 entries sharing stamp 2026-12-06 14:06, no #prj_is_blocked, no new [unblocked::] on residents, status canceled, sase_blog#^v1-draft recovered. Reopen restored 35 with no log residue (31 wave-chain [?]). Hand-edited [-] + sync matched that cascade. A prepended hand reason on ^why-a-tui stayed canceled after reopen (34 restored). Second sync and reconcile dry-run planned no cascade-related writes. Archive skipped the canceled note as finished_project; move into it refused; gmail/archive unit guards passed. just install, plugins sync (0 copied/34 unchanged), just docs-check, and help for projects cancel/reopen/reconcile verified. live_cancel=bryan: live vault untouched. Expanded decisions:project-cancel-takes-its-work and ran sase memory init. Out-of-scope items plus restore inherited-blocking gap recorded as PROPOSED FOLLOW-UP. epic-symbols empty.

## Dependencies

- **Depends on:** [bob-cli-ux.3](bob-cli-ux.3.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-ux.5](bob-cli-ux.5.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-ux.7](bob-cli-ux.7.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-ux.8](bob-cli-ux.8.md) ✓ · ⧖ 2026-12-06

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
