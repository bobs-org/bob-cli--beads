# Bead: bob-cli-xt.11 — Accept it on the real post, then settle memory

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.11` · **Size:** medium
**Created:** 2026-12-13 20:24:16 EST · **Closed:** 2026-12-14 11:08:24 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

finish: Confirm every host is current, recover the old versions, run the end-to-end script, the live acceptance on the real post and a scratch run on the Mac, and apply only the accepted memory decisions after bob-cli-xs.13.

## Notes

[2026-12-14T11:52:14Z · bob-cli-xt.11] check phase notes -r

[2026-12-14T15:01:06Z · bob-cli-xt.11] PROPOSED FOLLOW-UP: give the other single-note bob commands the settled read — Obsidian saves by emptying a file and then writing it (a 12 ms gap measured), so a bob command that reads just then sees an empty note. src/native/saved_note.rs now covers bob prose (except adopt) and bob props show; bob props update and the other commands plugins run on one note still read directly.

[2026-12-14T15:01:12Z · bob-cli-xt.11] PROPOSED FOLLOW-UP: keep both PDFs when two versions of a note are printed while the first is still queued — the second print reuses the same queued path (xlib/notes/<stem>_<YYMMDD>.pdf), so the first version loses its waiting reading copy. Its text is safe and Retry prints it again. This is how bob ref create already names queued files.

[2026-12-14T16:08:24Z · bob-cli-xt.11--1] Verified on athena, apollo and the Mac: bob 2b25178d6 installed and all four plugin markers present (bob-host-currency rc=0). Real post history v1-v3 recovered from git with matching bytes on all hosts; v4 came from bob-cli-xs.13. Mac acceptance on a scratch vault: both outcomes, forced failure then Retry, note unchanged, live vault untouched. CI on 2b25178d6 was red: two prose_snapshot tests assumed a New York clock (red since f3f35b3eb), and a macOS-only failure exposed a real bug, bob ref create not archiving prose when the vault path goes through a symlink. Both fixed in this turn's commit; just check passes on a UTC clock (52 targets). CI on the new commit has not run yet. Athena's bob-ledger-tools is agent 1mm--code's uncommitted 1.187.31 build on top of this phase's landed 1.187.30; not overwritten. Two PROPOSED FOLLOW-UP notes recorded.

## Dependencies

- **Depends on:** [bob-cli-xt.1](bob-cli-xt.1.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.10](bob-cli-xt.10.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.9](bob-cli-xt.9.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.11.md) | [bob-cli-xt.11](bob-cli-xt.11.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2b25178`](https://github.com/bobs-org/bob-cli/commit/2b25178d641f14505ac3ea4076e31665032b63cd) | fix(prose): settle prose snapshots and record them in memory | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:21:02 EST |
| bob-plugins | [`bob-plugins@4281005`](https://github.com/bobs-org/bob-plugins/commit/428100515076fa7cd1388f918fac3c5edd0bf711) | fix(snapshots): make the Snapshot sheet work end to end | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:23:04 EST |
| bob-cli | [`725e292`](https://github.com/bobs-org/bob-cli/commit/725e2926c9fd7dd53f0c87547e9bbd4a4b9e162c) | fix(prose): archive before \`bob ref create\` prints in a symlinked vault | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 11:09:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mm--code][1] | Its uncommitted bob-ledger-tools 1.187.28 build blocks my plugin deploy; need its scope and whether it is close to landing | 2 |
| read-by | [agent:bob-cli-xs.13][2] | See whether its uncommitted plugin build is about to land | 2 |
| read-by | [agent:bob-cli-xs.land][3] | Is the sibling finish phase already fixing the shared test failures and redeploying ledger-tools | 1 |
| read-by | [agent:bob-cli-xt.11--1][4] | Resume the finish phase: confirm notes and status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.11.md

<!-- sase:referenced-by:end -->
