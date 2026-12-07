# Bead: bob-cli-s9.19.7 — Finish the MacBook latency landing and close bob-cli-s9

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1k4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1k4.md) · **Assignee:** `bob-cli-s9.19.7.land`
**Created:** 2026-12-05 06:25:32 EST · **Closed:** 2026-12-07 11:30:47 EST
**Plan:** [202612/s9\_closeout.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_closeout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/s9_closeout.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_closeout.md

<!-- sase:links:end -->

## Description

The burst coordinator's freshness lanes stop producing idle Long Tasks and its matched background profile meets the chosen bar, the Track Card, Root Card, shared property-card host, and Branches cabinet stop refreshing on unrelated vault writes, the editor CPU gate passes on athena and apollo and measures the Gaps-section painter, and bob-cli-s9.19.3, bob-cli-s9.19.3.1, bob-cli-s9.19.4, and bob-cli-s9.19.5 are closed so the landing chain can close bob-cli-s9.19 and bob-cli-s9.

## Notes

[2026-12-06T15:42:48Z · bob-cli-ur.land--2] DISCOVERED ISSUE: Independent clean-master confirmation of the editor CPU gate failure already tracked by bob-cli-um (CI Flake). On Bob Plugins master 0a6a69fb, expanded editor CPU workload fails cursor+scroll at 35.22 ms/op against 34.5; the album-field branch also saw 35.73 and 36.26 on its unrelated tree. This phase owns editor CPU gate recalibration, so this reproduction is available for its athena/apollo comparison.

[2026-12-07T13:26:28Z · bob-cli-vg.6.1.land] DISCOVERED ISSUE corroboration from bob-cli-vg.6.1.1 #2 and bob-cli-vg.6.1.3 #3, triaged by their lander: expanded editor cursor+scroll 34.89 phase / 34.55 clean 72a70271 at load 7-15, then 35.56 phase, versus 34.5 budget. Added +1 to existing bob-cli-um. These are relayed phase measurements; active phase bob-cli-s9.19.7.5 owns the exact calibration. No extra task or change to the budget.

[2026-12-07T15:54:47Z · bob-cli-s9.19.7.land] LAND AUDIT + FOLLOW-UP TRIAGE (bob-cli-s9.19.7.land, 2026-12-07).

VERIFIED. I read the epic, its 2 notes, all 5 phases and their notes, plan:202612/s9_closeout.md, and the burst_bar=matched_control decision. All work is in bob-plugins; bob-cli has no epic commits.
- .1 lane-attribution: 2c0b411a.
- .2 freshness-slicing: 5e4ec4ca. 227 slice fragment: bounded slices, generation checks, atomic publish, and freshnessEnsureMemo draining to current.
- .3 burst-acceptance: 087e3cb9 was reverted by b0157f3d. Child epic .7.3.1 added deebb8f4, b1937aff, 1a0ef775, 2c386ec2, and 2e957a1d. RUN 6 passes all 4 matched_control targets (lanes 0; idle count 10 vs control 13, one-sided per gate 9135cb8a; max 116 vs control p95 187; ledger idle CPU -64.9%). s9.19.3 and s9.19.3.1 are closed with corrective notes.
- .4 card-refresh: 0fd09b57.
- .5 editor-gate: cb36bb34.
On master 48c26af1 the focused suites pass 181/181 (card-refresh, freshness-slicing, gap-section and gap-section-memo, burst-refresh, relation-index, obsidian-perf, perf-repeat, freshness-incremental). The editor CPU gate passes 12/12 on athena: cursor+scroll best 25.33 against 54. Epic notes #1 and #2 (34.5 budget failures) are resolved by that recalibration.

REMAINING EPIC WORK (not a task). .4 note #2: the Track Card's apiAlbumSubscribe callback in 249zf4 calls scheduleTrackCardRefresh unconditionally. The album service invalidates on every non-hidden .md write, and the shared host refresh dispatches to every open markdown editor. So unrelated writes still refresh all editors through the Track Card, even with no track page open. That violates the phase spec ('Refresh only when a track page is open in some leaf') and the epic goal; measured Track editor refreshes went 3->2, not 0. s9.19.4 cannot close until this is fixed. It is planned as a tale.

INTEGRATION. The only bob-plugins commits after 0fd09b57 are 041e8f0c, e1cd8c29, 2293a177, and 48c26af1 (ref-reparent). None adds metadata, vault, or editor registrations or freshness callers. 48c26af1 replaces the dead apiBurstRefresh with existing lanes, which is consistent with this epic. Earlier drift (album, Track Card, and Gaps commits) predates the phases that integrated it. bob-cli drift (albums, gaps, project-cancel, ref reparent) touches no burst, card-host, or editor-gate code. Closed bob-cli-um as resolved by cb36bb34.

FOLLOW-UP OUTCOMES (/sase_new_task):
1. .4 #1 and .5 #1, the property-editor write-safety failure: duplicate of bob-cli-vh. Added a +1 with the 0fd09b57 and 2293a177 reproductions.
2. .4 #2, Track Card album refreshes: kept as epic work in the tale. The broader album-service revalidation (bob albums list spawned after every .md write by permanent subscribers) has the same root cause as bob-cli-ri. Added a +1 there.
3. .5 #2, path-gate card-host, catalog, and note-ready-heading providers: created medium feature bob-cli-vp.
4. .5 #3, host-normalized ceilings: created medium feature bob-cli-vq, linked related to vp.
5. Discovered: 48c26af1 left the bob-ledger-tools bundle stale (build:check red). It is caused by active epic bob-cli-vg.6.1, so it is recorded there as a DISCOVERED ISSUE; no task.
Burst follow-ups (s9.19.3 notes #5-9; .7.3.1 proposals) already carry outcomes from the .7.3.1 lander. No --epic-symbol entries; bob-cli has no symvision recipe.

[2026-12-07T15:57:46Z · bob-cli-s9.19.7.land] REMAINING WORK PROPOSED (bob-cli-s9.19.7.land): medium tale sase_plan_s9_track_album_refresh_landing.md. It covers the Track Card album-subscriber gate in 249zf4 (open track leaf plus visible-state key), album report identity kept when bob albums list output is unchanged, tests, deploy, and a real-Obsidian remeasure targeting 0 Track editor refreshes. Its final steps are the closeout: close bob-cli-s9.19.4 and bob-cli-s9.19.5, the epic-symbols check, close this epic, symvision if present, s9_closeout.md status: done, then walk bob-cli-s9.19 and bob-cli-s9 (including triage of s9 notes #12/#13), stopping at the first blocker. No --force. bob-cli-s9.19.4 and .19.5 are left open for the tale: .19.4 is incomplete until the gate lands, and .19.5 depends on .19.4.

[2026-12-07T16:30:47Z · bob-cli-s9.19.7.land] LAND VERIFIED. Land audit note 3 holds: phases .1 (2c0b411a), .2 (5e4ec4ca), .3 (087e3cb9 reverted by b0157f3d; child epic .7.3.1 deebb8f4 b1937aff 1a0ef775 2c386ec2 2e957a1d; RUN 6 matched_control 4/4), .4 (0fd09b57), .5 (cb36bb34); master 48c26af1 focused suites 181/181; editor gate 12/12 athena cursor+scroll best 25.33 vs 54. Track Card album gap from audit fixed by this tale (gate plus identity, tests, real-Obsidian 0/0 both scenarios, artifact file:explicit:5549cb965b66c20f27c96144) and .19.4/.19.5 closed above with evidence. Triage outcomes from audit stand: bob-cli-vh +1, bob-cli-ri +1, new bob-cli-vp and bob-cli-vq, bob-cli-vg.6.1 discovered stale-bundle issue (build:check now green at d48e1db1), bob-cli-um closed as resolved by cb36bb34. No epic-symbol entries. just symvision has no recipe in bob-cli (recorded).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.land.md) | [bob-cli-s9.19.7](bob-cli-s9.19.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@be0a265`](https://github.com/bobs-org/bob-plugins/commit/be0a265130e6e141efe30db324d23a28a161e8eb) | fix(ledger-tools): gate Track Card album refreshes on open leaf and visible key | [bob-cli-s9.19.7](bob-cli-s9.19.7.md) | 2026-12-07 11:35:15 EST |
| bob-cli--plans | [`bob-cli--plans@ffbf8b4`](https://github.com/bobs-org/bob-cli--plans/commit/ffbf8b4781e048244f478d8de83921d7ddd2ffaa) | chore(plans): mark s9 closeout, landing remainder, and latency plans done | [bob-cli-s9.19.7](bob-cli-s9.19.7.md) | 2026-12-07 11:37:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.2][1] | Need parent epic DECISIONS, phase list, and design context for freshness-slicing | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][2] | Read burst_bar decision wording to interpret the count target | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land--2][3] | Read parent epic requirements for the burst acceptance continuation | 1 |
| read-by | [agent:bob-cli-s9.19.7.4][4] | Need parent epic DECISIONS, phases, and card-refresh design | 1 |
| read-by | [agent:bob-cli-us.land][5] | Need the active landing scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md

<!-- sase:referenced-by:end -->
