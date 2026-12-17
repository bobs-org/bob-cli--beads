# Bead: bob-cli-104 — Fix the seventeen highest-impact task beads, one phase at a time

[Bead Pages](../README.md) / bob-cli-104

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.land`
**Created:** 2026-12-16 09:14:40 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ranked_beads_fix_train.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md

<!-- sase:links:end -->

## Description

Seventeen verified task beads are fixed in ranked order by one agent at a time: the docs-check and proptest gates stop lying, unattended reconcile and direct cancel stop deleting authored text, the brief panic and the broken same-note Task Split are gone, close writers stop losing fields, the json-outputs page has headroom, and the most corroborated test flakes are fixed. The land agent alone verifies every fix on the integrated tree and closes each task bead with failing-before and passing-after evidence, plus the re-checked stale beads.

## Notes

[2026-12-17T00:46:20Z · bob-cli-104.land] LANDING TRIAGE of phase PROPOSED FOLLOW-UP notes (bob-cli-104.land): (1) 104.4 #1, deferral prune keep-notes: genuine and distinct; filed bob-cli-10c (bug, medium; planDeferredPomodoroLinkCleanup callers in 250/219/560 omit keepNotes, against decisions:consumption-keeps-notes-and-recorded-time). (2) 104.4 #2 and 104.5 #7, task_status_hooks CLI sync tests (sync.rs:258/1414): caused by this epic's 1c0690796, which changed the expectations without updating those CLI fixtures; a6d34cfe6 has since updated them, and just check on e9a7bb4dd passes. Declined: resolved. (3) 104.5 #3, 104.6 #2, 104.7 #1, decisions.md generated drift: the Task Card tags drift was fixed by 702041dc0; the newer drift from bob-cli-105's 7b59f485f is regenerated in this landing (note on bob-cli-105). Declined: resolved. (4) 104.5 #5, xo flake: owned by 104.10 and verified 20/20; bob-cli-xo closed. Declined: no new task. (5) 104.5 #6, capture backslash-alias tests (rewrite.rs:2422/2475, complete_task_types.rs:680): pass in just check on e9a7bb4dd. Declined: resolved upstream. (6) 104.9 #1, bob-plugins unit failures: two protocol-registration tests come from active epic bob-cli-10a.1 (62d37d52), recorded as a DISCOVERED ISSUE on bob-cli-10a; the nav-hotkeys bundle-ceiling breach (cb4c3d13, closed epic bob-cli-106) is filed as bob-cli-10b (ci, small).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-104.1](bob-cli-104.1.md) | Isolate bob-plugins docs-check from the caller's cargo target and from concurrent runs | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [bob-cli-104.10](bob-cli-104.10.md) | Isolate the flaky bob-cli tests from parallel siblings, ctime ticks, and the production deadline | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-104.2](bob-cli-104.2.md) | Fix the albums prose\_rules proptest on both saved seeds | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-104.3](bob-cli-104.3.md) | Stop unattended reconcile from deleting prose lines and continuation paragraphs | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-104.4](bob-cli-104.4.md) | Fix the cancel prune list-marker bug and make direct cancel keep notes | ✓ closed | medium | 2026-12-16 | 1 | 2 |
| [bob-cli-104.5](bob-cli-104.5.md) | Stop bob periods brief from panicking on multi-byte Work Log leads | ✓ closed | small | 2026-12-16 | 1 | 2 |
| [bob-cli-104.6](bob-cli-104.6.md) | Make same-note Task Split resolve its anchor instead of rolling back | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [bob-cli-104.7](bob-cli-104.7.md) | Stop close writers from losing fields on unclosed or stale close fields | ✓ closed | medium | 2026-12-16 | 1 | 2 |
| [bob-cli-104.8](bob-cli-104.8.md) | Split the capture and protocol contracts out of the json-outputs reference page | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-104.9](bob-cli-104.9.md) | Make the ranker CPU seam and dependency-stage growth gates deterministic | ✓ closed | medium | 2026-12-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-104: Fix the seventeen highest-impact task beads, one phase at a time [in_progress]"]
    n1["bob-cli-104.1: Isolate bob-plugins docs-check from the caller's cargo target and from concurrent runs [closed]"]
    n2["bob-cli-104.10: Isolate the flaky bob-cli tests from parallel siblings, ctime ticks, and the production deadline [closed]"]
    n3["bob-cli-104.2: Fix the albums prose_rules proptest on both saved seeds [closed]"]
    n4["bob-cli-104.3: Stop unattended reconcile from deleting prose lines and continuation paragraphs [closed]"]
    n5["bob-cli-104.4: Fix the cancel prune list-marker bug and make direct cancel keep notes [closed]"]
    n6["bob-cli-104.5: Stop bob periods brief from panicking on multi-byte Work Log leads [closed]"]
    n7["bob-cli-104.6: Make same-note Task Split resolve its anchor instead of rolling back [closed]"]
    n8["bob-cli-104.7: Stop close writers from losing fields on unclosed or stale close fields [closed]"]
    n9["bob-cli-104.8: Split the capture and protocol contracts out of the json-outputs reference page [closed]"]
    n10["bob-cli-104.9: Make the ranker CPU seam and dependency-stage growth gates deterministic [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.1/README.md) | [bob-cli-104.1](bob-cli-104.1.md) | 1 |
| [bbugyi200.athena.bob-cli-104.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.10.md) | [bob-cli-104.10](bob-cli-104.10.md) | 1 |
| [bbugyi200.athena.bob-cli-104.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.2/README.md) | [bob-cli-104.2](bob-cli-104.2.md) | 1 |
| [bbugyi200.athena.bob-cli-104.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.3/README.md) | [bob-cli-104.3](bob-cli-104.3.md) | 1 |
| [bbugyi200.athena.bob-cli-104.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.4.md) | [bob-cli-104.4](bob-cli-104.4.md) | 2 |
| [bbugyi200.athena.bob-cli-104.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.5/README.md) | [bob-cli-104.5](bob-cli-104.5.md) | 2 |
| [bbugyi200.athena.bob-cli-104.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.6/README.md) | [bob-cli-104.6](bob-cli-104.6.md) | 1 |
| [bbugyi200.athena.bob-cli-104.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.7.md) | [bob-cli-104.7](bob-cli-104.7.md) | 2 |
| [bbugyi200.athena.bob-cli-104.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.8/README.md) | [bob-cli-104.8](bob-cli-104.8.md) | 1 |
| [bbugyi200.athena.bob-cli-104.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.9.md) | [bob-cli-104.9](bob-cli-104.9.md) | 1 |
| [bbugyi200.athena.bob-cli-104.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.land/README.md) | [bob-cli-104](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7af52d3`](https://github.com/bobs-org/bob-plugins/commit/7af52d3155b953dff624e38dd4aed0ea0723ddef) | fix(docs-check): isolate cache clone target dir and serialize concurrent runs | [bob-cli-104.1](bob-cli-104.1.md) | 2026-12-16 09:30:55 EST |
| bob-cli | [`af20675`](https://github.com/bobs-org/bob-cli/commit/af20675c27b0a8a8082b335fc25b9b2ff6bea48e) | fix(albums): keep prose\_rules seeds from failing an accepted write | [bob-cli-104.2](bob-cli-104.2.md) | 2026-12-16 10:07:15 EST |
| bob-cli | [`1c06907`](https://github.com/bobs-org/bob-cli/commit/1c0690796b6e3e606b659e890efe85bdef59f935) | fix(reconcile): keep prose lines and continuation paragraphs on unattended reconcile | [bob-cli-104.3](bob-cli-104.3.md) | 2026-12-16 10:56:29 EST |
| bob-cli | [`ba1d325`](https://github.com/bobs-org/bob-cli/commit/ba1d325f504beb2bc6c9a6a824ba1c42b3054986) | fix(task-cancel): preserve notes and list markers | [bob-cli-104.4](bob-cli-104.4.md) | 2026-12-16 11:44:33 EST |
| bob-plugins | [`bob-plugins@debfa1a`](https://github.com/bobs-org/bob-plugins/commit/debfa1a2887336782df6232d2c173250beb5557c) | fix(pomodoro): preserve cancel notes | [bob-cli-104.4](bob-cli-104.4.md) | 2026-12-16 11:45:07 EST |
| bob-cli | [`2dd84f0`](https://github.com/bobs-org/bob-cli/commit/2dd84f06df339cb69460b763162222431479713d) | fix(periods): parse brief entry stamps safely | [bob-cli-104.5](bob-cli-104.5.md) | 2026-12-16 13:16:17 EST |
| bob-cli | [`fe96412`](https://github.com/bobs-org/bob-cli/commit/fe964125388516ce9edf42498a0aaf803456cb08) | fix(periods): validate log stamps and handle Unicode note names | [bob-cli-104.5](bob-cli-104.5.md) | 2026-12-16 14:15:09 EST |
| bob-plugins | [`bob-plugins@1d551c9`](https://github.com/bobs-org/bob-plugins/commit/1d551c94ebdffd545d5e2cac9392934aba063b27) | fix(bob-navigation-hotkeys): resolve same-note Task Split after a settled write | [bob-cli-104.6](bob-cli-104.6.md) | 2026-12-16 14:28:20 EST |
| bob-cli | [`5fdee30`](https://github.com/bobs-org/bob-cli/commit/5fdee300a10cf95a18cb4e83f91bf01e45ef80d2) | fix(tasks): keep unclosed close fields and strip the opposite date | [bob-cli-104.7](bob-cli-104.7.md) | 2026-12-16 16:08:19 EST |
| bob-plugins | [`bob-plugins@a46941f`](https://github.com/bobs-org/bob-plugins/commit/a46941fc90c67c437a71bd57e592bf4380cb5235) | fix(tasks): keep unclosed close fields and strip the opposite date | [bob-cli-104.7](bob-cli-104.7.md) | 2026-12-16 16:09:16 EST |
| bob-cli | [`09bcf91`](https://github.com/bobs-org/bob-cli/commit/09bcf91d56db6677740dc5c0f8334de713bbc3ee) | docs(reference): split capture JSON outputs into json-capture page | [bob-cli-104.8](bob-cli-104.8.md) | 2026-12-16 16:31:37 EST |
| bob-plugins | [`bob-plugins@4416145`](https://github.com/bobs-org/bob-plugins/commit/4416145710717e5eb5e062a150e5e068628de39b) | test(perf): stabilize dependency-stage timing gates | [bob-cli-104.9](bob-cli-104.9.md) | 2026-12-16 16:56:19 EST |
| bob-cli | [`e9a7bb4`](https://github.com/bobs-org/bob-cli/commit/e9a7bb4ddd671237040f8dddcdad5633bc421e98) | test(isolation): isolate highlights\_ref tempdirs and unpinned completions | [bob-cli-104.10](bob-cli-104.10.md) | 2026-12-16 18:56:26 EST |
| bob-cli | [`3d963a3`](https://github.com/bobs-org/bob-cli/commit/3d963a30adc14ac0b609ed97dcc746998b65a130) | docs(generated): regenerate decisions and glossary after recurring-spawn memory | [bob-cli-104](README.md) | 2026-12-16 19:50:21 EST |
