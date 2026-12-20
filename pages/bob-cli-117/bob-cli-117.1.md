# Bead: bob-cli-117.1 — Let \`sase bob claim\` mirror task images as private bead attachments

[Bead Pages](../README.md) / [bob-cli-117](README.md) / bob-cli-117.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p1--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1p1.md) · **Assignee:** `bob-cli-117.1.land`
**Created:** 2026-12-20 08:37:20 EST · **Closed:** 2026-12-20 11:03:49 EST
**Plan:** [202612/claim\_private\_image\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/claim_private_image_mirror.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/claim_private_image_mirror.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/claim_private_image_mirror.md

<!-- sase:links:end -->

## Description

`sase bob claim` on a Bob task that embeds images attaches a bead that carries every image (as private attachments) instead of refusing with `image_refused`.

## Notes

[2026-12-20T15:37:25Z · bob-cli-117.1.land] LANDING AUDIT. I reviewed the approved plan and claim_image_publish = gate, the epic (no earlier notes), all four notes on 117.1.1 and both on 117.1.2. Both phases have done resolutions and implementation commits. No NO COMMIT entries. SASE e786a8d86d shares staging and placement, checks the generic audience and remote private placement, preserves publish refusals and keeps agent callers out of host import. Sase-bob 96e585e wires agent provenance, separates image audience from bead visibility, checks capability and remote contents, and updates the skill and docs. No epic symbols remain. No bob-cli changes since epic creation. SASE stopwatch, TUI and footer changes 60403aa4b1, 8e02ae3825, b5ba2d3ae0 have no image integration. Sase-bob 37ca679 and fbc2003 added block-aware dispatch and tests/docs. Current branches contain the phase commits. I ran 24 passing SASE import tests and 245 passing plugin claim/store/draft/reactions and focused API tests, including real Git PNG upload and marked-host refusal. Preparation only on the original sase:updates-stopwatch under an agent marker gave private image-1.png with its reference on public beads. No live upload or claim.

Remaining epic work reproduced with ClaimHarness on 96e585e. A block selecting private (beads, agents) followed by fresh public beads and a public default visibility lookup attached without public_ok, reporting private. A private crash-after-create reservation retried with public mode and public beads adopted and returned public while Bob received private. The gate reminder also offered later-report.txt added after a text-only claim and was delivered to both .final and .linker in research. These checks used fakes and issued no publish commands. Keep the epic and parent task bob-cli-117 open for the repair tale. The parent requires a done return before epic closure for delegated rollup. The separate dirty-store warning belongs to bob-cli-118.

[2026-12-20T15:38:21Z · bob-cli-117.1.land] FOLLOW-UP TRIAGE. Reviewed every proposal with /sase_new_task, searched CI and all task types, swept the past week and checked all 16 in-progress epic scopes. The older bob-cli-dt and bob-cli-dy covered different symbols. No duplicate or causal active epic found.
• bob-cli-117.1.1 #2 — declined a separate URI-pragmas task. The external SASE checkout lacks the nested plugin clone. With the documented SYMVISION_EXTERNAL_REPO_PATHS pointing at the sase-bob checkout from sase repo open, Symvision resolved BeadBindingError, bind_turn_bead and launch_proc_status. The existing references are valid. Two scans then showed the same eight unrelated ACE stopwatch findings introduced by 60403aa4b1, filed as small CI task bob-cli-11b.
• bob-cli-117.1.1 #3 — filed small CI task bob-cli-119. sase memory init --check --diff confirms only the size-guide and total token counts drift by one after 177b51e7e0.
• bob-cli-117.1.2 #1 — filed small CI task bob-cli-11a for the shared cause of the harvest, preview and scan failures. All three fail in the isolated plugin environment and pass with the research macro provider, or with just the availability probe stubbed true. Baseline witness 0f66a272e2b4383843fdf047fb10a0ce. No changes to production research policy.
Carry these outcomes into the close note after the repair. The image authorization and publication issues in the audit remain epic work.

[2026-12-20T16:03:49Z · bob-cli-117.1.land--code] Finished image-claim privacy repair. sase e786a8d (agent-private import) and sase-bob 96e585e (claim mirror) kept; this repair enforces authorized private scope vs fresh public beads (destination_changed before reserve/upload/adopt, req private vs fresh public refuses, result uses req visibility) and restricts publish offers to the owning worker's mirrored image-1.png (initial note + descriptors, private intact digest only). Verified: 72 claim tests pass (5 new: all-modes refusal, private retry refuses then recovers, text-only later-file silent, image replay ignores unrelated/replaced/published, research only final sees gate; second-image failure asserts no binding; SaseDirectory cache-pollution refuses). 127 claim+store pass. Real private PNG round-trip and marked-host refusal pass. sase tool run check: 1419 passed, 22 failed +7 errors pre-existing (doctor sase_block analyzer warning, entry_points, harvest, launch_gate cmdsub, macro_workflow, contract sase_block, scan mode visibility) matching baseline; research trio is bob-cli-11a, stopwatch lint bob-cli-11b, memory init diff bob-cli-119. Symbols empty. 117.1.1 #2 Symvision path resolved, #3 is bob-cli-119. 117.1.2 #1 is bob-cli-11a. No NO COMMIT entries.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-117.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-117.1.land.md) | [bob-cli-117.1](bob-cli-117.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@81e86b1`](https://github.com/bobs-org/bob-cli--plans/commit/81e86b17727d2f9cca9d27a82eeca109c214bf90) | chore(plans): mark claim\_private\_image\_mirror done | [bob-cli-117.1](bob-cli-117.1.md) | 2026-12-20 11:06:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-117.1.1][1] | Need parent epic scope, notes, and whether earlier work already landed | 1 |
| read-by | [agent:bob-cli-117.1.2][2] | Need parent epic scope, phases, and design | 1 |
| read-by | [agent:research.7d.cdx][3] | Confirm dependency status immediately before snapshotting the independent report | 3 |
| read-by | [agent:research.7d.cld][4] | Research fix-sase-bob: avoid conflicting with bob-cli-117.1 epic | 1 |
| read-by | [agent:research.7d.final][5] | Consolidating fix-sase-bob research; checking conflict status with in-progress claim-image epic | 2 |
| read-by | [agent:research.7d.gem][6] | Inspect bob-cli-117.1 epic bead to avoid conflicts per ^fix-sase-bob | 1 |
| read-by | [agent:research.7d.grk][7] | Parity examples and the epic this fix must not collide with | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.gem/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.grk/README.md

<!-- sase:referenced-by:end -->
