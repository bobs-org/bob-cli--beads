# Bead: bob-cli-vu — Prompt, pre-filled, before a gesture names an existing task

[Bead Pages](../README.md) / bob-cli-vu

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l7.md) · **Assignee:** `bob-cli-vu.land`
**Created:** 2026-12-08 07:14:19 EST · **Closed:** 2026-12-08 11:48:42 EST
**Plan:** [202612/prompt\_before\_minting\_task\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/prompt_before_minting_task_ids.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:0a1ff3566af8aa6098734061 | attached via sase artifact create --bead |
| related | file:explicit:0c675d042e524b7db03a37a3 | attached via sase artifact create --bead |
| related | file:explicit:3376c692993a264dbaeeb745 | attached via sase artifact create --bead |
| related | file:explicit:3b020387628076d7a6769b8d | attached via sase artifact create --bead |
| related | file:explicit:8e80a2e5f29a628786879e2e | attached via sase artifact create --bead |
| related | file:explicit:a848057540319b2eb7e3275c | attached via sase artifact create --bead |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md

<!-- sase:links:end -->

## Description

Ctrl+Shift+B and every other interactive Depends-On, Blocks, and relation gesture stop silently appending a ^block-id to an existing task: they show nav's New block ID stage pre-filled with the ID that would have been minted, ↵ writes it in the same transaction, and Esc cancels the whole gesture with nothing written.

## Notes

[2026-12-08T14:10:15Z · bob-cli-vu.land] FOLLOW-UP TRIAGE COMPLETE via sase_new_task. vu.2 #1 empty-bullet copy display: declined as resolved by concurrent bob-plugins 7cb8d5b3; current copy-card-model suite passes. vu.2 #2 protected live deploy: not an independent task; deployment and required live prompt confirmation remain vu landing obligations (vu.3 #6 confirms Athena bundle present but Mac stale and no live relation exercise). vu.3 #1 successor/keep-moving naming: created large feature task bob-cli-vv, ready; explicitly excluded by the vu plan, not a defect in active 5w offer behavior. vu.3 #2 capture & / Mac naming consent: created large feature task bob-cli-vw, ready, with capture never-prompts constraint and thin-client design requirement. vu.3 #3 copy-card naming test: declined as not reproducible on current cd663b5b; both model/view suites pass in 142 focused tests. vu.3 #4 docs overage: corroborated bob-cli-rs (+1) and attached DISCOVERED ISSUE to active bob-cli-vt, which caused 6026/6000 navigation and 8166/8000 API growth and already plans the repair. No duplicate task. Searches across statuses, last-week task sweep and all 16 active epic scopes were reviewed.

[2026-12-08T14:10:37Z · bob-cli-vu.land] LAND AUDIT: Read every vu phase and all notes plus approved plan and governing task-deps/task-anatomy decisions; reviewer batch_accept=each is honored. Reviewed actual planners, callback seam, picker and writer routes, docs, and commits: plugins cac0be20/b8ead910/cd663b5b; CLI aab29d2a/6d80ef6a. Integration: fetched CLI master, reviewed all intervening plugins commits 7cb8d5b3/632c54e9 plus 45e1ac8c during epic startup. Copy-card blockIdNaming must stay separate because it writes immediately; no appropriate reuse/conflicting implementation found. Current 142 focused mint/copy tests pass and build:check passes. NOT COMPLETE: (1) applyRelationEdit looks up a source override using its shifted sourceLine, so two sources named chosen-1/chosen-2 write chosen-1/second-source instead; reproducible file:explicit:3376c692993a264dbaeeb745. (2) dependency/Blocks/relation confirmation helpers re-plan cached pre-prompt inputs; with a dependent edited during prompt, applyDependencyEdit returns stale-editor after changing cross-note target [id::]; reproducible file:explicit:3b020387628076d7a6769b8d. No whole-set fresh revalidation before the first write. Tests only checked a wrong callback key, not real concurrent edits; counted relation test checked link count, not all custom IDs. (3) real acceptance runner calls picker methods/confirmBlockId directly, checks only a nonempty suggestion, and lacks relation coverage; required live Ctrl+Shift+L remains unverified per vu.3 #6. These are bounded remaining epic work for a medium tale, including honest keyboard/prefill/undo/cancel acceptance and live deploy. epic-symbols is empty; parent_id is null. No just check-full run; no product edits during audit.

[2026-12-08T14:12:45Z · bob-cli-vu.land] LANDING HANDOFF: Validated medium tale sase_plan_mint_confirm_landing_repairs.md (0 warnings) repairs stable confirmation identities and whole-set post-prompt revalidation, adds regressions plus real keyboard/live acceptance, incorporates relevant drift, and finishes this epic close/symvision-if-available/original-plan status in the coder turn. Follow-up triage was completed before proposal (see prior note). No source changes to commit in this audit. just check remains required for repair file changes; just check-full was not run.

[2026-12-08T16:48:42Z · bob-cli-vu.land--6] Final land verification: just check monitor 2zpzavt786r3 exited 0; triage pass, KNOWN 0, FLAKY 0. The only diagnostic was that tests/reproducible_flake_baseline.txt was absent at the checked commit; no failure was classified. npm build, build:check, and the Electron E2E passed; the report passed keyboard selection, prefilled dependency and relation prompts, accept, Esc, undo, and counted relation queue cases. Targeted bob-navigation-hotkeys deployment is verified by pluginBundle.deployed=true; source, deployed, and report main.js SHA-256 all match e3e02d73e3627e2e70ef29260d0bf3e048dd17c9a76d968cc724241a2a4423f5. docs:check passed with 449 tests, one optional asset-generation test skipped for missing optional dependencies, and no budget failures. bob-plugins history refreshed at 8eff0b12. Inspected dependency, relation, and counted-relation prompt screenshots; retained artifacts: file:explicit:a848057540319b2eb7e3275c, file:explicit:0a1ff3566af8aa6098734061, file:explicit:8e80a2e5f29a628786879e2e, file:explicit:0c675d042e524b7db03a37a3. Follow-up triage: vu.2 empty-bullet copy display resolved by concurrent 7cb8d5b3; protected deployment deferral resolved by targeted deployment verification. vu.3 successor and keep-moving proposal tracked by ready bob-cli-vv; capture and Mac proposal tracked by ready bob-cli-vw. Copy-card view test was not reproducible and model/view suites passed 142 focused tests. Docs overage was corroborated on bob-cli-rs and recorded as DISCOVERED ISSUE on bob-cli-vt; final docs:check has no budget failure. No force close. All three phase descendants are closed and epic-symbols is empty.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vu.1](bob-cli-vu.1.md) | Planner overrides, mint reports, and the commit callback | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-vu.2](bob-cli-vu.2.md) | Depends-On and Blocks gestures ask first | ✓ closed | medium | 2026-12-08 | 1 | 2 |
| [bob-cli-vu.3](bob-cli-vu.3.md) | Links and Linked-from gestures ask first | ✓ closed | small | 2026-12-08 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vu: Prompt, pre-filled, before a gesture names an existing task [closed]"]
    n1["bob-cli-vu.1: Planner overrides, mint reports, and the commit callback [closed]"]
    n2["bob-cli-vu.2: Depends-On and Blocks gestures ask first [closed]"]
    n3["bob-cli-vu.3: Links and Linked-from gestures ask first [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vu.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.1/README.md) | [bob-cli-vu.1](bob-cli-vu.1.md) | 1 |
| [bbugyi200.athena.bob-cli-vu.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.2/README.md) | [bob-cli-vu.2](bob-cli-vu.2.md) | 2 |
| [bbugyi200.athena.bob-cli-vu.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.3.md) | [bob-cli-vu.3](bob-cli-vu.3.md) | 2 |
| [bbugyi200.athena.bob-cli-vu.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.land.md) | [bob-cli-vu](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cac0be2`](https://github.com/bobs-org/bob-plugins/commit/cac0be2057938abaf1a204901a0bd6eed6714fc4) | feat(navigation-hotkeys): add mint-confirm seam with planner overrides and commit callback | [bob-cli-vu.1](bob-cli-vu.1.md) | 2026-12-08 07:43:45 EST |
| bob-cli | [`aab29d2`](https://github.com/bobs-org/bob-cli/commit/aab29d2a014e5a96c7dc98b5daf3349a2aa3fc7c) | docs(task-dependencies): document mint-confirm for Depends-On and Blocks | [bob-cli-vu.2](bob-cli-vu.2.md) | 2026-12-08 08:31:52 EST |
| bob-plugins | [`bob-plugins@b8ead91`](https://github.com/bobs-org/bob-plugins/commit/b8ead91057723f938a918267e5607425713d1c23) | feat(navigation-hotkeys): prompt before minting ids on Depends-On and Blocks | [bob-cli-vu.2](bob-cli-vu.2.md) | 2026-12-08 08:32:21 EST |
| bob-cli | [`6d80ef6`](https://github.com/bobs-org/bob-cli/commit/6d80ef6ac690af461e586929a4736414b69c8191) | docs(task-relations): prompt before minting relation source ids | [bob-cli-vu.3](bob-cli-vu.3.md) | 2026-12-08 08:52:39 EST |
| bob-plugins | [`bob-plugins@cd663b5`](https://github.com/bobs-org/bob-plugins/commit/cd663b5bb3f74cc9435c4b843380b172c1338232) | feat(navigation-hotkeys): prompt before minting relation source ids | [bob-cli-vu.3](bob-cli-vu.3.md) | 2026-12-08 08:53:06 EST |
| bob-plugins | [`bob-plugins@461e8c1`](https://github.com/bobs-org/bob-plugins/commit/461e8c1e95430e34b5e2e8ab4519c0bc446771fd) | fix(navigation): revalidate mint-confirm writes | [bob-cli-vu](README.md) | 2026-12-08 10:45:29 EST |
| bob-plugins | [`bob-plugins@ddda50a`](https://github.com/bobs-org/bob-plugins/commit/ddda50aae9fce3f6e3841f5120d78f8c1f4b55ac) | fix(navigation): unlock mint-confirm prompt acceptance | [bob-cli-vu](README.md) | 2026-12-08 10:56:39 EST |
| bob-plugins | [`bob-plugins@8eff0b1`](https://github.com/bobs-org/bob-plugins/commit/8eff0b1212b9ace71211a66cd3a5a112b38d15dd) | fix(navigation): verify rendered mint-confirm prompts | [bob-cli-vu](README.md) | 2026-12-08 11:08:58 EST |
| bob-cli--plans | [`bob-cli--plans@93362ce`](https://github.com/bobs-org/bob-cli--plans/commit/93362ce8417e7eebd1606807ec2ba3150badbd25) | chore(plans): mark mint-confirm epic plan done | [bob-cli-vu](README.md) | 2026-12-08 11:51:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vu.1][1] | need epic context | 1 |
| read-by | [agent:bob-cli-vu.2][2] | Need parent epic DECISIONS and status | 1 |
| read-by | [agent:bob-cli-vu.land--1][3] | Review the approved mint-confirm epic and its current closeout state. | 1 |
| read-by | [agent:bob-cli-vu.land--3][3] | Inspect the target epic before repairing its remaining mint-confirm acceptance failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.land.md

<!-- sase:referenced-by:end -->
