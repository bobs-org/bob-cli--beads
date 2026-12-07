# Bead: bob-cli-s9.19.7.3 — Remove the coordinator-caused Long Task excess and close bob-cli-s9.19.3

[Bead Pages](../README.md) / [bob-cli-s9.19.7](bob-cli-s9.19.7.md) / bob-cli-s9.19.7.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1k4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1k4.md) · **Assignee:** `bob-cli-s9.19.7.3` · **Size:** medium
**Created:** 2026-12-05 06:25:32 EST · **Closed:** 2026-12-07 08:04:34 EST
**Plan:** [202612/s9\_closeout.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_closeout.md)

## Description

burst-acceptance: in bob-plugins, use paired attributed diagnostics to find and fix the remaining coordinator-caused idle Long Tasks, run the matched 5+5 lane-traced background profile and gesture check, register sanitized reports, then close bob-cli-s9.19.3.1 and bob-cli-s9.19.3 under the burst_bar decision.

## Notes

[2026-12-05T17:00:41Z · bob-cli-s9.19.7.3--9] BURST-ACCEPTANCE CLOSEOUT — 2026-12-05

Matched 5+5 background acceptance (monitor d6n1hrazc0r5) and all-enabled gesture recheck (monitor 2c7279q253vx) are registered as sanitized reports on bob-cli-s9.19.3. Shared matched input: fixture date 2026-12-03, frozen/input SHA-256 0ce141ae202d2c9eaf85a78194a237cdb4dc27870eb75d2c52977202481995df, 7,933 files / 57,929,004 bytes; Bob 0.6.0, Obsidian 1.15.1, and 19 enabled/loaded plugins on both sides. The candidate's five lane traces are active and complete: 0 dropped runs, 0 coordinator replacements, laneLongTaskCount 0 in every sample. The coordinator-missing control has no lane trace by design.

Matched targets (all from this comparison):
- PASS lane Long Tasks: candidate median 0 (target 0).
- PASS overall Long Task count: candidate median 10 vs control median 9 (within 2).
- PASS Long Task maximum: candidate median 392 ms vs control p95 415 ms.
- FAIL bob-ledger-tools idle CPU: candidate median 27,154.040 ms vs control median 26,924.671 ms, a 0.85% increase; required reduction is at least 30% (candidate <=18,847.270 ms).
Result: 3/4; leave this phase IN_PROGRESS. Do not close bob-cli-s9.19.7 or an ancestor.

Gesture comparison: the new all-enabled run completed with 19 enabled and loaded plugins. It reports open_today 558.70 ms, walk 2,388.10 ms / 3 Long Tasks, close_task 2,186.40 ms / 8, dependency_edit 2,411.00 ms / 19, type 25.10 ms / 0, switch_note 327.60 ms / 2, save 54.50 ms / 2. Walk's 3 Long Tasks remain below the 30-task limit in bob-cli-s9.19.3 note #4, so this run adds no walk follow-up. Note #4's earlier one-run result was walk 3,128.50 / 4 and close_task 2,536.90 / 7 on source 90187e52 and input 2fe6ca82. The referenced s9.18 matrix (file:explicit:9461c779fdc904873f2f2a4b) reports final walk median 1,755.85 ms / 42 Long Tasks, p95 8,036.70 ms, and close_task median 2,148.05 ms / 25. Current timings are one sample on a different fixture/source revision; treat these as context, not a matched timing claim.

Bundle reconciliation: matched candidate source 7ee9308e480613c2aa293c4cecbc7c4b51eb7f15 used bob-ledger-tools main.js SHA-256 1a89bd991a96ec2208a99934839876a21d7d68226f6a2067923e4c3081ff1743, manifest e69608426ea546f4600e1847eef48ab4d22a3d6dd44ffef91e218ccdd681fc11, styles 961ae1c1fb92a2b4725d84670a03a0afff5b77d002baae1b36d65967ebf56340. Current checkout HEAD b10297f7c8699fac19339c640aaee3e65a7e596a includes the later Outline-section/jump-row change; current and deployed bundle hashes match exactly: main 711d374f545f2879d0bdc7fc0b03f19aecddceedf71dec2f2eaeb7a037e619c3, manifest e69608426ea546f4600e1847eef48ab4d22a3d6dd44ffef91e218ccdd681fc11, styles 3763bc6937afc0ef94841e5115e121dbfcbdb5e0b8ee58bcf35b1fa22604d61b. Therefore the gesture recheck used current/deployed b10297f, not the matched candidate 7ee9308/1a89bd bundle. No source edits, build, test, or sync were made.

