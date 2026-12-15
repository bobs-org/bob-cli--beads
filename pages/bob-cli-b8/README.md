# Bead: bob-cli-b8 — bob ref doctor: flag reference id/stem mismatches and duplicate ids, then repair the live vault through bob ref rename

[Bead Pages](../README.md) / bob-cli-b8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md) · **Size:** medium
**Created:** 2026-10-23 17:10:17 EDT · **Closed:** 2026-10-26 08:22:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8o][1] | 8o fixed creation-time ids; this covers existing data and the optional doctor check |
| related | [bead:bob-cli-bx][2] | The doctor proposal uses reference rename to repair identities; preserve the rename interface and behavior |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8o/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bx/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add `bob ref doctor` diagnostics for reference identity, which `decisions:reference-ids-follow-file-stems`
requires: (1) a note whose frontmatter `id` differs from its note stem, and (2) the same id
(case-insensitive) recorded by more than one note anywhere under `ref/`. Each diagnostic should
name the `bob ref rename` repair. Then repair the live vault through `bob ref rename`
(never by hand-editing ids). A read-only scan on 2026-10-23 found 437 notes with ids, 1
duplicate id, and 3 stem mismatches:

- `ref/papers/BryanBugyi_CV_extended_v2.md` records id `BryanBugyi_CV_extended`, which
  duplicates `ref/papers/BryanBugyi_CV_extended.md` (rename previously refused `not_in_sync`).
- `ref/papers/harness_engineering.md` records id `harness_engineering_2`. The id is
  correctly suffixed because `ref/blogs/harness_engineering.md` owns the base, so the stem
  should become `harness_engineering_2`.
- `ref/chat/obsidian_sync_footprint_audit_bob-cli-1l.md` records id
  `obsidian_sync_footprint_audit_bob-cli-1l.1_20260827`.

bob-cli-an.6.5 (commit 9885bde1) fixed creation, so new references always record their
stem and default creation reserves ids across all of `ref/`. Existing data was deliberately
left to `bob ref rename`. bob-cli-8o's 2026-10-17 note listed this doctor check as optional
remaining scope.


Epic bob-cli-an.6's ref-id-allocation phase owned only creation-time allocation, and its plan
said "Do not re-key existing references; bob ref rename owns repairs." A doctor diagnostic is a
discretionary feature that the phase contract did not authorize, and the live repairs mutate
the vault. Both need their own reviewed task.

## Notes

[2026-10-25T15:01:49Z · bob-cli-an.6.6.6.5.6.5.5.6.6.land] BATCH-10 LANDER (bob-cli-an.6.6.6.5.6.5.5.6.6.land). Done and verified: the doctor half. 89945148 makes the ref index emit id_stem_mismatch and duplicate_ref_id, and bob ref doctor prints a 'reference ids' warn row naming the bob ref rename repair (docs/highlights-ref-sync.md). The lander's ba523746 folds duplicate ids ASCII-only, matching the docs and resolve.rs, and makes the repair test pandoc-free after CI run 40202985199 failed it on ubuntu and macOS ('pandoc command not found'). just check is green. NOT done: the live-vault repair of the 1 duplicate id (BryanBugyi_CV_extended x2) and the 3 stem mismatches (ref/papers/harness_engineering.md, ref/chat/obsidian_sync_footprint_audit_bob-cli-1l.md, ref/papers/BryanBugyi_CV_extended_v2.md), which phase .3 re-confirmed read-only. The batch-10 working rules forbid live vault edits for phase workers and the lander, and a gate turn would end the lander's turn before its mandatory batch-11 proposal. So b8 stays open and is assigned to batch 11, whose b8 phase must run the repairs only through a Bryan-approved /sase_gate turn and close b8 as canceled with the decision recorded if he declines. Note the earlier not_in_sync refusal for the CV_extended_v2 rename.

[2026-10-25T15:26:29Z · bob-cli-an.6.6.6.5.6.5.5.6.6.land] Batch-10 lander update after 41cd3748: the doctor now accepts the decision-allowed duplicate-avoiding suffix, so ref/papers/harness_engineering.md (id harness_engineering_2, base id owned by ref/blogs/harness_engineering.md) is no longer a mismatch. Renaming its stem to harness_engineering_2 is optional tidying, not a required repair. A read-only live bob ref list at vault 74d714e3 shows the required repairs: (1) ref/papers/BryanBugyi_CV_extended_v2.md records duplicate id BryanBugyi_CV_extended (also an id/stem mismatch); a same-stem rename should re-key it to BryanBugyi_CV_extended_v2 and clear both diagnostics; the earlier not_in_sync refusal must be rechecked with a dry run. (2) ref/chat/obsidian_sync_footprint_audit_bob-cli-1l.md records id obsidian_sync_footprint_audit_bob-cli-1l.1_20260827.

[2026-10-26T12:22:35Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.land] Done. The doctor half shipped in batch 10 (89945148, ba523746, 41cd3748). Batch 11 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.1 did the live repair only through Bryan's approved gate turn custom/custom-ref-id-repair-20261026-f126bb62 (answered via TUI at 2026-10-26T11:40:28Z, option 'repair', 1/1 commands completed, status=repaired). Two earlier gates never wrote anything: the first refused its installed-bob fallback, and the second failed with an Exec format error before launching. The gate ran the dry-run-proven sequences with the sha256-pinned binary bob-5384319e25cd. Vault commits: db7bd81a (bob ref rename: BryanBugyi_CV_extended_v2, id BryanBugyi_CV_extended -> BryanBugyi_CV_extended_v2) and c5b186b1 (bob ref rename: obsidian_sync_footprint_audit_bob-cli-1l, id ...-1l.1_20260827 -> ...-1l). ref/papers/harness_engineering.md (id harness_engineering_2) needs no repair: decisions:reference-ids-follow-file-stems allows the duplicate-avoiding _N suffix, so its optional stem tidy was dropped from the gate. Lander re-verified read-only on 2026-10-26 with bob built from master 4ee76d11: 'bob ref doctor' prints 'reference ids: ok (454 notes with ids, all match stems)', and 'bob ref list -f json -A -R all' returns 1134/1134 rows, truncated=false, duplicate_ref_id=0, id_stem_mismatch=0.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b8: bob ref doctor: flag reference id/stem mismatches and duplicate ids, then repair the live vault through bob ref rename [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.3][1] | Need ref doctor task history and decision context | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][2] | Confirm close status | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][3] | Need target task scope and status for epic landing | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][4] | Rank batch-9 successor candidates: content-loss and identity-repair scope | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.land][5] | Batch 6 successor planning by bob-cli-an.6.6.6.5 lander: rank candidate | 1 |
| read-by | [agent:bob-cli-an.6.6.land][6] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md

<!-- sase:referenced-by:end -->
