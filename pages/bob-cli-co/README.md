# Bead: bob-cli-co — bob ref attach-source: resolve the 47 ambiguous and 35 title-mismatched agent-report backfill skips

[Bead Pages](../README.md) / bob-cli-co

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-cc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-cc.land.md) · **Size:** medium
**Created:** 2026-10-26 14:02:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cc][1] | Epic that shipped bob ref attach-source and ran the first backfill pass (phase bob-cli-cc.6) |
| related | [bead:bob-cli-cy][2] | attach-source backfill gaps; attach-source is the likely repair for this orphan |
| related | [bead:bob-cli-op][3] | attach-source backfill covers historical store gaps; op fixes the forward ingest path that keeps creating new ones |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cc/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cy/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-op/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Finish the `bob ref attach-source` backfill for the 82 agent-report references that the
bob-cli-cc.6 run skipped as `ambiguous` (47) or `title mismatch` (35).

- **Ambiguous (47):** the plan-vs-report stem collision in the sase research sidecar,
  e.g. `sase/repos/plans/202608/X.md` vs `202608/X/X.md`. Today `attach-source` skips
  any stem with two candidates (src/native/ref_library/attach.rs, candidate selection
  returns `Err("ambiguous")`). Proposal: verify every candidate for that stem against
  the library PDF text and attach only when exactly one passes. Keep skipping when zero
  or several pass.
- **Title mismatch (35):** renamed reports. Attach them with explicit
  `bob ref attach-source REF -s FILE` after a human checks the pairing, or add a
  reviewed title-alias rule. Do not loosen the block-match threshold.
- Then dry-run on athena with every research sidecar as `-s`, review the counts, and run
  the write pass in batches (each one revertable commit), as the original phase did.


Proposed by phase bob-cli-cc.6 (note #4) while landing epic bob-cli-cc. The epic's plan
explicitly chose "two candidates for one stem means a skip (ambiguous)". The phase ran
the backfill and passed its gate (235 attached, 67% of compared candidates verified,
gate 60%). These skips are the designed remainder, not a defect in the shipped command,
so smarter disambiguation and a second write pass are new scope beyond the epic.

## Notes

[2026-10-27T13:19:05Z · bob-cli-d2.land] LANDING OVERLAP from bob-cli-d2.3 PROPOSED FOLLOW-UP #2: d2.3 attached these 17 exact hook-time sources in vault commit 85d7924b204eb2e8834d29d4882b6adfd52068a3: bob_colon_command_mode, bob_public_docs_site, capture_similar_tasks_band, daily_note_day_strip, gate_panel_decision_cards, harvest_first_job_application_autofill, linkedin_sase_featured_image, linkedin_sase_role_review, recruiter_outreach_vs_cover_letter, ref_code_block_copy, ref_create_mermaid_figures, ref_create_multi_url_collections, ref_note_annotation_sections, sase_sh_docs_redesign, stranger_alumni_referral_outreach, stripe_hackerrank_assessment_invitation, zero_weight_wait_monitors. This lander independently confirmed all 17 source_markdown pointers via bob ref show on 2026-10-27. Historical membership in the old 47 ambiguous / 35 title-mismatch sets is not established by the phase artifacts, so subtract only confirmed intersections in the co inventory. Existing task retained; no duplicate task, no closure of co. The remaining d2 hook-window 55 low-match refs and one orphan stay in d2 remaining-work scope. Phase evidence: file:explicit:a6b747946294df16b787c942.

[2026-10-27T15:01:27Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land] BATCH-17 LANDER (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6): code side done, write pass still pending, so this task stays open. Phase .2 (69b7d962, attach_disambiguation=verify) verifies every candidate of an ambiguous stem and attaches only when exactly one passes. Explicit REF -s FILE pairs skip only the title check, block-match thresholds are unchanged (12 chars / 85% unit / 80% coverage), and -f json names every candidate verdict. The d2 tale's 4cc0ef7d (now on master) made write-mode JSON pure and repaired verifier false negatives. Phase .2's read-only athena dry run over the four research sidecars, taken before 4cc0ef7d: 38 would attach (36 disambiguated 1-of-N, 2 single), 11 ambiguous 0-of-2, 35 title mismatches needing human-reviewed explicit pairs. Not run in the landing: no Bryan-approved /sase_gate turn existed, and bob-cli-d2's own backfill writes and stop-gate investigation were in flight against the same vault and matcher, so a concurrent write pass would have raced both. Next owner: once bob-cli-d2 lands, rebuild from master, re-run the read-only dry run (bob ref attach-source -d -f json with every research sidecar as -s), subtract references that already carry source_markdown (including d2's 17 in vault 85d7924b2), regenerate the REF :: FILE pairing list for the title mismatches, then run the write pass only as commands of a Bryan-approved /sase_gate in revertable batches.

[2026-11-17T16:12:56Z · 1dh] 2026-11-17 triage: the code side is done, but no attach-source write pass appears in the vault history since 2026-10-27.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-co: bob ref attach-source: resolve the 47 ambiguous and 35 title-mismatched agent-report backfill skips [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.2][1] | Need task scope for attach-source-skips phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][2] | Batch-17 lander: need target task description before closing it | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][3] | Lander: rank successor batch-17 candidates | 1 |
| read-by | [agent:bob-cli-ct.land][4] | Check whether orphan saved-source stores without a ref pointer fall in its scope | 1 |
| read-by | [agent:bob-cli-d2.3][5] | Need cc.6 leftover skips to record overlap with this backfill | 1 |
| read-by | [agent:research.3b.cld][6] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ct.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-d2.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
