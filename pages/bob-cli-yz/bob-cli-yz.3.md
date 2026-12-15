# Bead: bob-cli-yz.3 — capture.tags configures the tag catalog

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.3` · **Size:** medium
**Created:** 2026-12-15 09:46:47 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-catalog-config: feat(capture). A lenient per-entry capture.tags loader that drives menu membership, order, descriptions, and accelerators; the built-ins always parse; Bob-written and type-colliding names are refused; edge #<configured-tag> type refusals teach %o:<tag>; docs/configuration.md.

## Notes

[2026-12-15T20:31:23Z · bob-cli-yz.2.1.land] DISCOVERED ISSUE (guidance, from bob-cli-yz.2.1.1 PROPOSED FOLLOW-UP note #1, triaged by the bob-cli-yz.2.1 land agent): the capture.tags loader must replace TaskTagCatalog::builtin() at six production construction lines on master c58ec2e33, not the four the grammar-50 plan named: src/native/capture_parse.rs:147, src/native/capture/plan.rs:303 (strict + dry run), src/native/capture_complete/engine.rs:369, src/native/capture_complete/directives.rs:50 (directive request) AND :126 (snooze_refusal), and src/native/capture_rewrite.rs:547. src/native/capture_related/draft.rs:58 passes task_tags: None (built-in) — decide whether capture-related should read the loaded catalog too; no effect today because task-tag spans do not feed related matching.

## Dependencies

- **Depends on:** [bob-cli-yz.2](bob-cli-yz.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.5](bob-cli-yz.5.md) ◐ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-yz.6](bob-cli-yz.6.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.3/README.md) | [bob-cli-yz.3](bob-cli-yz.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.2.1.land][1] | Check yz.3 state to route catalog-loader construction-line guidance | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.2.1.land/README.md

<!-- sase:referenced-by:end -->
