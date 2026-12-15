# Bead: bob-cli-vy — Capture panel Command-Shift-Return copies new tasks' text

[Bead Pages](../README.md) / bob-cli-vy

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.i5` · **Assignee:** `bob-cli-vy.land`
**Created:** 2026-12-08 11:02:18 EST · **Closed:** 2026-12-08 22:03:12 EST
**Plan:** [202612/capture\_copy\_task\_text.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_copy_task_text.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_copy_task_text.md

<!-- sase:links:end -->

## Description

Command-Shift-Return in the capture panel captures the draft like Return, refuses drafts that create no task, and then copies each new task's text, rendered by bob from Bryan's configured capture.copy_template, to the clipboard.

## Notes

[2026-12-08T22:35:11Z · bob-cli-vy.land] LANDING AUDIT: Read the epic and all notes on bob-cli-vy.1 and bob-cli-vy.2, and the approved plan:202612/capture_copy_task_text.md. Verified Rust commit 36daa4eb plus docs 982ae298, Mac 06f4d017 and fixes 6dcdd972/bbe281f6/0052e88a, and chezmoi b588d617. Source honors multi_copy=history (reverse writes at 1 second, changeCount/new-sequence cancellation), missing_block_id=refuse, positive per-executable capability gating, pre-commit template refusals, additive JSON, thin-client ownership, and type-lead routing. Audited all later mainline commits through CLI 8101ac93 and Mac 4a407736: Audible/ref work, record #hide and clip diagnostic handling do not create additional synchronous capture task kinds; Keep indicator additions coexist with the copy contexts. Mac d40eb224 integrates copy follow-ups into task-ID prompt handling; 4fbce7eb adds a pull-in refusal check. CI 48170080395 passed every build/test/bundle/install step on snapshot e1a02f16; its only tree difference from current Mac HEAD is the unrelated two-line KeepStatusStore fix. No current --epic-symbol entries, and no parent bead. Remaining epic acceptance work: promised Mac copy-intent survival tests through inbox-route and move-choice are absent; model copy refusal/failure and ordinary open/no-copy guards also need direct coverage. Phase-1 benchmark docs at docs/develop/capture-performance.md:415 report p95 plain 23.5->30.1ms (+28%), typed 54.4->88.4ms (+62%), routed 589.6->723.5ms (+23%); the p50-only conclusion and start-only follow-up do not settle those greater-than-20% results. Need controlled repeated A/B measurements and an evidence-backed conclusion before close; a real epic-caused regression stays epic work. These are bounded acceptance gaps for one medium tale, which will finish this landing.

[2026-12-08T22:36:22Z · bob-cli-vy.land] FOLLOW-UP TRIAGE COMPLETE: Reviewed every note on proposing phases bob-cli-vy.1 and bob-cli-vy.2. Neither contains a PROPOSED FOLLOW-UP entry, so there are no proposals to create, corroborate, attach, or decline through /sase_new_task. No genuinely distinct unrelated defect was established during integration review. The missing acceptance coverage and unresolved copy-feature benchmark evidence are caused by/in scope of this epic and remain epic work in the proposed landing tale; they are not deferred to task beads.

[2026-12-09T03:03:12Z · bob-cli-vy.land--4] Acceptance: n=60 Mac p95 change plain +17.8%, typed -17.1%, routed -0.6% after the lazy-preparation patch; every final lane is below the 20% gate. Portable and Mac scratch checks passed. Mac CI run 48200212440 passed on exact SHA 35735dd420486329b87e6512893159affe4dde11. just docs-check passed all implemented gates; just check exited 0 after formatting, Clippy, and workspace tests. Both phase beads are closed, plan show reports validation ok, and epic-symbols reports no remaining entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vy.1](bob-cli-vy.1.md) | bob capture -y/--copy-text contract and Bryan's config key | ✓ closed | medium | 2026-12-08 | 1 | 2 |
| [bob-cli-vy.2](bob-cli-vy.2.md) | Bob Mac Capture binds Command-Shift-Return to submit and copy | ✓ closed | medium | 2026-12-08 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vy: Capture panel Command-Shift-Return copies new tasks' text [closed]"]
    n1["bob-cli-vy.1: bob capture -y/--copy-text contract and Bryan's config key [closed]"]
    n2["bob-cli-vy.2: Bob Mac Capture binds Command-Shift-Return to submit and copy [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vy.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vy.1/README.md) | [bob-cli-vy.1](bob-cli-vy.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-vy.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.2.md) | [bob-cli-vy.2](bob-cli-vy.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-vy.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vy.land.md) | [bob-cli-vy](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36daa4e`](https://github.com/bobs-org/bob-cli/commit/36daa4eb89d560375480bf315ffd255072ce1927) | feat(capture): add -y/--copy-text and capture.copy\_template | [bob-cli-vy.1](bob-cli-vy.1.md) | 2026-12-08 12:37:48 EST |
| chezmoi | [`chezmoi@b588d61`](https://github.com/bbugyi200/dotfiles/commit/b588d6172ae57b58d179c4aef45ad50b878c9aa7) | feat(bob): set capture.copy\_template for Command-Shift-Return | [bob-cli-vy.1](bob-cli-vy.1.md) | 2026-12-08 12:38:31 EST |
| bob-cli | [`982ae29`](https://github.com/bobs-org/bob-cli/commit/982ae298aacb8bf229265f8264507dfcc1dffc14) | docs(mac-capture): link copy task text reference | [bob-cli-vy.2](bob-cli-vy.2.md) | 2026-12-08 13:27:35 EST |
| bob-cli | [`0ccea7d`](https://github.com/bobs-org/bob-cli/commit/0ccea7dc15c1ce93f76b3e70899ed211391ee32e) | docs(perf): record controlled capture preview A/B | [bob-cli-vy](README.md) | 2026-12-08 19:35:35 EST |
| bob-cli | [`8e3b943`](https://github.com/bobs-org/bob-cli/commit/8e3b943a5d0fffc709fe9768cb7b52230a038919) | perf(capture): skip copy-text work for ordinary previews | [bob-cli-vy](README.md) | 2026-12-08 21:13:09 EST |
| bob-cli | [`e26c249`](https://github.com/bobs-org/bob-cli/commit/e26c249b36cc40999c35a16d48a8cf69ffcd7b96) | docs(capture): record controlled copy-text acceptance | [bob-cli-vy](README.md) | 2026-12-08 22:05:18 EST |
| bob-cli--plans | [`bob-cli--plans@4e405f7`](https://github.com/bobs-org/bob-cli--plans/commit/4e405f76b68ea461a41a17297e80d75d968b132c) | docs(plan): mark copy-text epic done | [bob-cli-vy](README.md) | 2026-12-08 22:05:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vy.2--2][1] | Review parent epic constraints before closing the Mac Capture phase | 1 |
| read-by | [agent:bob-cli-vy.land--1][2] | Re-read the capture copy landing epic before final acceptance and closeout | 1 |
| read-by | [agent:bob-cli-vy.land--2][2] | Recheck the landing epic, phase requirements, blockers, and linked plan for acceptance closeout | 1 |
| read-by | [agent:bob-cli-vy.land--3][2] | Reassess the copy-text epic against the latest acceptance run before closeout | 1 |
| read-by | [agent:bob-cli-vy.land--4][2] | Verify the epic close and final acceptance note before final declaration | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vy.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vy.land.md

<!-- sase:referenced-by:end -->
