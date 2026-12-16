# Bead: bob-cli-yz — %o:\<tag\> — one capture directive for the task-tag family

[Bead Pages](../README.md) / bob-cli-yz

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.land`
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 23:31:59 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/percent_o_tag_family.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md

<!-- sase:links:end -->

## Description

Replace the per-tag %o (#off) and %a (#agent) capture directives with one line-owned %o:<tag> directive backed by one ordered tag catalog (five always-parsing built-ins plus chezmoi-configured capture.tags), with a TAGS completion menu, unique-match expansion, a %o; editor alias, teaching rewrites for every retired spelling, and a Mac presentation, shipped as one grammar-50 break on the daily release train.

## Notes

[2026-12-16T04:31:50Z · bob-cli-yz.land] TRIAGED FOLLOW-UPS (bob-cli-yz land agent): new tasks bob-cli-zc (yz.1#1), ze/zf/zg/zh (yz.2#1-4), zi (yz.2#7, snoozed to 2027-01-12), zj (yz.3#7), zd (yz.4#4). +1 on bob-cli-s2 (yz.3#5) and bob-cli-wt (yz.7#1). DISCOVERED ISSUE note on active epic bob-cli-z0 for the queued_names flake (yz.3#4, yz.4#3, yz.5#2). Declined: yz.2#5 (conditional, no evidence), yz.2#6 (moot: no settle rule exists and %a refuses since grammar 50), yz.3#6 (verified no observable effect), yz.4#2 (already fixed by 436161413).

[2026-12-16T04:31:59Z · bob-cli-yz.land] LANDED. All 7 phases are closed, and their work is on bob-cli master a2921b647 and in both linked repos.

Commits:
- yz.1: cb3b647af.
- yz.2, via child epic yz.2.1 (landed and verified by its own lander): 4f3a34d05, 485f2589f (the only '!'), ab27442d4, c58ec2e33, a3bef545d.
- yz.4: 6b7906e93. yz.3: 436161413. yz.5: b995d3e13.
- yz.6: chezmoi 07d0b721 on origin/master; the six_agent_a capture.tags block is in home/dot_config/bob/config.yml.
- yz.7: bob-mac-capture 5248f317 on origin/master; post-push macOS CI run 49711455702 succeeded.
- No NO COMMIT notes. No Cargo.toml or CHANGELOG edits.

Source read: task_tags.rs (catalog, Bob-owned blocklist), task_tag_policy.rs (one resolver), capture_complete/task_tags.rs (TAGS rows), and the auto_apply task_tag proof. config::load_task_tags_config feeds every production site, including the shell arm. offclock_policy.rs and agent_request_policy.rs are gone, and GRAMMAR_REVISION is 50.

Fresh debug build probes, all matching the plan's token table:
- %o:agent: task_tag_sigil + task_tag (violet, #agent).
- Bare %o: needs [task_tag] + Info incomplete_task_tag rewriting to %o:off. %o: is incomplete with no rewrite.
- %a: retired_agent_marker rewriting to %o:agent.
- %o:agnet: tag_not_configured, rewrite to %o:agent. %o:ref: tag_bob_owned.
- %o:off %o:on: tag_conflict. %o:hide %o:OFF is clean.
- %off and %o;agent: rewrite to %o:off and %o:agent.
- 'Review %o:agent #off': misplaced_task_tag.
- Edge #hide: type_not_configured teaching %o:hide.
- 50%o:x and \%o:agent stay literal. %s:3 still teaches %s3.
- The % menu has one Tag row.
- TAGS menu: catalog order, initial_selection none, accelerators a/p/r/of/h. auto_apply on %o:a, p, of, h; none on o, agent, or on.
- With the agent signature set, the agent rows are disabled with the guard copy.
- capture-rewrite 'Buy milk %o;' gives %o: (task_tag_colon).

Decisions honored:
- bare_percent_o=retire, seed_catalog=six_agent_a, edge_configured_tag=teach, stage1_menu=one_tag_row.
- memory_decision_records=yes: decisions capture-percent-o-tags-tasks and task-tags-expand-unique-matches were added. capture-percent-o-writes-off and capture-expands-unique-type-prefixes are marked superseded-in-part. No other memory was edited.

Integration: I reviewed every non-epic commit since cb3b647af.
- 0425f5066 (#agent family refusal in every writer) extends agent_tags.rs, which the %o:agent guard already uses. Its docs/capture.md edit sits beside the %o:agent text and is consistent.
- 3626fcb81, a53c7b6e7, and a2921b647 (bob agents) read #agent family tags through agent_tags and add no new Bob-written tags, so the Bob-owned blocklist stays complete.
- 3fe83329a and 4e15ab238 (capture reqs, %z) do not overlap.
- bob-plugins consumes no retired off_clock/agent_request span kinds; its off_clock hits are Pomodoro fixtures.
- No integration edits were needed. There are no epic-symbol entries.

Follow-up triage:
- yz.1#1 prose_rules proptest: new task bob-cli-zc (ci).
- yz.2#1 existing-task tagging: new bob-cli-ze.
- yz.2#2 lead slot: new bob-cli-zf.
- yz.2#3 per-tag color and #agent mark: new bob-cli-zg.
- yz.2#4 toggle-tag picker / bob tags list: new bob-cli-zh.
- yz.2#5 recent unconfigured tags: DECLINED. The proposer made it conditional on the closed menu feeling limiting, and there is no evidence yet.
- yz.2#6 settle rule keyed on provenance: DECLINED. No delegation settle rule exists in any bead or code. Since grammar 50, %a refuses at capture, so no task can carry a %a token to key on. The constraint is moot.
- yz.2#7 drop the bare-%o rewrite: new bob-cli-zi, snoozed until 2027-01-12.
- yz.3#4, yz.4#3, yz.5#2 queued_names flake: the test comes from active epic bob-cli-z0 (5b33adc46), so I added a DISCOVERED ISSUE note on bob-cli-z0.
- yz.3#5 json-outputs cap: +1 on bob-cli-s2.
- yz.3#6 internal parses with the built-in catalog: DECLINED. Epic-caused but verified to have no observable effect. capture_block_ids reads only the body. Record items refuse %o: anyway. The task_types lead probe compares diagnostic codes before and after, so a catalog miss shows on both sides. capture_related was decided explicitly by yz.3.
- yz.3#7 Mac # menu rewrite row: new bob-cli-zj.
- yz.4#2 shell arm: DECLINED, already fixed by 436161413 (shell.rs loads capture.tags).
- yz.4#4 tipped-id docs gap: new bob-cli-zd (verified: alias_tip.rs tips RecordRef).
- yz.7#1 Mac docs at cap: +1 on bob-cli-wt, adding protocol.md.
- yz.2.1's child follow-ups were already triaged by its own lander.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-yz.1](bob-cli-yz.1.md) | Collapse %o and %a into one internal task-tag kind | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-yz.2](bob-cli-yz.2.md) | Grammar 50 — the %o:\<tag\> directive and its retirements | ✓ closed | large | 2026-12-15 | 1 | 0 |
| [bob-cli-yz.3](bob-cli-yz.3.md) | capture.tags configures the tag catalog | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-yz.4](bob-cli-yz.4.md) | The TAGS completion menu, %o; alias, and zsh group | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-yz.5](bob-cli-yz.5.md) | Tags expand as soon as one is unique | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-yz.6](bob-cli-yz.6.md) | Seed capture.tags in the chezmoi bob config | ✓ closed | xsmall | 2026-12-15 | 1 | 1 |
| [bob-cli-yz.7](bob-cli-yz.7.md) | Bob Mac Capture presents tags (grammar ≥ 50) | ✓ closed | medium | 2026-12-15 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yz: %o:&lt;tag&gt; — one capture directive for the task-tag family [closed]"]
    n1["bob-cli-yz.1: Collapse %o and %a into one internal task-tag kind [closed]"]
    n2["bob-cli-yz.2: Grammar 50 — the %o:&lt;tag&gt; directive and its retirements [closed]"]
    n3["bob-cli-yz.2.1: Grammar 50 — the %o:&lt;tag&gt; directive and its retirements (child epic of bob-cli-yz.2) [closed]"]
    n4["bob-cli-yz.2.1.1: TaskTagCatalog and its plumbing, with no behavior change [closed]"]
    n5["bob-cli-yz.2.1.2: The grammar-50 break — %o:&lt;tag&gt; lexer, resolver, typed-order splice, wire [closed]"]
    n6["bob-cli-yz.2.1.3: Edge-case coverage and the mixed-order guard [closed]"]
    n7["bob-cli-yz.2.1.4: Guide docs and the %o:&lt;tag&gt; decision record [closed]"]
    n8["bob-cli-yz.3: capture.tags configures the tag catalog [closed]"]
    n9["bob-cli-yz.4: The TAGS completion menu, %o; alias, and zsh group [closed]"]
    n10["bob-cli-yz.5: Tags expand as soon as one is unique [closed]"]
    n11["bob-cli-yz.6: Seed capture.tags in the chezmoi bob config [closed]"]
    n12["bob-cli-yz.7: Bob Mac Capture presents tags (grammar ≥ 50) [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n3 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n1 -.-> n2
    n2 -.-> n8
    n2 -.-> n9
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n8 -.-> n10
    n8 -.-> n11
    n9 -.-> n10
    n10 -.-> n12
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.1/README.md) | [bob-cli-yz.1](bob-cli-yz.1.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.2.md) | [bob-cli-yz.2](bob-cli-yz.2.md) | 0 |
| [bbugyi200.athena.bob-cli-yz.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.1/README.md) | [bob-cli-yz.2.1.1](bob-cli-yz.2.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.2/README.md) | [bob-cli-yz.2.1.2](bob-cli-yz.2.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.3/README.md) | [bob-cli-yz.2.1.3](bob-cli-yz.2.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.2.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.4/README.md) | [bob-cli-yz.2.1.4](bob-cli-yz.2.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md) | [bob-cli-yz.2.1](bob-cli-yz.2.1.md) | 2 |
| [bbugyi200.athena.bob-cli-yz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.3/README.md) | [bob-cli-yz.3](bob-cli-yz.3.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.4/README.md) | [bob-cli-yz.4](bob-cli-yz.4.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.5/README.md) | [bob-cli-yz.5](bob-cli-yz.5.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.6/README.md) | [bob-cli-yz.6](bob-cli-yz.6.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.7.md) | [bob-cli-yz.7](bob-cli-yz.7.md) | 1 |
| [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) | [bob-cli-yz](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cb3b647`](https://github.com/bobs-org/bob-cli/commit/cb3b647afb4e82dcc5d1435875287702396f4d0a) | refactor(capture): collapse %o and %a into one task-tag kind | [bob-cli-yz.1](bob-cli-yz.1.md) | 2026-12-15 10:53:11 EST |
| bob-cli | [`4f3a34d`](https://github.com/bobs-org/bob-cli/commit/4f3a34d055fe787eb26eecaeb090a441ee716b02) | refactor(capture): thread a TaskTagCatalog through capture parse, completion, rewrite, and the splice | [bob-cli-yz.2.1.1](bob-cli-yz.2.1.1.md) | 2026-12-15 11:52:11 EST |
| bob-cli | [`485f258`](https://github.com/bobs-org/bob-cli/commit/485f2589f554ab41f6fe64c0aea3a6f6c5869bd2) | feat(capture)!: replace %o and %a with one %o:\<tag\> task-tag directive (grammar 50) | [bob-cli-yz.2.1.2](bob-cli-yz.2.1.2.md) | 2026-12-15 13:05:59 EST |
| bob-cli | [`ab27442`](https://github.com/bobs-org/bob-cli/commit/ab27442d45c423d28ebc0dcc1a07b302e38049f5) | feat(capture): guard misplaced %o:\<tag\> directives and cover grammar-50 task-tag edges | [bob-cli-yz.2.1.3](bob-cli-yz.2.1.3.md) | 2026-12-15 14:41:19 EST |
| bob-cli | [`c58ec2e`](https://github.com/bobs-org/bob-cli/commit/c58ec2e33c86f663b3991cfffaf1a3ceb3169bad) | docs(capture): document the %o:\<tag\> directive and record its decision | [bob-cli-yz.2.1.4](bob-cli-yz.2.1.4.md) | 2026-12-15 15:03:36 EST |
| bob-cli | [`a3bef54`](https://github.com/bobs-org/bob-cli/commit/a3bef545ddf50bfd07f14d2bf203ab97950fc049) | fix(capture): name the typed off spelling in %o:on clock conflicts | [bob-cli-yz.2.1](bob-cli-yz.2.1.md) | 2026-12-15 15:54:41 EST |
| bob-cli--plans | [`bob-cli--plans@211f71e`](https://github.com/bobs-org/bob-cli--plans/commit/211f71e32e7657dbd5f2f5ebff97240d8eb35f7d) | chore(plans): mark percent\_o\_grammar\_50 done after bob-cli-yz.2.1 landed | [bob-cli-yz.2.1](bob-cli-yz.2.1.md) | 2026-12-15 15:55:21 EST |
| bob-cli | [`6b7906e`](https://github.com/bobs-org/bob-cli/commit/6b7906e937666ebe1823ded082e2a4ee468cfafa) | feat(capture): open a TAGS completion menu on %o and alias %o; to %o: | [bob-cli-yz.4](bob-cli-yz.4.md) | 2026-12-15 17:59:30 EST |
| bob-cli | [`4361614`](https://github.com/bobs-org/bob-cli/commit/4361614135cdf5c5f0c815c3db330c969e20ae65) | feat(capture): load the %o:\<tag\> catalog from capture.tags | [bob-cli-yz.3](bob-cli-yz.3.md) | 2026-12-15 18:33:25 EST |
| chezmoi | [`chezmoi@07d0b72`](https://github.com/bbugyi200/dotfiles/commit/07d0b721e1a3ae5b9c2a9a58630abc7a8f5e33d6) | feat(bob): seed capture.tags with the six-tag %o: catalog | [bob-cli-yz.6](bob-cli-yz.6.md) | 2026-12-15 19:50:19 EST |
| bob-cli | [`b995d3e`](https://github.com/bobs-org/bob-cli/commit/b995d3e1312034f8d868c9eb0e5b2cdde431467b) | feat(capture): expand %o: tags as soon as one is unique | [bob-cli-yz.5](bob-cli-yz.5.md) | 2026-12-15 20:34:17 EST |
| bob-mac-capture | [`bob-mac-capture@5248f31`](https://github.com/bobs-org/bob-mac-capture/commit/5248f317aa475d4df3ac65f1cea4456796d48c9f) | feat(capture): present the %o:\<tag\> TAGS menu and expand tags (grammar 50) | [bob-cli-yz.7](bob-cli-yz.7.md) | 2026-12-15 22:36:41 EST |
| bob-cli--plans | [`bob-cli--plans@ac39fe3`](https://github.com/bobs-org/bob-cli--plans/commit/ac39fe327eadd3304589a6f9ef0f7e81dd00da2c) | chore(plans): mark the %o:\<tag\> task-tag family epic plan done | [bob-cli-yz](README.md) | 2026-12-15 23:33:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.land][1] | Need the parent link of the phase (stop at the epic, which its own lander closes) | 1 |
| read-by | [agent:bob-cli-yz.3][2] | Check epic phase states to avoid conflicting with concurrent phases | 1 |
| read-by | [agent:bob-cli-yz.4][3] | Check sibling phase states and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.4/README.md

<!-- sase:referenced-by:end -->
