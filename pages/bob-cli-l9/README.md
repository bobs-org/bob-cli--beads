# Bead: bob-cli-l9 — Album and record collision tests assume case-sensitive paths and fail on macOS

[Bead Pages](../README.md) / bob-cli-l9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-l3.land` · **Size:** medium
**Created:** 2026-11-12 19:16:43 EST · **Closed:** 2026-11-18 10:52:39 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-l3.1][1] | The phase requested macOS collision verification; its fixture migration is separate from these older filesystem assumptions |
| related | [bead:bob-cli-n6][2] | Same red macos-latest master job; l9 owns the case-insensitive collision nodes, n6 the /var symlink path nodes |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-l3/bob-cli-l3.1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-n6/README.md

<!-- sase:links:end -->

## Description

Found by bob-cli-l3.land while fulfilling bob-cli-l3.1 note #3's requested macOS collision audit. Not caused by l3: blame dates every failing assumption before its b7f74b58 test-only change, to closed album and record epics.

At b7f74b584481453d4e1446d032072cff1405479c, macOS job 131547552217 in https://github.com/bobs-org/bob-cli/actions/runs/43322752069 completed its lib and CLI binaries before the job was cancelled. Four deterministic filesystem-sensitive failures occur while their Linux counterparts pass:

- native::albums::create::tests::stale_plan_notices_a_collision_introduced_after_planning (src/native/albums/create.rs:1085): planting EAT.base correctly invalidates the plan via the missing-file preimage, reporting `eat.base appeared on disk after planning`; the assertion demands `namespace` instead. Added by 0c8df969 / k3.6.1.
- native::albums::registry::tests::stem_noun_and_case_insensitive_folder_collisions_invalidate_all_claims (registry.rs:1189): writes Eat.md and eat.md but the case-insensitive filesystem stores one file; expected two paths, actual [Eat.md]. Added by b6f3b92c / k3.2.1.2.
- albums_create::create_normalizes_mixed_case_stems_and_takes_path_qualified_parents (tests/cli/albums_create.rs:696): asserts !Eat.md.exists() after successfully creating eat.md. Added by aef23542 / k3.6.1.3.
- capture::record::record_exists_fix_uses_a_staged_target_but_not_an_incomplete_or_unsafe_one (tests/cli/capture/record.rs:613): writes ninja_sushi.md and NINJA_SUSHI.md, which alias one record, so the expected ambiguous-collision refusal cannot exist. Added by a729a8fd / ir.7.1.4.

Bounded test-portability repair: assert the actual stored filename through directory enumeration; preserve collision rejection while accepting the correct first failing read-dependency guard; construct case-folded ambiguity in a portable synthetic/overlay fixture or separate real-volume capability-dependent coverage from the always-run core assertions. Do not weaken collision protections, skip whole tests on macOS, or change correct product behavior just to satisfy Linux-only fixture assumptions.

Run focused nodes and just check on Linux; validate the same tree on macOS, using scripts/dev/macos-ci-check via /sase_monitor for the long gate. Other established failures (gcal l2, pipe drain kl, completion g8) are independent. Never run check-full for this task. No duplicate found in same-type and broader task searches, last-week sweep, or active epic causal review. Size medium: four localized assertions/fixtures with one precise cross-platform cause, one coding agent can repair directly.

---

\## CI failure

- **Node:** `native::albums::create::tests::stale_plan_notices_a_collision_introduced_after_planning; native::albums::registry::tests::stem_noun_and_case_insensitive_folder_collisions_invalidate_all_claims; albums_create::create_normalizes_mixed_case_stems_and_takes_path_qualified_parents; capture::record::record_exists_fix_uses_a_staged_target_but_not_an_incomplete_or_unsafe_one`

The exact macOS log failures follow deterministically from case-insensitive filesystem semantics: case-variant paths alias one file and preimage checks fire before namespace guards. Linux passes on the same SHA. Source blame predates l3; these are filesystem-dependent fixture assumptions, not timing assertions.

## Notes

[2026-11-18T15:52:39Z · bob-cli-n7.land] Verified landing source at f0857be8: commit 509d8572 keeps collision refusal, portable snapshot ambiguity, stored-name assertions, and byte/receipt no-overwrite checks. Audited macOS job 134695683540 in run 44273496460 at 509d8572: all seven required collision nodes explicitly pass. Audited current-master Ubuntu job 134910729425 in run 44335332552: all seven still pass after H1-less record integration 2f80442b; post-509 diff leaves their collision logic unchanged. Phase n7.1 notes #2/#3 record prior just check exit 0. Later fmt and macOS timeout blockers remain n7 landing/infrastructure work, not collision defects.

## +1 Evidence

> **+1** by `dz` · 2026-11-14 09:31:08 EST
> **Observed since:** 2026-11-14 07:59:55 EST
>
> Independent repro 2026-11-14 (agent dz): exact-SHA CI https://github.com/bobs-org/bob-cli/actions/runs/43598958555 (snapshot 41ce39f4 = master 575f9e66 + the macOS ptsname_r fix that now lets macOS reach its test step) fails exactly these four on macos-latest and nowhere else: albums::create stale_plan_notices_a_collision_introduced_after_planning ('eat.base appeared on disk after planning'), albums::registry stem_noun_and_case_insensitive_folder_collisions_invalidate_all_claims (left [Eat.md], right [Eat.md, eat.md]), albums_create create_normalizes_mixed_case_stems_and_takes_path_qualified_parents (!Eat.md.exists()), capture::record record_exists_fix_uses_a_staged_target_but_not_an_incomplete_or_unsafe_one (collision.get(rewrite).is_none()). With ptsname_r fixed, these four plus bob-cli-kl and the gcal-ack macOS termios failures (noted on epic bob-cli-l5) are what stands between master and the next release.

> **+1** by `bob-cli-n5.land` · 2026-11-18 01:48:02 EST
> **Observed since:** 2026-11-18 01:23:16 EST
>
> Independent repro by bob-cli-n5.land on 2026-11-18: master CI run https://github.com/bobs-org/bob-cli/actions/runs/44227364061 (SHA 2f14eef5, test (macos-latest) failure, ubuntu green) still fails all four nodes named here (albums::create stale_plan_notices..., albums::registry stem_noun_and_case_insensitive..., albums_create create_normalizes_mixed_case..., capture::record record_exists_fix...), as did 43790156081 (fc3d6eb4). Every completed master run since then is red or cancelled on macOS and no release has shipped since v0.5.0 (2026-11-07). Same case-insensitive-filesystem class, newly failing on macOS since 2026-11-17 commits from closed epic bob-cli-mr: tests/cli/highlights/scan_interleave.rs queued_existing_output_collision_rejects_without_overwrite (intake_collision vs output_collision), queued_queued_output_collision_rejects_without_publication (writes xlib/blogs/clash.pdf and clash.PDF; exit 0 on macOS) and post_recovery_replan_failure_keeps_direct_output. Selected for the T4 backlog epic.

## References

- file:explicit:e7464a79500ce17eac54934f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l9: Album and record collision tests assume case-sensitive paths and fail on macOS [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-n5.land][1] | Need full l9 scope to author the T4 macOS phase | 1 |
| read-by | [agent:bob-cli-n7.land][2] | Confirm source task status for n7 landing verification | 1 |
| read-by | [agent:dz][3] | Confirm duplicate of macOS case-insensitive album/record failures seen while unblocking kx.5 release | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.dz/README.md

<!-- sase:referenced-by:end -->
