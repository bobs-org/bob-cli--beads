# Bead: bob-cli-109 — Took card: closing a planned task records its past Pomodoro

[Bead Pages](../README.md) / bob-cli-109

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.land`
**Created:** 2026-12-16 15:56:06 EST · **Closed:** 2026-12-18 02:33:33 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/took_card.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:f3f63ebc14ed80190c39d8fe | attached via sase artifact create --bead |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md

<!-- sase:links:end -->

## Description

Closing a task whose Task Link is planned under one of today's untimed Pomodoro placeholders (Obsidian Ctrl+Enter, or `!note:id` + Return in Mac capture) asks "How long did it take?" before anything is written, and one keystroke records a correctly typed, correctly timed past Pomodoro holding only that task's link. The link never again lands in an unrelated closed session, and every other close behaves exactly as it does today.

## Notes

[2026-12-17T11:36:21Z · jh] DISCOVERED ISSUE: During bob-cli-10a report verification on clean 80b66db8, CARGO_PROFILE_DEV_DEBUG=0 cargo build --locked --offline --bin bob fails with E0560 at src/native/capture/task_complete.rs:2696–2697. The caller from a0d333ee (109.2) passes completed and link_statuses separately. TookSettleInput in src/native/capture/took/assemble.rs:107 from 81fe1996 now takes capture: &TookCaptureState. Please integrate the caller with the staged state API. This blocks even unrelated PDF renders from a fresh build.

[2026-12-17T18:33:40Z · bob-cli-109.5.1.3] DISCOVERED ISSUE: On bob-plugins HEAD 2f10bcfe3ced03689ad1c38803a122c510a18220, npm test fails scripts/test-prose-field-roles.cjs. The isolated command node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-prose-field-roles.cjs reproduced the same assertion twice, before and after rebase: plugins/bob-ledger-tools/src/249zc-plugin-took-card-modal.js:260 requires a bob-text role within 3 preceding lines. This file came from Took card phase bob-cli-109.4; it is not in the task-status-cycler diff and is distinct from closed Snooze report bob-cli-qu, which concerned 744-snooze-card-modal.js. Artifact: file:explicit:f3f63ebc14ed80190c39d8fe. Please add the bob-text role and rerun the isolated test plus npm test.

[2026-12-17T20:00:40Z · bob-cli-109.5.1.land] RESOLVED (bob-cli-109.5.1.land): Note #2 (scripts/test-prose-field-roles.cjs at plugins/bob-ledger-tools/src/249zc-plugin-took-card-modal.js:260, also proposed on bob-cli-109.5.1.3 note #1 and bob-cli-109.5.1.5 note #1) was fixed in bob-plugins 92f3a5e8 (bob-cli-109.5.1.5) by adding '// bob-text: literal Took duration token' and verified passing 3/3 on 92f3a5e8.

[2026-12-17T22:48:45Z · bob-cli-10k.land] DISCOVERED ISSUE: Triaged from bob-cli-10k.7 (note #3). native::capture::took::assemble::tests::settled_day_survives_production_reconcile_twice (introduced in 81fe1996 for bob-cli-109.1.1) sets BOB_NOW and BOB_DAY_FILE with --retry-timeout 0 at src/native/capture/took/assemble.rs:1640-1649 without isolating XDG_STATE_HOME, so full-suite cargo test --lib runs can exit 1 with 'another Bob vault maintenance run is already active' against the shared maintenance.lock.

[2026-12-18T03:18:26Z · bob-cli-109.6.1.land] DISCOVERED ISSUE: Confirming bob-cli-109.6 #1 during bob-cli-109.6.1 landing. In a disposable vault using bob b9bcc029 (same Rust as 0523ef49), the SIMPLE_DAY case from Mac Scripts/generate-took-fixtures.sh at 14:53 UTC and capture -T 1 --expect-past-windows 1450-1455 -- "!dev:task" recorded READ and produced an empty 1355 gap bullet after FIX ended at 13:55. The 55-minute bracketed gap returned gap_note: null. src/native/capture/gap_note.rs::gestures_from_items only considers pomodoro_start, pomodoro_close and pomodoro_past. Please cover standalone recorded Took at the outer landing per took_card §8 and keep zero silent. The Mac handles an injected offer using presentGapNoteOffer and must not fabricate one.

[2026-12-18T06:48:34Z · bob-cli-109.land] LAND AUDIT, FOLLOW-UP TRIAGE, AND DECISION RECORDS (bob-cli-109.land, before closeout tale): Verified all 6 closed child phases (bob-cli-109.1..6) and nested child epics (109.1.1, 109.5.1, 109.6.1), all 3 planning NO COMMIT notes (109.1 #1 -> 109.1.1 commits 039b70a9..81fe1996; 109.5 #3 -> 109.5.1 commits bob-cli cf0d0b16 & bob-plugins 101f5e43..e9160232; 109.6 #2 -> 109.6.1 commits bob-mac-capture 98cc6e06..25a0677a), epic notes #1-#5 (note #1 resolved in 8fa4f09c/6b290975; note #2 resolved in bob-plugins 92f3a5e8 per note #3 and re-verified on bob-plugins HEAD 7e6e494b with build:check and 66/66 prose-field-roles/Took tests), cargo test --lib took 41/41 (which also confirmed note #4 writing recovery copies under host ~/.local/state/bob-cli), byte-identical tests/fixtures/took/eligibility.json parity across bob-cli and bob-plugins, and post-start integration across bob-cli (fa73a6ed..0523ef49: recurring tasks 105 share is_recurring_task_line, existing-task tags d2d5da21/a495608b use distinct TaskTag kind, extended-by dc558537 & task-reqs 54415bc0 run unchanged in open-close pipeline, zero stale Ctrl+Shift+P in Took code/docs, docs refresh 0523ef49 preserved Took docs), bob-plugins (33dd1c6d..7e6e494b: task-status-cycler up to date in vault), and bob-mac-capture (HEAD 25a0677a verified green on macOS CI; all 9 Took fixtures are --dry-run so commit-only gap_note.offer breaks zero fixtures). Published the two decision records authorized by accepted memory_took_decisions=yes (sase/memory/decisions/closing-a-planned-task-asks-how-long-it-took.md and took-record-carries-only-closed-task-links.md), ran sase memory init and bob-docs gen, and verified just docs-check (449 passed, 1 skipped, 0 lychee errors, 296 pages). Follow-up triage via /sase_new_task: (1) bob-cli-109.5 #2 & bob-cli-109.6 #1 (standalone -T Gap Note offers in bob-cli) declined as separate task beads because caused by this epic (same as epic note #5) and moved into the closeout tale; (2) bob-cli-109.6 #3 (paired Mac timing exception relayed from 109.6.1.1 #2 and 109.6.1.4 #1, plus 109.3 #1 Mac p95 owed) corroborated existing READY task bead bob-cli-10r (+1) instead of creating a duplicate; (3) grandchild proposals on 109.1.1, 109.5.1, and 109.6.1 were already triaged by their child landers. Proposing closeout tale (tier: tale, size: small) for remaining epic defects: (a) restore Gap Note offers on unplaced -T/--took records per epic note #5 & took_card §§5.4/8 (keeping -T 0, placed -T ~, and --dry-run silent); (b) isolate XDG_STATE_HOME in settled_day_survives_production_reconcile_twice per epic note #4 (src/native/capture/took/assemble.rs:1640-1649); (c) close bob-cli-109 (no parent_bead; epic-symbols clean) and set plan:202612/took_card.md status: done.

[2026-12-18T07:33:33Z · bob-cli-109.land] Land standalone -T Gap Note offers with x= parity (TookJson.tail_recorded, gestures_from_items TailRecorded, 6 CLI tests) plus docs/gap-notes.md and docs/capture.md parity notes; isolate XDG_STATE_HOME/XDG_CONFIG_HOME/XDG_CACHE_HOME+BOB_CONFIG_FILE in settled_day_survives_production_reconcile_twice. Gates: cargo test --lib took (41 pass), cargo test --test cli took (25 pass), just docs-check pass, cargo fmt check pass, cargo clippy pass. No epic-symbols. Prior bob-cli-109.land audit, follow-up triage (bob-cli-10r +1), and published Took decision records carry over.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-109.1](bob-cli-109.1.md) | bob-cli identity-scoped past record engine | ✓ closed | large | 2026-12-16 | 1 | 0 |
| [bob-cli-109.2](bob-cli-109.2.md) | bob capture -T/--took answer flag | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-109.3](bob-cli-109.3.md) | past\_record dry-run offer table | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-109.4](bob-cli-109.4.md) | bob-ledger-tools Took card component | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-109.5](bob-cli-109.5.md) | task-status-cycler Ctrl+Enter integration | ✓ closed | large | 2026-12-16 | 1 | 0 |
| [bob-cli-109.6](bob-cli-109.6.md) | Bob Mac Capture Took step | ✓ closed | large | 2026-12-16 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-109: Took card: closing a planned task records its past Pomodoro [closed]"]
    n1["bob-cli-109.1: bob-cli identity-scoped past record engine [closed]"]
    n2["bob-cli-109.1.1: Record past Pomodoros by task identity in bob-cli [closed]"]
    n3["bob-cli-109.1.1.1: Recognize a single eligible planned task in staged notes [closed]"]
    n4["bob-cli-109.1.1.2: Give one completed identity a separate retirement destination [closed]"]
    n5["bob-cli-109.1.1.3: Share past placement and chronological insertion with the new row [closed]"]
    n6["bob-cli-109.1.1.4: Compose and verify the identity-scoped Took planner [closed]"]
    n7["bob-cli-109.2: bob capture -T/--took answer flag [closed]"]
    n8["bob-cli-109.3: past_record dry-run offer table [closed]"]
    n9["bob-cli-109.4: bob-ledger-tools Took card component [closed]"]
    n10["bob-cli-109.5: task-status-cycler Ctrl+Enter integration [closed]"]
    n11["bob-cli-109.5.1: Wire the Took card into Obsidian Ctrl+Enter [closed]"]
    n12["bob-cli-109.5.1.1: Expose a lossless Today snapshot and mirror Took eligibility [closed]"]
    n13["bob-cli-109.5.1.2: Connect the Took card to a capability-checked capture preview [closed]"]
    n14["bob-cli-109.5.1.3: Settle one closed identity safely and support same-day take-back [closed]"]
    n15["bob-cli-109.5.1.4: Integrate Ctrl+Enter on task rows with walk and successor ordering [closed]"]
    n16["bob-cli-109.5.1.5: Handle selected Task Links and verify the complete gesture [closed]"]
    n17["bob-cli-109.6: Bob Mac Capture Took step [closed]"]
    n18["bob-cli-109.6.1: Ask how long a planned task took in Bob Mac Capture [closed]"]
    n19["bob-cli-109.6.1.1: Decode Took offers and protect the capture arguments [closed]"]
    n20["bob-cli-109.6.1.2: Build the Took card and its keyboard interaction [closed]"]
    n21["bob-cli-109.6.1.3: Preserve Took through every capture choice [closed]"]
    n22["bob-cli-109.6.1.4: Connect the preview and live panel and verify the full close [closed]"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n2 --> n5
    n2 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n10 --> n11
    n11 --> n12
    n11 --> n13
    n11 --> n14
    n11 --> n15
    n11 --> n16
    n0 --> n17
    n17 --> n18
    n18 --> n19
    n18 --> n20
    n18 --> n21
    n18 --> n22
    n1 -.-> n7
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
    n7 -.-> n8
    n8 -.-> n9
    n8 -.-> n17
    n9 -.-> n10
    n12 -.-> n13
    n13 -.-> n14
    n14 -.-> n15
    n15 -.-> n16
    n19 -.-> n20
    n19 -.-> n21
    n20 -.-> n22
    n21 -.-> n22
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.md) | [bob-cli-109.1](bob-cli-109.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-109.1.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.1.md) | [bob-cli-109.1.1.1](bob-cli-109.1.1.1.md) | 3 |
| [bbugyi200.apollo.bob-cli-109.1.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.2.md) | [bob-cli-109.1.1.2](bob-cli-109.1.1.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-109.1.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.3.md) | [bob-cli-109.1.1.3](bob-cli-109.1.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.1.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.1.1.4/README.md) | [bob-cli-109.1.1.4](bob-cli-109.1.1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.1.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.1.1.land/README.md) | [bob-cli-109.1.1](bob-cli-109.1.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-109.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.2.md) | [bob-cli-109.2](bob-cli-109.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.3/README.md) | [bob-cli-109.3](bob-cli-109.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.4/README.md) | [bob-cli-109.4](bob-cli-109.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.md) | [bob-cli-109.5](bob-cli-109.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-109.5.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.1/README.md) | [bob-cli-109.5.1.1](bob-cli-109.5.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.5.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.2/README.md) | [bob-cli-109.5.1.2](bob-cli-109.5.1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.5.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.3/README.md) | [bob-cli-109.5.1.3](bob-cli-109.5.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.5.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.4/README.md) | [bob-cli-109.5.1.4](bob-cli-109.5.1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.5.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.5/README.md) | [bob-cli-109.5.1.5](bob-cli-109.5.1.5.md) | 2 |
| [bbugyi200.apollo.bob-cli-109.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.1.land.md) | [bob-cli-109.5.1](bob-cli-109.5.1.md) | 3 |
| [bbugyi200.apollo.bob-cli-109.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.md) | [bob-cli-109.6](bob-cli-109.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-109.6.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.6.1.1/README.md) | [bob-cli-109.6.1.1](bob-cli-109.6.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-109.6.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.2.md) | [bob-cli-109.6.1.2](bob-cli-109.6.1.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-109.6.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.3.md) | [bob-cli-109.6.1.3](bob-cli-109.6.1.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-109.6.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.4.md) | [bob-cli-109.6.1.4](bob-cli-109.6.1.4.md) | 2 |
| [bbugyi200.apollo.bob-cli-109.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md) | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 5 |
| [bbugyi200.apollo.bob-cli-109.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md) | [bob-cli-109](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`039b70a`](https://github.com/bobs-org/bob-cli/commit/039b70a9cc961ccac761b81f2ddcc406de6c81c9) | feat(capture): add Took task eligibility planner | [bob-cli-109.1.1.1](bob-cli-109.1.1.1.md) | 2026-12-16 16:45:23 EST |
| bob-cli | [`055ff47`](https://github.com/bobs-org/bob-cli/commit/055ff47cc616240001c39c3533f4d335d943db90) | feat(took): give one completed identity a separate retirement destination | [bob-cli-109.1.1.2](bob-cli-109.1.1.2.md) | 2026-12-16 16:55:53 EST |
| bob-cli | [`0d219e4`](https://github.com/bobs-org/bob-cli/commit/0d219e49b6215e559d6a358d3d78aedf09bb2406) | fix(took): preserve identity fixtures during vector setup | [bob-cli-109.1.1.1](bob-cli-109.1.1.1.md) | 2026-12-16 16:59:18 EST |
| bob-cli | [`db7e061`](https://github.com/bobs-org/bob-cli/commit/db7e061e86013323c70c7e0d8b0467f65f471ab4) | feat(capture): share past placement planner, trims, and chronological insert | [bob-cli-109.1.1.3](bob-cli-109.1.1.3.md) | 2026-12-16 17:47:52 EST |
| bob-cli | [`fde437e`](https://github.com/bobs-org/bob-cli/commit/fde437e6f71884d1eb3f79f353c37e8fd610a064) | test(took): correct eligibility vector source line | [bob-cli-109.1.1.1](bob-cli-109.1.1.1.md) | 2026-12-16 18:00:28 EST |
| bob-cli | [`cd7d3a9`](https://github.com/bobs-org/bob-cli/commit/cd7d3a9bb0a38078b8ac72c4217e5388b6423258) | fix(took): repair gate-blocking errors and fail-closed retirement gaps | [bob-cli-109.1.1.2](bob-cli-109.1.1.2.md) | 2026-12-16 20:29:33 EST |
| bob-cli | [`5afc85a`](https://github.com/bobs-org/bob-cli/commit/5afc85ac608f25fd08cf75188879de7d188fc410) | feat(took): compose side-effect-free settle\_took for task completion | [bob-cli-109.1.1.4](bob-cli-109.1.1.4.md) | 2026-12-17 00:11:55 EST |
| bob-cli | [`81fe199`](https://github.com/bobs-org/bob-cli/commit/81fe1996cb816d1a580e5b855f3a8408fdfccf4b) | fix(native): repair took capture and record flows | [bob-cli-109.1.1](bob-cli-109.1.1.md) | 2026-12-17 04:00:11 EST |
| bob-cli--plans | [`bob-cli--plans@a02a161`](https://github.com/bobs-org/bob-cli--plans/commit/a02a161218508d060f2925f447e837b6d83573cc) | chore(plans): mark took\_record\_engine done after epic bob-cli-109.1.1 landed | [bob-cli-109.1.1](bob-cli-109.1.1.md) | 2026-12-17 05:17:26 EST |
| bob-cli | [`a0d333e`](https://github.com/bobs-org/bob-cli/commit/a0d333ee7da7ce632f6d0b13894dd1db7c417e5a) | feat(capture): add -T/--took to record a past Pomodoro on one !note:id close | [bob-cli-109.2](bob-cli-109.2.md) | 2026-12-17 06:13:31 EST |
| bob-cli | [`6b29097`](https://github.com/bobs-org/bob-cli/commit/6b290975028ed385a898778498b9b2692cb880e9) | feat(capture): add past\_record offer for dry-run whole-item closes | [bob-cli-109.3](bob-cli-109.3.md) | 2026-12-17 09:54:25 EST |
| bob-plugins | [`bob-plugins@33dd1c6`](https://github.com/bobs-org/bob-plugins/commit/33dd1c6d9d3227451e2a256122b82e16d5140787) | feat(bob-ledger-tools): add Took card answer API | [bob-cli-109.4](bob-cli-109.4.md) | 2026-12-17 10:43:51 EST |
| bob-mac-capture | [`bob-mac-capture@98cc6e0`](https://github.com/bobs-org/bob-mac-capture/commit/98cc6e061455dc7abaf7ff76c521792c0139d9b2) | feat(capture): decode Took offers and guard -T arguments | [bob-cli-109.6.1.1](bob-cli-109.6.1.1.md) | 2026-12-17 10:50:44 EST |
| bob-plugins | [`bob-plugins@101f5e4`](https://github.com/bobs-org/bob-plugins/commit/101f5e434686f78cc5a2649662e678c765c4f7de) | feat(took): snapshot Today and mirror check\_eligibility in the cycler | [bob-cli-109.5.1.1](bob-cli-109.5.1.1.md) | 2026-12-17 11:25:32 EST |
| bob-mac-capture | [`bob-mac-capture@04bcfa7`](https://github.com/bobs-org/bob-mac-capture/commit/04bcfa73b16bd43697e00bfbcfdf3f33b3a6cab2) | feat(capture): preserve Took answer through every capture choice | [bob-cli-109.6.1.3](bob-cli-109.6.1.3.md) | 2026-12-17 11:27:31 EST |
| bob-plugins | [`bob-plugins@ccff897`](https://github.com/bobs-org/bob-plugins/commit/ccff8977da1e771daac43d8123b8e5ab932ce896) | feat(took): add capability-checked capture preview bridge | [bob-cli-109.5.1.2](bob-cli-109.5.1.2.md) | 2026-12-17 12:07:55 EST |
| bob-plugins | [`bob-plugins@2f10bcf`](https://github.com/bobs-org/bob-plugins/commit/2f10bcfe3ced03689ad1c38803a122c510a18220) | feat(task-status-cycler): settle completed tasks into Took ledger | [bob-cli-109.5.1.3](bob-cli-109.5.1.3.md) | 2026-12-17 13:25:32 EST |
| bob-plugins | [`bob-plugins@4f18f0a`](https://github.com/bobs-org/bob-plugins/commit/4f18f0a7324aaa7c6cc29caa8bc20dcc20eda8c1) | feat(task-status-cycler): route Ctrl+Enter through Took lifecycle | [bob-cli-109.5.1.4](bob-cli-109.5.1.4.md) | 2026-12-17 14:10:14 EST |
| bob-mac-capture | [`bob-mac-capture@db82e77`](https://github.com/bobs-org/bob-mac-capture/commit/db82e77f51d650649d56f4fcc48df2781b7390f9) | feat(capture): add standalone Took card and keyboard interaction | [bob-cli-109.6.1.2](bob-cli-109.6.1.2.md) | 2026-12-17 14:22:35 EST |
| bob-cli | [`cf0d0b1`](https://github.com/bobs-org/bob-cli/commit/cf0d0b16542cc9b159ac9f563c51ba865843dd0d) | fix(capture): track the new Took block when moving child notes | [bob-cli-109.5.1.5](bob-cli-109.5.1.5.md) | 2026-12-17 14:47:01 EST |
| bob-plugins | [`bob-plugins@92f3a5e`](https://github.com/bobs-org/bob-plugins/commit/92f3a5e89284aea32895085533e61003c84fc58e) | feat(task-status-cycler): handle Took on selected Task Links | [bob-cli-109.5.1.5](bob-cli-109.5.1.5.md) | 2026-12-17 14:47:55 EST |
| bob-mac-capture | [`bob-mac-capture@cc180b8`](https://github.com/bobs-org/bob-mac-capture/commit/cc180b8fe3a768c4523fe5738071ff751308d154) | fix(capture): keep Took bound to one preview through routing and refusals | [bob-cli-109.6.1.3](bob-cli-109.6.1.3.md) | 2026-12-17 15:07:22 EST |
| bob-plugins | [`bob-plugins@b44661e`](https://github.com/bobs-org/bob-plugins/commit/b44661ec945db389c91e0107d18701e0e7b8d96f) | fix(task-status-cycler): accept unnamed Took receipts | [bob-cli-109.5.1](bob-cli-109.5.1.md) | 2026-12-17 15:10:42 EST |
| bob-plugins | [`bob-plugins@e916023`](https://github.com/bobs-org/bob-plugins/commit/e91602321613e7e1eea8a2da589e8ef7318ea03e) | fix(task-status-cycler): resolve desktop bob for Took previews and commits | [bob-cli-109.5.1](bob-cli-109.5.1.md) | 2026-12-17 15:27:43 EST |
| bob-cli--plans | [`bob-cli--plans@1ae5a04`](https://github.com/bobs-org/bob-cli--plans/commit/1ae5a0473c37fdc0ea6007ce947bcf87aaa12eab) | docs(plans): mark the Took Ctrl+Enter epic done | [bob-cli-109.5.1](bob-cli-109.5.1.md) | 2026-12-17 15:28:21 EST |
| bob-mac-capture | [`bob-mac-capture@f5d357d`](https://github.com/bobs-org/bob-mac-capture/commit/f5d357d01923d0a5be2584b0a58d3ca343c27d38) | fix(capture): require the same digit to confirm Took warnings | [bob-cli-109.6.1.2](bob-cli-109.6.1.2.md) | 2026-12-17 15:48:50 EST |
| bob-mac-capture | [`bob-mac-capture@17e4914`](https://github.com/bobs-org/bob-mac-capture/commit/17e4914500ba70c7c7308de34f361ede30a2e17e) | feat(mac-capture): connect Took preview to guarded submit | [bob-cli-109.6.1.4](bob-cli-109.6.1.4.md) | 2026-12-17 16:46:56 EST |
| bob-mac-capture | [`bob-mac-capture@b97b543`](https://github.com/bobs-org/bob-mac-capture/commit/b97b543c8e0eb3b101e0471d022457776a9ee93d) | fix(mac-capture): replace Took preview ledger row and add hosted panel tests | [bob-cli-109.6.1.4](bob-cli-109.6.1.4.md) | 2026-12-17 22:06:33 EST |
| bob-mac-capture | [`bob-mac-capture@f8287ad`](https://github.com/bobs-org/bob-mac-capture/commit/f8287adfcfb670b101a9abbbb05fda726e48fa69) | test(capture): sync the Took receipt fixture with Bob’s recorded block role | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-17 22:36:59 EST |
| bob-mac-capture | [`bob-mac-capture@96957a8`](https://github.com/bobs-org/bob-mac-capture/commit/96957a81cf0255dd4213edde08a04e78d990b674) | fix(took): guard multi-close batches, mixed previews, and pre-launch identity | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-17 23:18:06 EST |
| bob-mac-capture | [`bob-mac-capture@40626ad`](https://github.com/bobs-org/bob-mac-capture/commit/40626ad4c8f01a92ba9c9cb179baa1278a0f6b53) | fix(took): repair deferred badge AX, stale check, and hosted tests | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-18 00:05:51 EST |
| bob-mac-capture | [`bob-mac-capture@25a0677`](https://github.com/bobs-org/bob-mac-capture/commit/25a0677aa43c3570ea5ecc62c461650a783828a6) | test(took): check held batch preview and declare fake relation grammar | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-18 00:50:18 EST |
| bob-cli--plans | [`bob-cli--plans@051d12b`](https://github.com/bobs-org/bob-cli--plans/commit/051d12bf9191b9a0731884252362030666e370b9) | docs(plans): mark 202612/mac\_took\_step.md done | [bob-cli-109.6.1](bob-cli-109.6.1.md) | 2026-12-18 01:40:13 EST |
| bob-cli | [`6db87be`](https://github.com/bobs-org/bob-cli/commit/6db87bebdf76fcc3ddec4b11042d2dd6b33549c1) | docs(decisions): publish Took card and identity-scoped record decisions | [bob-cli-109](README.md) | 2026-12-18 01:59:17 EST |
| bob-cli | [`e4fcad5`](https://github.com/bobs-org/bob-cli/commit/e4fcad51d36e2c4e694cd61ab0b10a84efcc799d) | feat(capture): land standalone took gap-note offers with x parity | [bob-cli-109](README.md) | 2026-12-18 02:37:09 EST |
| bob-cli--plans | [`bob-cli--plans@9a1e348`](https://github.com/bobs-org/bob-cli--plans/commit/9a1e34841a3e54fe903ff26c9380d07e2cf58bf6) | docs(plans): mark took\_card plan done | [bob-cli-109](README.md) | 2026-12-18 02:38:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.land][1] | Check whether the Took epic owns the fail-closed override change that bob-cli-104.10 made in structure.rs | 1 |
| read-by | [agent:bob-cli-105.land][2] | Check whether the Took epic's recurring refusal should integrate with the bob-cli-105 recurrence planner | 1 |
| read-by | [agent:bob-cli-109.1.1.land--5][3] | Final check that the outer Took epic remains open | 3 |
| read-by | [agent:bob-cli-109.5.1.3][4] | Compare this task with the reproduced prose-field-roles failure found during Took card verification | 2 |
| read-by | [agent:bob-cli-109.5.1.land--esc_abae2c0b][5] | Confirm outer epic was left open for its land agent | 2 |
| read-by | [agent:bob-cli-109.6.1.land][6] | Check outer scope for missing CLI offer and the measurements | 1 |
| read-by | [agent:bob-cli-109.6.1.land--1][6] | Inspect epic, phase, and known CI issues after macos-ci-check failure | 1 |
| read-by | [agent:bob-cli-109.6.1.land--2][6] | Verify open companion beads before staging macos-ci-check | 2 |
| read-by | [agent:bob-cli-109.6.1.land--4][6] | Audit bob-cli-109.6.1, bob-cli-109.6, outer epic bob-cli-109, and follow-up/blocker beads before closing bob-cli-109.6.1 and bob-cli-109.6 | 3 |
| read-by | [agent:bob-cli-109.land][7] | Need the epic scope, children, and linked plan file | 2 |
| read-by | [agent:jh][8] | Check active responsibility for the TookSettleInput build failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-104.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-105.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.1.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.6.1.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.jh/README.md

<!-- sase:referenced-by:end -->