Follow-up triage (no beads created, per instruction): the five candidate idle Long Task counts are 2,3,3,3,2 (median 3) and all are unattributed to a lane; control is 2,2,2,3,3 (median 3). Lane slicing removed candidate lane Long Tasks, but the sanitized matched report cannot split the remaining idle tasks by subsystem. Keep the attribution gap from note #9 unresolved for the land review. Existing independent follow-ups bob-cli-uh [READY] (live basename-index rebuild; note #5) and bob-cli-ui [READY] (tree-parent resolution; note #6) remain distinct and are not duplicates to recreate. The relationIndexApplyFile and bankSpawnFetch proposals (notes #7-8) remain unverified per-subsystem from these sanitized samples; carry them to the parent/land triage rather than filing new beads. No new gesture task is indicated by the walk threshold.

All 27 sanitized report artifacts are attached to bob-cli-s9.19.3; the ten individual sample JSON snapshots are separately addressable. Corrected preliminary snapshots come only from corrected-reports, share the frozen fingerprint and 19/19 plugin count, and are supporting evidence only. No frozen snapshot or zero-plugin report was registered.

Matched comparison / aggregate reports:
- file:explicit:7d6a6bc572d5cac57b6c75d5
- file:explicit:c61790aa2f4e3e9dd8ab228b
- file:explicit:8117a0487f9d86f0e338ddb2
- file:explicit:06274b661c9dccafaa09624d
- file:explicit:a2eb8859e0d66bfcbb17e4bb
- file:explicit:5931ab528717bc398cffa304

Individual matched samples, control runs 1-5 then candidate runs 1-5:
- file:explicit:6732a17da9918c11f21eb8f8
- file:explicit:1065cdbc5de19dee67d4f1e0
- file:explicit:406387da1e67a4a268e6ad84
- file:explicit:6626bd061a18f40ce29ee9bd
- file:explicit:06348ed915c5d21e33640fdf
- file:explicit:31ef8423f442dcf078be26a9
- file:explicit:3b638c1fd1bf220b85e1366e
- file:explicit:72cd4f1b34f1a3e7dc8aa2f0
- file:explicit:769eaad7985b7250cd05fc85
- file:explicit:1562440cfdb1fb61b4611646

Gesture reports:
- file:explicit:d834b8cb24298cfba89fee17
- file:explicit:35902869913857156e413885

Corrected preliminary reports and summary:
- file:explicit:848e14fdcd6ee712f1e4ecd8
- file:explicit:6545671bf0196984203630df
- file:explicit:401e9c3e5ab468bb22224d16
- file:explicit:38572b3e71297a01f7e37068
- file:explicit:8454d753aa0b90b19e5c134a
- file:explicit:ae01becd63ad3224f1df1d6b
- file:explicit:fb2123e43ba053bef946a19d
- file:explicit:37270fc30d261e96db5bfb9e
- file:explicit:baf9c05669218cef2231564d

[2026-12-05T17:20:55Z · bob-cli-s9.19.7.3] DIAGNOSIS + HANDOFF (run --10): The only failing target, idleCpu:bob-ledger-tools (+0.85%), was caused by this phase's own bob-plugins 087e3cb9, which stopped metadata events from starting a burst. In the matched 5+5 at 7ee9308e (file:explicit:c61790aa2f4e3e9dd8ab228b) the relation-index-publish lane alone took a median 24,700 ms. Without a burst, each cold-index task republishes the whole relation index; with activation allowed, the same lane took 88.9 ms (bob-cli-s9.19.3 note #4), and bob-cli-s9.19.7.2 measured CPU 34.8% below control. The activation-on "excess" that prompted 087e3cb9 looks like a cut-off index tail, not new work. In the corrected 2+2 (file:explicit:baf9c05669218cef2231564d), every control idle Long Task (dataview/obsidian) starts at 67.2-69.4 s of the 70 s window. The candidate's matching ~120 ms dataview task starts at ~40 s, with a post-index cluster at ~49-51 s and ~60 s. So faster indexing pulls into the window the tail that the control only reaches after 70 s. In a 70 s window the count and CPU targets conflict. This is two samples with no index-completion marker. Remaining work is more than one agent: profiler index milestones plus a longer matched window, restoring cold-index activation, then the matched 5+5 and closeout. Proposed child epic plan sase_plan_burst_index_tail_acceptance.md, with reviewer decision idle_window (default index_complete). No source edits this run.

