# Bead: bob-cli-z1 — Requirements carry their birth minute only when it is news

[Bead Pages](../README.md) / bob-cli-z1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.land`
**Created:** 2026-12-15 13:16:30 EST · **Closed:** 2026-12-15 22:29:15 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/req_birth_minutes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md

<!-- sase:links:end -->

## Description

A requirement added to a task after the task's own creation session stores one trailing `[created_at:: YYYY-MM-DDTHH:MM]` and renders in Obsidian as a quiet `◇ foobar + 12:24` date mark, a sibling of the task's own `+ 12:12`. Requirements born with their task stay plain. Every writer, reader, row key, and JSON surface stays consistent, so the field never leaks into titles, keys, or Mac text.

## Notes

[2026-12-16T02:51:14Z · bob-cli-z1.land] LAND TRIAGE (bob-cli-z1.land) of every PROPOSED FOLLOW-UP:
- queued_names flaky test (z1.1, z1.2, z1.3, z1.5, z1.7). Caused by active epic bob-cli-z0 (added in z0.3 5b33adc46), not z1. Recorded as a DISCOVERED ISSUE corroboration on bob-cli-z0 with this lander's own fail on b425618d and an isolated pass; no task.
- september_shaped_vault_finishes_fast flake (z1.3 #4): +1 on bob-cli-gz.
- test-editor-update-cpu-performance.cjs load failures (z1.6 #1): +1 on bob-cli-w5. Same file and synthetic-budget node; the expanded typing miss is noted there.
- api.taskLinks typed-keystrokes p95 flake (z1.4 #1): new bob-cli-z7 (flake, small).
- Mac Capture req birth badge (z1.3 #2, z1.7 #2.1, plan OQ7): new bob-cli-z8 (feature, medium), related to bob-cli-yt.
- Nearest-ancestor note gate under stamped reqs (z1.7 #2.3, plan OQ6): new bob-cli-z9 (feature, medium).
- bench_capture req lanes (z1.5 #2): new bob-cli-za (feature, small), related to bob-cli-yf and bob-cli-ww.
- Plugin docs budgets (z1.4 #3, z1.7 #3): +1 on bob-cli-rs for bob-navigation-hotkeys.md (5998/6000). New bob-cli-zb (feature, small) for bob-ledger-tools.md 6000/6000, task-status-cycler.md 5973, and develop/plugin-apis.md 8303/8000.
- DECLINED, echo-suppression toggle (z1.7 #2.2): the reviewer chose echo_suppression = no, and decisions:requirements-carry-their-birth-minute lists 'Bryan finds the marks noisy' as the reopen trigger. There is no such evidence yet, so a task now would be a wish list.
- DECLINED, revisit recurring owners (z1.7 #2.4): the same decision record lists 'reqs under recurring owners need minutes' as a reopen trigger. Nothing yet shows they do.
- DECLINED, insert-session witness for raw-typed reqs (z1.6 #3, plan follow-up): the same record lists it as a reopen trigger, with raw-typed reqs as an accepted cost and no evidence yet that they need minutes. The session ending only on cycler commands, blur, leaf switch, leaving the block, or the 2-minute idle cap is within the plan's design.
- DECLINED, non-Vim '- [' assist stamping (z1.6 #2): the task-status-cycler o/O and assist flows are Vim-mode gestures. Non-Vim typing staying plain is the plan's R3 rule (no witness, no field), not a defect.
- NOT A LEAK, raw [created_at::] in Mac preview block lines (z1.5 #3): block-line text is verbatim by design, and task-line companions show raw there too. The plan keeps capture dry-run bytes raw; bob-cli-z8 covers the badge.
- EPIC-CAUSED, stale Live Preview req mark (z1.4 #2): confirmed in bob-ledger-tools. updateTaskMarkDecorations re-plans only changed lines, so an edit to the owner or an ancestor line leaves a req line's mark (tooltip lead, or the mark itself when the line stops or starts being a req) stale until that line rebuilds. Planned as remaining epic work.
INTEGRATION: open task bob-cli-yj (split_stale_ref on a note-stamped req) duplicated z1.1's fix, so it is closed as superseded. None of the 13 non-epic bob-cli commits since 93f8d2b0 (%o:<tag> capture, snapshots, agents writer refusals, writer pin and intent digest) adds a req writer or req text surface. intent_digest hashing whole block bytes matches how task companions are treated. No non-epic bob-plugins commits landed since f898107a.

[2026-12-16T03:29:15Z · bob-cli-z1.land] Verified all 7 phases against notes, DECISIONS (storage_key=created_at, two_minutes idle cap, no echo suppression, carry stubs keep the field, memory edits limited to decisions + glossary:task-requirement), and commits (bob-cli 93f8d2b0 f503e0b7 1ca8a2f5 2e0f6277 3fe83329 b425618d; bob-plugins dc823b07 0e453ee7 4d3394bd b1150904). Lander just check on b425618d: everything green except the z0-owned queued_names flake (passes alone). Integration: closed bob-cli-yj as superseded by z1.1; no other post-start commit needed changes. Follow-ups triaged per the LAND TRIAGE note. Remaining epic-caused defect fixed (plan:202612/req_mark_owner_edits_and_z1_landing.md): Live Preview req marks now refresh on owner/ancestor edits. The shared bounded updater (265b) gained an optional `extraDirtyLines` hook, called only on non-full doc changes. The date-mark provider passes `dateMarkReqStampedLineNumbers` (136c), which returns visible lines that pass REQ_INSTANTS_PRECHECK_RE and have reqBirth(text).minute !== null. Other providers are unchanged, and a plain note still never builds the forest. The bob-plugins commit (base b1150904) and the bob-cli docs/date-marks.md sentence are committed by the host at the end of this land turn; their SHAs were not yet known when this note was written. Tests: bob-plugins npm run build + build:check ok; scripts/test-ledger-tools-date-marks-reqs.cjs 27/27, including 7 new incremental tests (owner minute edit relabels the lead 12m -> 4m, owner losing #task drops the mark, parent gaining #task adds it, plain note re-plans only changed lines with 0 forest builds, dirty set unchanged without the hook, hook skipped on selection/viewport/full updates); the 3 stale-case tests fail with the wiring removed. npm run test:unit 12546 pass / 0 fail; npm run test:perf 48/48, including test-editor-update-cpu-performance; bundle-budget test green (no re-baseline); npm run docs:check passed; bob-cli just docs-check passed; bob plugins sync deployed bob-ledger-tools (vault main.js matches the build). No --epic-symbol entries for bob-cli-z1.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-z1.1](bob-cli-z1.1.md) | One semantic key text for req rows | ✓ closed | small | 2026-12-15 | 1 | 2 |
| [bob-cli-z1.2](bob-cli-z1.2.md) | Req-mode resolver, gate, vectors, and docs | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.3](bob-cli-z1.3.md) | Clean every Rust reader and add additive JSON | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.4](bob-cli-z1.4.md) | The Obsidian renderer | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.5](bob-cli-z1.5.md) | Rust writers for capture and merge | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.6](bob-cli-z1.6.md) | o/O scaffold and dash-bracket assist | ✓ closed | medium | 2026-12-15 | 1 | 2 |
| [bob-cli-z1.7](bob-cli-z1.7.md) | Ctrl+\] translation and promotion strip | ✓ closed | small | 2026-12-15 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z1: Requirements carry their birth minute only when it is news [closed]"]
    n1["bob-cli-z1.1: One semantic key text for req rows [closed]"]
    n2["bob-cli-z1.2: Req-mode resolver, gate, vectors, and docs [closed]"]
    n3["bob-cli-z1.3: Clean every Rust reader and add additive JSON [closed]"]
    n4["bob-cli-z1.4: The Obsidian renderer [closed]"]
    n5["bob-cli-z1.5: Rust writers for capture and merge [closed]"]
    n6["bob-cli-z1.6: o/O scaffold and dash-bracket assist [closed]"]
    n7["bob-cli-z1.7: Ctrl+] translation and promotion strip [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n5
    n4 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.1/README.md) | [bob-cli-z1.1](bob-cli-z1.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-z1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.2/README.md) | [bob-cli-z1.2](bob-cli-z1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md) | [bob-cli-z1.3](bob-cli-z1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.4/README.md) | [bob-cli-z1.4](bob-cli-z1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md) | [bob-cli-z1.5](bob-cli-z1.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md) | [bob-cli-z1.6](bob-cli-z1.6.md) | 2 |
| [bbugyi200.apollo.bob-cli-z1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md) | [bob-cli-z1.7](bob-cli-z1.7.md) | 2 |
| [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-z1.land.md) | [bob-cli-z1](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`93f8d2b`](https://github.com/bobs-org/bob-cli/commit/93f8d2b090915265e12a23bcaba46f40ec5507a8) | fix(reqs): key req rows by one semantic text so close card and carry agree | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:23 EST |
| bob-plugins | [`bob-plugins@dc823b0`](https://github.com/bobs-org/bob-plugins/commit/dc823b072ebb0170c3c1b9732815d6659f263f82) | fix(reqs): key req rows by one semantic text in every twin | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:59 EST |
| bob-cli | [`f503e0b`](https://github.com/bobs-org/bob-cli/commit/f503e0b7d78c1a956c5604817d41c3127e1ec6f7) | feat(reqs): add the req birth-minute resolver, placer, gate, and shared vectors | [bob-cli-z1.2](bob-cli-z1.2.md) | 2026-12-15 15:33:54 EST |
| bob-plugins | [`bob-plugins@0e453ee`](https://github.com/bobs-org/bob-plugins/commit/0e453ee738465bc9f1f90f42bcca62388ad4c616) | feat(reqs): render the req birth-minute date mark and twin its resolver in every plugin | [bob-cli-z1.4](bob-cli-z1.4.md) | 2026-12-15 16:14:27 EST |
| bob-cli | [`1ca8a2f`](https://github.com/bobs-org/bob-cli/commit/1ca8a2f5e8c9495086bd1caad1642f6ad18508e1) | feat(reqs): show req birth minutes as additive JSON, clean every req text, and repair them in tidy | [bob-cli-z1.3](bob-cli-z1.3.md) | 2026-12-15 17:09:47 EST |
| bob-cli | [`2e0f627`](https://github.com/bobs-org/bob-cli/commit/2e0f62770bcaa18c2c2a4abb32c035798b1a38a5) | docs(reqs): document the Obsidian o/O and - \[ req birth-minute writers | [bob-cli-z1.6](bob-cli-z1.6.md) | 2026-12-15 18:07:27 EST |
| bob-plugins | [`bob-plugins@4d3394b`](https://github.com/bobs-org/bob-plugins/commit/4d3394bd6a862b1e9f7e76b4aa37be14b531debc) | feat(reqs): stamp req birth minutes from o/O scaffolds and the - \[ assist | [bob-cli-z1.6](bob-cli-z1.6.md) | 2026-12-15 18:08:17 EST |
| bob-cli | [`3fe8332`](https://github.com/bobs-org/bob-cli/commit/3fe83329a306b25fdb249adb94c16d386b767097) | feat(capture): stamp requirement roots added to existing tasks and merge heads with their birth minute | [bob-cli-z1.5](bob-cli-z1.5.md) | 2026-12-15 20:04:36 EST |
| bob-cli | [`b425618`](https://github.com/bobs-org/bob-cli/commit/b425618d91ba98b8695ff92eec208e955f873108) | feat(reqs): translate note leads to req birth minutes on Ctrl+\] and keep them on carry stubs | [bob-cli-z1.7](bob-cli-z1.7.md) | 2026-12-15 21:09:27 EST |
| bob-plugins | [`bob-plugins@b115090`](https://github.com/bobs-org/bob-plugins/commit/b1150904f87414ad3f228d7a54c1fb848a5cb8dc) | feat(reqs): translate note leads to req birth minutes on Ctrl+\] and keep them on carry stubs | [bob-cli-z1.7](bob-cli-z1.7.md) | 2026-12-15 21:13:35 EST |
| bob-cli | [`7fb07ff`](https://github.com/bobs-org/bob-cli/commit/7fb07ff62bd34b3de3fdd9734d5a9fa1cb473b63) | docs(date-marks): req marks follow owner and parent edits in Live Preview | [bob-cli-z1](README.md) | 2026-12-15 22:31:03 EST |
| bob-plugins | [`bob-plugins@2d0f6b3`](https://github.com/bobs-org/bob-plugins/commit/2d0f6b3b973ce7fa346edf496ec3f4d9a405524e) | fix(date-marks): refresh req marks on owner and parent edits in Live Preview | [bob-cli-z1](README.md) | 2026-12-15 22:31:51 EST |
| bob-cli--plans | [`bob-cli--plans@e1e5cc6`](https://github.com/bobs-org/bob-cli--plans/commit/e1e5cc67fe85a486e1f7b3f6c30b36b6b926ad45) | chore(plans): mark req\_birth\_minutes epic plan done | [bob-cli-z1](README.md) | 2026-12-15 22:32:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.1][1] | Need epic context and notes | 2 |
| read-by | [agent:bob-cli-z1.2][2] | Need epic notes and phase list | 1 |
| read-by | [agent:bob-cli-z1.3][3] | Need epic notes and phase list | 1 |
| read-by | [agent:bob-cli-z1.5][4] | Epic context and notes | 2 |
| read-by | [agent:bob-cli-z1.6][5] | epic context and notes | 1 |
| read-by | [agent:bob-cli-z1.7][6] | Check sibling phase status and notes for epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md

<!-- sase:referenced-by:end -->
