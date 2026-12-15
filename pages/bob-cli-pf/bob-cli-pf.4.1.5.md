# Bead: bob-cli-pf.4.1.5 — Public entry points and YAML return

[Bead Pages](../README.md) / [bob-cli-pf.4.1](bob-cli-pf.4.1.md) / bob-cli-pf.4.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pf.4` · **Assignee:** `bob-cli-pf.4.1.5` · **Size:** medium
**Created:** 2026-11-22 23:01:42 EST · **Closed:** 2026-11-23 02:05:37 EST
**Plan:** [202611/property\_editor\_core.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/property_editor_core.md)

## Description

entrypoints-yaml: wire the plus chord, palette and Command Mode, drawer actions, public API, species hand-offs, and the props YAML excursion with Done return.

## Notes

[2026-11-23T07:05:37Z · bob-cli-pf.4.1.5] entrypoints-yaml done: + arm, edit-note-properties palette + CM surface row, drawer key/add/edit-all hook, openPropertyEditor API, species hand-offs, kind:props YAML excursion with Done return. Verified: build ok, validate ok, 19+3 new tests pass, 147 related pass, full suite 8965/8972 (2 perf flakes pass in isolation on base and tree), bob plugins sync copied, epic-symbols clean

## Dependencies

- **Depends on:** [bob-cli-pf.4.1.4](bob-cli-pf.4.1.4.md) ✓ · ⧖ 2026-11-22
- **Blocks:** [bob-cli-pf.4.1.6](bob-cli-pf.4.1.6.md) ✓ · ⧖ 2026-11-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-pf.4.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-pf.4.1.5/README.md) | [bob-cli-pf.4.1.5](bob-cli-pf.4.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@5455076`](https://github.com/bobs-org/bob-plugins/commit/54550765ee461e8979fe10f6fc6ac3f9a276ede5) | feat(property-editor): wire public entry points and props YAML return | [bob-cli-pf.4.1.5](bob-cli-pf.4.1.5.md) | 2026-11-23 02:06:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-pf.4.1.5][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-pf.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.4.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pf.land/README.md

<!-- sase:referenced-by:end -->
