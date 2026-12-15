# Bead: bob-cli-jh — Capture dependency promotion rewrites a closed (even done/) prerequisite to \[\*\]/\[/\] in place

[Bead Pages](../README.md) / bob-cli-jh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-j5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j5.land.md) · **Size:** small
**Created:** 2026-11-10 01:52:03 EST · **Closed:** 2026-11-17 11:43:16 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-j5][1] | Found by bob-cli-j5's land agent during the restore phase's audit of in-place reopen writers; bob task restore -r is the sanctioned way to reopen an archived task |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j5/README.md

<!-- sase:links:end -->

## Description

Proposed by the bob-cli-j5 land agent (bob-cli-j5.land). The restore phase (bob-cli-j5.6, step 5 of plan:202611/done_notes_archiving_fixes.md) required an audit of in-place reopen writers that can target a done/ row. The phase never recorded that audit, so the land agent ran it. This is the only writer it found. Not caused by epic bob-cli-j5: the code dates from 66c4ddbd (bob-cli-6u.8, 2026-10-12) and 67181114.

\## What is wrong

`src/native/capture/dependencies.rs::plan_promotions` (around line 2087) raises a capture's prerequisites to the dependent's lane (`[*]` Next or `[/]` In Progress). It can rewrite a **closed** prerequisite, including an archived row inside `done/`, to an open status in place. It leaves the row's `[completion::]`/`[cancelled::]` field in place.

The contract says otherwise. docs/task-dependencies.md:229 says a link promotes the task's *open* prerequisites, and docs/task-dependencies.md:520 says "Closed lines are never edited."

\## Root cause (from reading the code)

1. Outside the `^prj` branch, the seeds passed to `plan_promotions` are all of `merged_identities`:
   - the existing-dependent path, around lines 2935-2946: `else { merged_identities.clone() }`;
   - the new-task path, around lines 3216-3229: `&merged_identities`.

   `merged` deliberately includes closed and archive prerequisites; the comment near line 2744 says "closed, archive, and unresolvable prerequisites never block". Only the `^prj` branch filters seeds with `graph.open`.
2. In `plan_promotions`, the BFS skips non-open *edges* (line ~2114). Seeds, however, go into `desired` unconditionally.
3. The final loop skips a row only when `graph.never_raise` contains it, or when `lane_for_status(current).is_some_and(|known| known >= lane)`. `lane_for_status` returns `None` for `x`/`X`/`-` (around line 1143), so a closed seed falls through to `replace_status_char(line, lane_checkbox(lane))`.
4. The dependency graph's vault walk includes `done/` (capture_dependency_tasks.rs around lines 229-237). An archived prerequisite named as `&done/x_done:id` therefore reaches this path. The BLOCKS mirror, by contrast, does skip `!open` and `is_archive_path` prerequisites (around lines 3141-3147).

\## Suggested fix

- Filter promotion seeds by `graph.open` on both paths, matching the `^prj` branch.
- Add a defensive `graph.open` check in `plan_promotions`'s final loop.
- Add capture tests: a Next (`[*]`) dependent gains `&note:id` for (a) a closed `[x]` prerequisite in a live area note and (b) an archived `[x]` prerequisite in `done/`. Neither prerequisite line may change, and the Depends-On line is still written.

---

\## Bug

- **Location:** `src/native/capture/dependencies.rs::plan_promotions (seeds at ~2935-2946 and ~3216-3229; final loop ~2147-2160)`

Not yet reproduced end to end; the evidence is the code path traced above. Suggested repro in a temp vault:

1. `area.md` (type [[area]]) holds an open Next dependent `- [*] #task Dependent ^dep`.
2. `done/old_done.md` holds `- [x] #task Old [completion:: 2026-10-01] ^old [id:: old-id]`. Also try a closed `[x]` prerequisite in a live area note.
3. Run `bob capture` naming the existing dependent with an `&` dependency on that closed prerequisite (`@area+dep &done/old_done:old`, or the existing-task dependency form from docs/task-dependencies.md).
4. The planned write rewrites the prerequisite line to `- [*] ...` with its completion field intact. Expected: the prerequisite line is untouched.


A closed task, possibly inside done/, silently becomes Next or In Progress while keeping its completion date. An open task left in done/ drops out of every lane: archive health reports open_task_in_archive and the plugins treat it as archived history. Live closed rows reopen without the user asking. It needs an explicit dependency on a closed prerequisite from a Next or In Progress dependent, so it is uncommon but silent.

## Notes

[2026-11-17T16:43:16Z · bob-cli-mr.2] Capture promotion seeds now filter graph.open on both non-^prj paths (existing dependent and new task); plan_promotions skips closed/cancelled rows and archive paths before replace_status_char. Verified tests: capture_does_not_promote_closed_done_or_cancelled_prerequisites (Next and In Progress x live [x], done/ [x], cancelled [-]), capture_new_task_does_not_promote_a_closed_prerequisite, capture_promotion_walks_through_prj_without_raising_it, promotion_walks_through_a_blocked_seed_without_raising_it. Dry-run and live temp vault: archived [x] line stayed byte-identical, Depends-On still written, dependent stayed Next. bob-plugins JS already filters addedOpen — no plugin change. Fix lands with bob-cli-mr.2.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jh: Capture dependency promotion rewrites a closed (even done/) prerequisite to [*]/[/] in place [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-mr.land--2][2] | Need jh status for T1 closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md

<!-- sase:referenced-by:end -->
