# Bead: bob-cli-134.1 — Link to tasks from the same capture with ((

[Bead Pages](../README.md) / [bob-cli-134](README.md) / bob-cli-134.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.md) · **Assignee:** `bob-cli-134.1.land`
**Created:** 2026-12-22 12:12:28 EST · **Closed:** 2026-12-23 04:17:25 EST
**Plan:** [202612/draft\_task\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/draft_task_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/draft_task_links.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/draft_task_links.md

<!-- sase:links:end -->

## Description

Typing (( in a capture draft lists the draft's other new tasks first, under In this capture. Picking one inserts an ordinary Obsidian block link that resolves once the draft is captured, and Bob warns in the preview when a later edit breaks such a link.

## Notes

[2026-12-23T08:02:01Z · bob-cli-134.1.land] LAND TRIAGE — reviewed the epic and all 18 child notes. All three phases have implementation commits. No NO COMMIT notes. The reviewer chose decision_record = no and the commits leave memory unchanged.

All ten PROPOSED FOLLOW-UP outcomes are below. Existing CLI issues were reported on 5d634999 and reproduced in isolated vaults at 1870c8747. None is caused by the new link proof.
• bob-cli-134.1.1 #1 → bob-cli-13x (medium). Capture accepts a child bullet that duplicates a new task's ^buy. The picker already refuses the exact-case child collision. General writer enforcement is separate.
• .1 #2 → bob-cli-13y (small). The new project's move passes a bare name to the resolver. With old/home_trip.md present, creating home_trip.md works until the ^call move is added.
• .1 #3 → bob-cli-13z (medium). The %t mask leaks home_trip_xxx into the four relationship pickers and the disabled (( rows. The link itself stays disabled.
• bob-cli-134.1.2 #1 → bob-cli-13t (small). A synthetic unrelated cache marker was copied into both private benchmark roots. This is separate from warming new builds (ww) and sample order (yf).
• bob-cli-134.1.3 #2 → bob-cli-13u (medium). A vault pick still clamps the marker to the caret (real fixture 60..68, cursor 64), leaving the suffix. Draft picks already use the full marker.
• .3 #3 → bob-cli-13v (small). A non-nil cursor_after bypasses native Undo on the old vault branch even at token end. Code and fixture evidence, a hosted reproduction is needed.
• .3 #4 → +1 on bob-cli-qk. Its prior evidence explicitly includes the same late chooser-generation test, including ur.4 and 11y. Relayed one failed parallel run and five isolated and one full pass.
• .3 #6 declined as fixed. bob-cli-13b.2 landed the rate-limit handling and cancellation retry in Mac ce274e64. This predates the final Mac verification.
• .3 #8 → bob-cli-13w (small). The long-title locator floor applies only to ((. Other task picker layouts retain the old priority issue by inspection and need render coverage.
• .3 #9 declined as fixed. CLI 01b2dac20 shortened configuration.md. The project counter gives 6,007 at b1fe36502 and 5,997 now, under the 6,000 cap.

[2026-12-23T08:06:49Z · bob-cli-134.1.land] LAND VERIFICATION — hold open for a single corrective tale. At CLI 1870c8747 I checked 083ec0079 (settled warnings), 453140b9c (draft picker), the code and tests, Mac 300d4f81 (Open requests, exact draft ranges, ranking, splice/Undo, warning display) and the intervening commits on both master branches. GitHub run 51267252707 head 300d4f8118b64ce68422130245204848909f13ce succeeded for both macos and scripts. The landed hosted tests cover warning display and Undo. Phase 3's 668-row headless M1 p95 measures meet the three budgets, with the noted limits on paint and the pre-existing 1,303-row stress miss. No memory change, no epic-symbols, no just symvision recipe.

The recording replay with PLAN configured, an open Pomodoro and mentions on in isolated fixtures passed. Both draft picks came first, including both edits for item 3. Both saved tasks owned their links and had the mention (same-note and cross-note). Changing @sase_bob: to @work: produced exactly one unresolved_block_link suggesting [[work#^bob-beads-dir]], correcting it cleared the warning. Verified integration with TODO confirmation, %c!, %c* expanded to a stored clip and the capped record stem (0fb85eef3 already switched the picker, and a 150-character title preserved a shadowed vault link). The subsequent CLI commit 238b9d85d only documents the GMAIL group. No additional intervening integration required. just check succeeded (d54b2f26268b2b284744601f2eaf4496, 17,589 passed, 6 ignored), just docs-check passed (449 passed, one font-dependency skip).

REMAINING EPIC WORK — the passing suite missed two proof gaps. With > Existing ^buy or - Existing ^BUY in home.md, the draft Buy @home plus See (( offers [[home#^buy]] and saves competing anchors. A wrong-route warning even suggests the ambiguous link. Case variants also collide under moved tasks and let a suggested ID bind an existing dangling link. In See <!-- example (( here -->, %%example (( here%% and $example (( here$ a pick splices an ID even though the link is protected. These violate the plan's unique-address and live-prose requirements. The corrective tale must fix and test both and complete this landing. Parent bob-cli-134 requires its return before closing bob-cli-134.1, then check delegated rollup. Keep the plan wip and defer the done return until fixed.

[2026-12-23T09:17:25Z · bob-cli-134.1.land--code] LANDED — the corrective tale plan:202612/draft_link_proof.md fixed both proof gaps. No memory change (decision_record = no).

FIX
• One shared reading of block links (new src/native/block_links.rs) now serves the unresolved_block_link warning and the (( picker. IDs compare without ASCII case, quoted and list blocks count, fences do not, and an unclosed fence proves nothing.
• Named collisions stay listed with a reason and no action. Unnamed tasks get a free ID (buy-2). This covers vault blocks, other draft tasks, notes below tasks, IDs already named by links, and blocks that a move brings along. The same ID in two notes stays legal.
• A warning suggests a link only when its target is the one block with that ID.
• A pick inside a comment or math is off, checked at the exact insertion. A live caret next to protected text still works, and so does one between two prices.
• dependency-task-facts cache is schema 3 with quoted IDs. used_block_ids and the other pickers are unchanged.

TESTS (working tree on 238b9d85d, before the host commit)
• just check's three gates, run as separate parallel parts: cargo fmt --check, just lint, and every test binary. 17,600 passed, 0 failed, 6 ignored. just docs-check passed (449 passed, 1 font-dependency skip). just check-full was not run, as the plan asks.
• Every repro in the plan was run on the old and new release binaries in isolated vaults. The old binary shows each defect and the new one shows none.

LATENCY, athena, p95 before → after, 40 alternating runs on one tracked scratch vault with private caches. Payload bytes are identical in every lane.
• (( -D -O 42.2 → 45.0 ms. ((plan 39.8 → 43.8. (( with 8 draft tasks 55.4 → 56.9.
• Preview plain 19.3 → 18.1. Resolved link 53.0 → 50.1. Broken link 40.4 → 41.7.
• Nothing regressed over 20%. The Mac was not re-measured. The reference run on 668 open tasks was at most 95, 10 and 22.4 ms.

REPLAY of the recorded example (PLAN configured, mentions on, open Pomodoro, isolated vaults): item 2 took one edit and item 3 took two, both links resolve, and both tasks show the mention. With @work: there is exactly one warning, suggesting [[work#^bob-beads-dir]], and none after that fix. Dry run and capture agree.

INTEGRATION: drift since 1870c8747 is 238b9d85d (docs) plus upstream f52633638, d9e410f80 and b3e11428b. They share only docs/capture.md and src/native.rs with this fix, use none of the changed APIs, and merge cleanly. The merged tree was not tested.

MAC: no Swift change. GitHub Actions run 51267252707 passed the macos and scripts jobs on head 300d4f8118b64ce68422130245204848909f13ce.

EPIC SYMBOLS: none registered. No just symvision recipe.

TRIAGE, all ten outcomes from the lander's note
• Phase 1 notes 1, 2, 3 → bob-cli-13x, bob-cli-13y, bob-cli-13z.
• Phase 2 note 1 → bob-cli-13t.
• Phase 3 notes 2, 3, 8 → bob-cli-13u, bob-cli-13v, bob-cli-13w. Note 4 → +1 on bob-cli-qk.
• Phase 3 notes 6 and 9 declined as fixed by Mac ce274e64 (rate limits) and CLI 01b2dac20 (configuration reference under budget).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-134.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.1.land.md) | [bob-cli-134.1](bob-cli-134.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8a504ca`](https://github.com/bobs-org/bob-cli/commit/8a504cafa8f7f2d5c1a230a9251b6c839afa9345) | fix(capture): offer a draft task link only when it opens that one task | [bob-cli-134.1](bob-cli-134.1.md) | 2026-12-23 04:19:01 EST |
| bob-cli--plans | [`bob-cli--plans@0321303`](https://github.com/bobs-org/bob-cli--plans/commit/032130328e01bf092c690c0d13e037084544a6ea) | docs(plans): mark the draft task links plan done | [bob-cli-134.1](bob-cli-134.1.md) | 2026-12-23 04:19:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-134.1.1][1] | Need the parent epic context | 1 |
| read-by | [agent:bob-cli-134.1.2][2] | Need sibling phase status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.2/README.md

<!-- sase:referenced-by:end -->
