# Bead: bob-cli-xt.11 — Accept it on the real post, then settle memory

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.11` · **Size:** medium
**Created:** 2026-12-13 20:24:16 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

finish: Confirm every host is current, recover the old versions, run the end-to-end script, the live acceptance on the real post and a scratch run on the Mac, and apply only the accepted memory decisions after bob-cli-xs.13.

## Notes

[2026-12-14T11:52:14Z · bob-cli-xt.11] check phase notes -r

[2026-12-14T15:01:06Z · bob-cli-xt.11] PROPOSED FOLLOW-UP: give the other single-note bob commands the settled read — Obsidian saves by emptying a file and then writing it (a 12 ms gap measured), so a bob command that reads just then sees an empty note. src/native/saved_note.rs now covers bob prose (except adopt) and bob props show; bob props update and the other commands plugins run on one note still read directly.

[2026-12-14T15:01:12Z · bob-cli-xt.11] PROPOSED FOLLOW-UP: keep both PDFs when two versions of a note are printed while the first is still queued — the second print reuses the same queued path (xlib/notes/<stem>_<YYMMDD>.pdf), so the first version loses its waiting reading copy. Its text is safe and Retry prints it again. This is how bob ref create already names queued files.

## Dependencies

- **Depends on:** [bob-cli-xt.1](bob-cli-xt.1.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.10](bob-cli-xt.10.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.9](bob-cli-xt.9.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.11.md) | [bob-cli-xt.11](bob-cli-xt.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2b25178`](https://github.com/bobs-org/bob-cli/commit/2b25178d641f14505ac3ea4076e31665032b63cd) | fix(prose): settle prose snapshots and record them in memory | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:21:02 EST |
| bob-plugins | [`bob-plugins@4281005`](https://github.com/bobs-org/bob-plugins/commit/428100515076fa7cd1388f918fac3c5edd0bf711) | fix(snapshots): make the Snapshot sheet work end to end | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:23:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | See whether its uncommitted plugin build is about to land | 2 |
| read-by | [agent:bob-cli-xs.land][2] | Is the sibling finish phase already fixing the shared test failures and redeploying ledger-tools | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md

<!-- sase:referenced-by:end -->
