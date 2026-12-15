# Bead: bob-cli-y5 — Printing a second version the same day silently replaces the first one's queued PDF

[Bead Pages](../README.md) / bob-cli-y5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-xt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.land.md) · **Size:** large
**Created:** 2026-12-14 11:32:27 EST · **Closed:** 2026-12-15 12:01:36 EST

## Description

Two versions of one note printed on the same day, while intake can't file, share one queued path:
`xlib/notes/<stem>_<YYMMDD>.pdf`. The second print replaces the first version's waiting PDF, and
nothing says so. Its kept text is safe, and Retry in the Snapshots cabinet prints it again.

This is how `bob ref create -f` names queued files, where `-f` is documented as replacing a queued
PDF. `bob prose snapshot` always prints in that mode, so Bryan gets the replacement without asking
for it. The epic plan (plan:202612/prose_snapshots.md) pins same-day naming to what
`bob ref create -f` does, so changing it is a new design choice rather than unfinished epic work.

Decide first: give the second queued PDF the next `__vN` name, or keep the replacement and say so
in the result. `__vN` touches the reread allocator in src/native/highlights_ref/recapture.rs, which
builds families from filed references only, and the birth lineage for queued rereads in
src/native/highlights_ref/birth.rs.

Proposed by bob-cli-xt.11 (note #3) and reproduced by the bob-cli-xt land agent.

---

\## Bug

- **Location:** `src/native/highlights_ref/recapture.rs preflight_for_stem (families come from filed references, not the xlib queue), reached through create_prose_reading_copy in src/native/highlights_ref/create.rs`

In a scratch vault with BOB_HIGHLIGHTS_INGEST_ON_CREATE=0: `bob prose snapshot post -w`, edit post.md, then `bob prose snapshot post -w` again. xlib/notes holds one PDF, post_<YYMMDD>.pdf, with new bytes. `bob prose snapshots post -f json` shows v2 pending queued and v1 with no pending state and no reading. Two `bob ref create other -P sase -f` runs on an ordinary note do the same.

When intake can't reach the vault remote, the earlier version loses its reading copy and never gets a task. No text is lost, and the cabinet offers Retry.

## Notes

[2026-12-15T17:01:36Z · bob-cli-z0.3] Fixed by epic bob-cli-z0 phase bob-cli-z0.3 (queued_names), choosing to reserve the next __vN. Snapshot prints (bob prose snapshot, its -s retry and -a; later bob snapshots keep through the same route) never replace a queued PDF. When the same-day name holds a queued copy of the same note, the print takes the next free <stem>__vN (recapture::queued_reread) and stamps it as id, under a per-stem names lock (highlights_ref/queued_names.rs) held from naming to install. bob ref scan files the queue in reading order (birth::queue_order_key), so post_X__v2 files after post_X and gets earlier: [[ref/notes/post_X|v1]]. Explicit bob ref create -f keeps replacing, now with 'replaced queued <path>' ('would replace queued <path>' with -d). Reproduced first on the clean tree (one PDF left in xlib, scan filed 1). Regression tests in tests/cli/prose_snapshot.rs: a_second_same_day_version_never_replaces_the_first_ones_queued_copy, two_versions_printed_at_once_take_two_names (fails with the lock disabled), queued_same_day_copies_file_as_one_family, ref_create_force_names_the_queued_copy_it_replaces.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y5: Printing a second version the same day silently replaces the first one's queued PDF [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.3][1] | Phase z0.3 implements and closes this bead | 1 |
| read-by | [agent:research.6v.cdx][2] | Determine same-day queued PDF constraints for independent all-notes snapshot design | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6v.cdx/README.md

<!-- sase:referenced-by:end -->