[2026-12-06T17:41:06Z · bob-cli-s9.19.7.3.1.land] LANDING BLOCKER from child bob-cli-s9.19.7.3.1: the 5+5 numerical targets pass, but the raw comparison has five null Dataview readiness timestamps that cannot distinguish ready-before-window from never-ready (confirmed with the actual instrumentation scripts). The claimed complete-index settle margin is therefore unproven in those samples. Also the actual candidate crashes the gesture check; the successful run was a Gaps-only probe, with the underlying defect now bob-cli-uy. The child lander has triaged all five proposals (full outcome note on .7.3.1) and validated a medium tale, sase_plan_burst_acceptance_proof.md, to add explicit readiness proof, repair ghost decoration ownership, collect final candidate matched/gesture evidence, and perform the child epic and this parent phase closeout itself. This phase remains open; do not close the containing .7 epic from this child landing. Existing implementation and 181 focused tests pass, as does plugin validate; no force-close is warranted.

[2026-12-07T13:04:51Z · bob-cli-s9.19.7.3.1.land] CLOSEOUT (bob-cli-s9.19.7.3.1 land, 2026-12-07). Closing child epic bob-cli-s9.19.7.3.1 auto-closed this phase, so this note is the required close note. Phase scope verified complete under burst_bar = matched_control, with Bryan's one-sided count from gate 9135cb8a. Remediation: the coordinator-caused CPU miss in note #2 came from 087e3cb9's activation gating. b0157f3d reverted it, so cold-index metadata starts bursts again. Epic commits deebb8f4/b1937aff/1a0ef775 added index milestones and a pre/post-index split under the index_complete 300 s window. 2c386ec2 added explicit readiness proof and moved Gaps ghost rows to a StateField. New matched report, RUN 6: candidate 8ec424f1 vs a coordinator-off control. 10/10 samples are complete-index eligible: metadata ready in-window in all 10; Dataview ready in-window in 9, before-window in 1; settle >=117 s; 19/19 plugins. Targets: lane median 0; idle count 10 vs control 13 (one-sided <=15); idle max 116 vs control p95 187; ledger idle CPU -64.9%. All PASS. Reports file:explicit:ebc6a677703fea0f093f8b29 and file:explicit:e83e6840666ef9c94f597e87, plus the control and candidate sample reports. Actual-candidate gesture: walk 129.4 ms / 0 Long Tasks, no RangeError (file:explicit:277f29ddac084f9a868ccbc2). Earlier closes verified: bob-cli-s9.19.3.1 and bob-cli-s9.19.3 are CLOSED and carry corrective-evidence notes that supersede the 12-06 readiness-ambiguous report. bob-cli-uy is closed with real-Obsidian Gaps ghost proof. Full verification and follow-up triage: see the bob-cli-s9.19.7.3.1 close note. Containing epic bob-cli-s9.19.7 is left to its land agent; blocked sibling .7.4 can proceed.

## Dependencies

- **Depends on:** [bob-cli-s9.19.7.2](bob-cli-s9.19.7.2.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-s9.19.7.4](bob-cli-s9.19.7.4.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) | [bob-cli-s9.19.7.3](bob-cli-s9.19.7.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@087e3cb`](https://github.com/bobs-org/bob-plugins/commit/087e3cb95a72b66e6526730d76a783b595df671b) | fix(bob-ledger-tools): ignore cold-index metadata when activating refresh bursts | [bob-cli-s9.19.7.3](bob-cli-s9.19.7.3.md) | 2026-12-05 09:00:35 EST |
| bob-plugins | [`bob-plugins@7ee9308`](https://github.com/bobs-org/bob-plugins/commit/7ee9308e480613c2aa293c4cecbc7c4b51eb7f15) | build(bob-ledger-tools): sync burst activation bundle | [bob-cli-s9.19.7.3](bob-cli-s9.19.7.3.md) | 2026-12-05 09:19:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3--4][1] | Check the assigned acceptance phase scope, prior evidence, and closure prerequisites | 2 |
| read-by | [agent:bob-cli-s9.19.7.3--6][1] | Read complete phase notes with acceptance status and required triage | 3 |
| read-by | [agent:bob-cli-s9.19.7.3.1.3--2][2] | matched-closeout: need note #1 gesture/background baseline for comparison | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][3] | Confirm parent phase closed after epic landing | 2 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land--2][4] | Read burst acceptance phase decisions and prior notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.land.md

<!-- sase:referenced-by:end -->
