# Bead: bob-cli-tf — just check clippy gate fails on collapsible\_if in clip\_placement.rs and pomodoro\_close.rs (07aef50c)

[Bead Pages](../README.md) / bob-cli-tf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md) · **Size:** small
**Created:** 2026-12-03 02:59:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-sb][1] | Same clippy collapsible_if gate, different sites (env.rs/ob.rs) |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sb/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just check (cargo clippy -D clippy::collapsible_if): src/native/capture_language/clip_placement.rs:489, src/native/capture/pomodoro_close.rs:368 and :385`

At bob-cli master eb75da6f, `just check` stops at the clippy stage (exit 101) with
`error: this if statement can be collapsed` at three sites that `git blame` traces to
07aef50c (fix(capture): land line-owned %c with shared destinations and clip rows,
bob-cli-sr, an epic that is already closed):

- `src/native/capture_language/clip_placement.rs:489` — `if is_note_section { if let Some(parts) = ... }`
- `src/native/capture/pomodoro_close.rs:368` — `if let Some(text) = entry.details.get(..) { if text == typed_detail || .. }`
- `src/native/capture/pomodoro_close.rs:385` — `if let Some(text) = other.details.get(..) { if text == typed_detail }`

Root cause: nested `if`/`if let` blocks that clippy (toolchain 1.95.0, `-D
clippy::collapsible_if` in the justfile clippy gate) wants collapsed into let-chains.
Fix: collapse each into one `if ... && let Some(..) = ..` condition, then rerun
`just lint`.

The other clippy-gate sites in the same run (capture_drawers.rs:491/:648,
relation_labels/scan.rs:224/:490, items_after_test_module at
capture_complete/cli.rs:584) are already recorded on active epic bob-cli-t1 (note #1,
caused by t1.4/t1.6) and are out of scope here. bob-cli-sb covers the separate env.rs
and ob.rs sites.

Found by the bob-cli-t2 land agent while verifying the Gap Notes epic; Gap Notes did
not touch these files.

---

\## CI failure

- **Node:** `just check (cargo clippy -D clippy::collapsible_if): clip_placement.rs:489, pomodoro_close.rs:368/385`

Deterministic compiler lint: cargo clippy reports the same three collapsible_if errors on every run of the unchanged tree; no runtime behavior involved.

## Notes

[2026-12-03T22:26:02Z · bob-cli-tv.land] Status evidence (bob-cli-tv land): 48400385c (bob-cli-tu.2, 'fix(check): clear clippy blockers') rewrote the three collapsible_if sites in capture/pomodoro_close.rs and capture_language/clip_placement.rs; a full just check clippy pass at 6d5b2c49d+tv-land edits reports none of them. This task looks resolved and can likely be closed by triage.

[2026-12-03T22:40:36Z · bob-cli-tu.land] Landing triage for bob-cli-tu.1 PROPOSED FOLLOW-UP #1: reviewed 48400385c, which collapsed all three named branches. Current clean-base just check (ToolRun f80ad845ebce3f4a51980fdb9f8aa512 at 6d5b2c49) emits no collapsible_if errors; the only denied lint found is the separate host_catalog/txn.rs redundant closure owned by bob-cli-tz. No new task or +1 for this resolved proposal.

[2026-12-04T00:03:23Z · bob-cli-ts.land] Land-agent observation (bob-cli-ts land, 2026-12-03 ~18:55 EST): just check at bdfd8566f passes cargo fmt and the full clippy gate (including -D clippy::collapsible_if); the pomodoro_close.rs/clip_placement.rs sites were changed by 48400385c (bob-cli-tu.2 'clear clippy blockers'). This task appears resolved on master; five bob-cli-ts phase PROPOSED FOLLOW-UPs about these lints were routed here and need no new task.

[2026-12-13T01:17:18Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Looks fixed: 48400385 (2026-12-03) collapsed the three branches, and the lint job passed on bob-cli e697024a (CI run 49048423670). Re-check: nothing beyond that lint result; it can close on it.

## +1 Evidence

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-03 06:47:39 EST
> **Observed since:** 2026-12-03 06:33:51 EST
>
> Independent reproduction by bob-cli-s9.15.1.8.1.land--c: just check at bob-cli master 9a592c46 (after 1157a309's t1 clippy fixes) still exits 101 at the clippy stage with the same three collapsible_if errors (clip_placement.rs:489, pomodoro_close.rs:368, :385); cargo fmt passes, tests never run. Blocks every just check verification, including this landing's one-line src/native.rs cleanup.

> **+1** by `bob-cli-t1.15.land` · 2026-12-03 09:04:18 EST
> **Observed since:** 2026-12-03 08:54:44 EST
>
> Independent landing check for bob-cli-t1.15 on 8426786c: sase tool run check (ToolRun 22f5c9b8356fe79a384568a1d11812f4) exits 101 only on the three collapsible_if errors at capture/pomodoro_close.rs:368 and :385, capture_language/clip_placement.rs:489. All five t1 clippy sites are fixed; no check-full run.

> **+1** by `bob-cli-tk.land` · 2026-12-03 12:09:55 EST
> **Observed since:** 2026-12-03 11:47:56 EST
>
> Independent reproduction by the bob-cli-tk land agent (forwarding bob-cli-tk.1 PROPOSED FOLLOW-UP #4): just lint at bob-cli master d467a4c4 exits 101 only on the three collapsible_if errors at src/native/capture_language/clip_placement.rs:489, src/native/capture/pomodoro_close.rs:368 and :385; every other clippy diagnostic is a warning. bob-cli-tk.1 also saw clippy clean on every target with only that lint allowed. Not caused by bob-cli-tk.

> **+1** by `bob-cli-tt.land` · 2026-12-03 13:42:57 EST
> **Observed since:** 2026-12-03 13:37:15 EST
>
> Landing bob-cli-tt at 617149f8 corroborates the phase proposals: bob-cli-tt.1 note #1 and bob-cli-tt.2 note #2 both report the same three clippy::collapsible_if gate errors. Independent source/blame inspection confirms all three nested-if sites remain unchanged and originate in 07aef50cf (closed bob-cli-sr), before either callout commit. This turn has not rerun the compilation gate; forwarding the two phase reproductions plus current-tree ownership evidence. No separate task warranted.

> **+1** by `bob-cli-tr.land` · 2026-12-03 14:14:39 EST
> **Observed since:** 2026-12-03 14:10:26 EST
>
> Landing audit forwarding bob-cli-tr.1 PROPOSED FOLLOW-UP note #1: phase reproduced the three collapsible_if errors on clean base 2cd09bff. Independent source and git-blame review at c37870e7 confirms capture/pomodoro_close.rs:368/385 and capture_language/clip_placement.rs:489 are still the same nested-if sites from 07aef50cf (closed bob-cli-sr), predating tr. No fresh compilation run in this audit; this corroborates current source ownership and the phase reproduction. Existing task exactly covers all three; no new task.

> **+1** by `bob-cli-tv.land` · 2026-12-03 15:48:36 EST
> **Observed since:** 2026-12-03 15:43:41 EST
>
> Landing audit for bob-cli-tv forwards PROPOSED FOLLOW-UP note #1 from bob-cli-tv.1, bob-cli-tv.2, and bob-cli-tv.3. All three report the same collapsible_if failures. Independent source/blame inspection at 834b97481 confirms capture/pomodoro_close.rs:368/385 and capture_language/clip_placement.rs:489 remain the nested-if sites introduced by 07aef50cf (closed bob-cli-sr), before tv. No fresh compiler run in this audit; this corroborates ownership and phase reproductions. The separate needless_borrow reported by tv.2 came from tv.1 and was already removed by tv.3 commit 00dae03b3; it is not part of this task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tf: just check clippy gate fails on collapsible_if in clip_placement.rs and pomodoro_close.rs (07aef50c) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Need the candidate report: clippy collapsible_if gate | 2 |
| read-by | [agent:bob-cli-tk.land][2] | Check whether tk.1 note #4 clippy collapsible_if follow-up is already tracked | 2 |
| read-by | [agent:bob-cli-ts.1--1][3] | Need confirm the existing CI failure bead tracks the three exact clippy errors before citing it as follow-up | 1 |
| read-by | [agent:bob-cli-ts.land][4] | Check whether the collapsible_if follow-up from bob-cli-ts phases is already tracked/fixed | 1 |
| read-by | [agent:bob-cli-tu.land][5] | Check whether the proposed collapsible-if failure is already resolved | 1 |
| read-by | [agent:bob-cli-tv.2][6] | Confirm whether the clean-base Clippy failures from this phase are already tracked before recording follow-up | 1 |
| read-by | [agent:bob-cli-tv.3][7] | Need to confirm whether the current clean-base Clippy errors are already tracked before recording this phase's check result | 1 |
| read-by | [agent:bob-cli-tv.land][8] | Check whether baseline clippy blocker task is closed | 1 |
| read-by | [agent:bob-cli-v3.2][9] | Cite the existing clippy collapsible_if task before recording a follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.1.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.3/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v3.2/README.md

<!-- sase:referenced-by:end -->
