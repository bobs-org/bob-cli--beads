# Bead: bob-cli-da — Backlog batch B2: macOS completion flake, Mermaid class, vault-format docs, and assets split

[Bead Pages](../README.md) / bob-cli-da

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-d7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.land.md) · **Assignee:** `bob-cli-da.land`
**Created:** 2026-10-27 16:30:19 EDT · **Closed:** 2026-10-27 18:49:15 EDT
**Plan:** [202610/backlog\_batch\_b2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b2.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/backlog_batch_b2.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_b2.md

<!-- sase:links:end -->

## Description

Resolve the four most important remaining bob-cli beads after batch A1: re-check the macOS completion flake against the new deadline pin, restore the web-clip Mermaid classification, correct the vault-format walk order, and decide the assets-crate split before the package breaches its cap. The lander then starts the next backlog epic, so the chain continues until no open task beads remain.

## Notes

[2026-10-27T22:48:33Z · bob-cli-da.land] FOLLOW-UP TRIAGE: Used sase_new_task and reviewed same-type PTY searches, recent flake tasks, active epics and accepted release decision. Every PROPOSED FOLLOW-UP was collected: (1) da.1 note #2 macOS zsh FORMAT-TAB/PROMPT-READ-FAILED: historical run 40572791226 predates 8q closure; independently confirmed equivalent run 40580690009 job 122458945477 passed the exact node and all 2302 CLI tests. Recorded supplementary context on closed bob-cli-8q and causal active epic bob-cli-3j; declined a new task or reopening because no post-close reproduction exists. (2) da.4.1.2 note #1 stale release guide: resolved within this epic by 232d68c0; verified current guide describes both packages. (3) da.4.1.2 note #2 successor daily-train decision: declined, agreeing with the nested lander after reading the accepted record; assets trigger prompted reconsideration, but scheduled train, root daily guard/exact-SHA CI and release-plz version ownership are preserved. No accepted policy reversed, so no successor memory record is justified. Known just check themes/split catalog/kinds failures remain owned by active bob-cli-db (note #3), already corroborated; no duplicate task.

[2026-10-27T22:49:15Z · bob-cli-da.land] LAND VERIFIED at 232d68c0, matching freshly fetched origin/master. Audited this epic and every note on da.1-.4, nested epic da.4.1 and phases da.4.1.1/.2, plus both approved plans and original b9/d5/d8/ai reports. Reviewed actual source and commits 4fd82919, b63e5a04, 6b0a30bf, 3cc63511, 232d68c0. Decisions honored: ci_green proved by independently fetched full macOS run 40580690009 job 122458945477 (exact aliases node and 2302 CLI tests pass); split_now implemented with independent assets version and shared train. Completion test deadline is 10000ms, production 150ms unchanged. Mermaid pre-extraction data-lang and post-extraction restore feed the saved source/catalog capture path; source and installed adapter checks and isolated Mermaid catalog fixture passed in phase/closeout. Vault guide matches nine-tier source contract. Byte-compared all 24 relocated payloads/notices and 27 installed support paths/flags; shared print-font facade retained. Full nested package verification root 3,227,889B and assets 5,004,754B versus 8,220,034B baseline, each below 8MiB warning/9MiB cap. Release configuration, root-only binary output, previews, packaging, licenses and docs reviewed; fresh release-tool suite 110/110 and diff check pass. Nested docs gate 447 passed/1 font-dependency skip. Existing integrated just check ToolRun 4cb40f0989e9f203cd9e4c99fc4b6dfc failed only two themes/split catalog/kinds tests owned by active bob-cli-db; no full-check substitution or unchanged expensive rerun. Post-start non-epic drift 261fca3b Mac Refs alias, f6287847 PLAN/daily root, a6a359b8 themes split reviewed: no additional feature integration needed; Mermaid source fallbacks coexist with the asset move. All four original tasks now closed with evidence. Follow-ups: da.1 #2 historical PTY failure recorded on existing 8q/3j, declined new task/reopen because pre-close failure followed by equivalent macOS green; da.4.1.2 #1 stale guide resolved by 232d68c0; .2 #2 successor release decision declined after accepted-policy review since no policy reversed. No new distinct follow-up. No epic-symbol entries; no just symvision recipe. No parent_bead. Required next backlog epic will be proposed as the final handoff after plan status update.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-da.1](bob-cli-da.1.md) | Re-check the macOS aliases completion flake after the deadline pin | ✓ closed | large | 2026-10-27 | 1 | 0 |
| [bob-cli-da.2](bob-cli-da.2.md) | Keep language-mermaid through web-clip extraction | ✓ closed | medium | 2026-10-27 | 1 | 1 |
| [bob-cli-da.3](bob-cli-da.3.md) | Correct the vault-format walk order and check the page | ✓ closed | small | 2026-10-27 | 1 | 1 |
| [bob-cli-da.4](bob-cli-da.4.md) | Split embedded assets before the package breaches its cap | ✓ closed | large | 2026-10-27 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-da: Backlog batch B2: macOS completion flake, Mermaid class, vault-format docs, and assets split [closed]"]
    n1["bob-cli-da.1: Re-check the macOS aliases completion flake after the deadline pin [closed]"]
    n2["bob-cli-da.2: Keep language-mermaid through web-clip extraction [closed]"]
    n3["bob-cli-da.3: Correct the vault-format walk order and check the page [closed]"]
    n4["bob-cli-da.4: Split embedded assets before the package breaches its cap [closed]"]
    n5["bob-cli-da.4.1: Split embedded assets into a release-managed workspace crate [closed]"]
    n6["bob-cli-da.4.1.1: Move embedded payloads and verify both Cargo packages [closed]"]
    n7["bob-cli-da.4.1.2: Integrate the assets crate with the daily release train [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n5 --> n6
    n5 --> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-da.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-da.1.md) | [bob-cli-da.1](bob-cli-da.1.md) | 0 |
| [bbugyi200.athena.bob-cli-da.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-da.2.md) | [bob-cli-da.2](bob-cli-da.2.md) | 1 |
| [bbugyi200.athena.bob-cli-da.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-da.3/README.md) | [bob-cli-da.3](bob-cli-da.3.md) | 1 |
| [bbugyi200.athena.bob-cli-da.4.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-da.4.1.1/README.md) | [bob-cli-da.4.1.1](bob-cli-da.4.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-da.4.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-da.4.1.2.md) | [bob-cli-da.4.1.2](bob-cli-da.4.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-da.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-da.4.1.land.md) | [bob-cli-da.4.1](bob-cli-da.4.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4fd8291`](https://github.com/bobs-org/bob-cli/commit/4fd82919009fa061ced90434f8033528c9eb6f85) | docs(freshness): correct vault walk order | [bob-cli-da.3](bob-cli-da.3.md) | 2026-10-27 16:40:02 EDT |
| bob-cli | [`b63e5a0`](https://github.com/bobs-org/bob-cli/commit/b63e5a046f4d03de6aa38ce080b015447ad305c5) | feat(assets)!: split embedded payloads into bob-obsidian-assets crate | [bob-cli-da.4.1.1](bob-cli-da.4.1.1.md) | 2026-10-27 17:12:31 EDT |
| bob-cli | [`6b0a30b`](https://github.com/bobs-org/bob-cli/commit/6b0a30bf7b6d18d568f8006088041848d046f976) | fix(web-ref): keep language-mermaid through Defuddle extraction | [bob-cli-da.2](bob-cli-da.2.md) | 2026-10-27 17:20:52 EDT |
| bob-cli | [`3cc6351`](https://github.com/bobs-org/bob-cli/commit/3cc6351158e074791330ad539761ad9dbcadd2f6) | feat(release): integrate bob-obsidian-assets with the daily train | [bob-cli-da.4.1.2](bob-cli-da.4.1.2.md) | 2026-10-27 17:59:20 EDT |
| bob-cli | [`232d68c`](https://github.com/bobs-org/bob-cli/commit/232d68c0058bed3d83af0f714901bd2067ad039f) | test(release): cover split package checks and clarify release docs | [bob-cli-da.4.1](bob-cli-da.4.1.md) | 2026-10-27 18:42:58 EDT |
| bob-cli--plans | [`bob-cli--plans@9218b93`](https://github.com/bobs-org/bob-cli--plans/commit/9218b9388e9c47fc2d143531bed0023de06a71b1) | docs(plan): mark embedded assets split complete | [bob-cli-da.4.1](bob-cli-da.4.1.md) | 2026-10-27 18:44:02 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-da.4.1.1][1] | Check epic DECISIONS before closing phase | 1 |
| read-by | [agent:bob-cli-da.4.1.land--1][2] | Confirm the containing epic remains open for its lander after the assets phase completed | 2 |
| read-by | [agent:bob-cli-dw.land][3] | Confirm closed before marking its plan done | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-da.4.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-da.4.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
