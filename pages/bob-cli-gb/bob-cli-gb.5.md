# Bead: bob-cli-gb.5 — bob-cli: capture keeps #off/#on at item edges as tags, never type markers

[Bead Pages](../README.md) / [bob-cli-gb](README.md) / bob-cli-gb.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.31.linker.w0` · **Assignee:** `bob-cli-gb.5` · **Size:** small
**Created:** 2026-11-02 17:38:45 EST · **Closed:** 2026-11-02 20:09:16 EST
**Plan:** [202611/off\_on\_tags\_and\_offclock\_areas.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/off_on_tags_and_offclock_areas.md)

## Description

capture-clock-tags: reserve the clock spellings in the capture parser and editor scanner, refuse them as type names, teach the existing-task error, and record the narrow sigil exception.

## Notes

[2026-11-03T01:09:16Z · bob-cli-gb.5] Implemented reserved edge clock tags, existing-task refusal, type-name validation, completion filtering, docs, and authorized decision memory; just check passed.

## Dependencies

- **Depends on:** [bob-cli-gb.1](bob-cli-gb.1.md) ✓ · ⧖ 2026-11-02
- **Blocks:** [bob-cli-gb.8](bob-cli-gb.8.md) ✓ · ⧖ 2026-11-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-gb.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-gb.5/README.md) | [bob-cli-gb.5](bob-cli-gb.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`15d18e9`](https://github.com/bobs-org/bob-cli/commit/15d18e90c46ea3a369998edce44b270d40689f04) | feat(capture): reserve clock tags from type markers | [bob-cli-gb.5](bob-cli-gb.5.md) | 2026-11-02 20:10:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gb.5][1] | Check whether prior phase notes record unfinished work | 2 |
| read-by | [agent:bob-cli-gb.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md

<!-- sase:referenced-by:end -->
