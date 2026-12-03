# Bead: bob-cli-tu.2 — bob records tidy restamps date-colon notes

[Bead Pages](../README.md) / [bob-cli-tu](README.md) / bob-cli-tu.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jo](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jo.md) · **Assignee:** `bob-cli-tu.2` · **Size:** medium
**Created:** 2026-12-03 13:32:03 EST
**Plan:** [202612/stamped\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/stamped_record_notes.md)

## Description

tidy-restamp: teach tidy (and therefore nightly) to rewrite legacy date-colon `## Notes` bullets in dated albums to the canonical lead, with additive JSON and human reporting, verification, tests, and docs.

## Notes

[2026-12-03T21:28:57Z · bob-cli-tu.2--4] Verification update: cargo test --lib restamp, the focused records tidy CLI test, both nightly assertion tests, and just fmt pass. The justfile has no fix recipe. The required sase tool run check passes Clippy but fails in the bob-obsidian lib test target with seven unrelated failures: two Gap Notes catalog/completion tests and five album snapshot/edition tests owned by active work. The earlier nightly assertion failures caused by this phase are corrected and pass. Keeping this phase open until the shared check is green; epic-symbol cleanup and close remain pending.

## Dependencies

- **Depends on:** [bob-cli-tu.1](bob-cli-tu.1.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tu.3](bob-cli-tu.3.md) ◐ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tu.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tu.2.md) | [bob-cli-tu.2](bob-cli-tu.2.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3d1908e`](https://github.com/bobs-org/bob-cli/commit/3d1908e6fad4bfd92e83a79b440a693e3e088235) | feat(records): tidy restamps date-colon notes | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 15:25:18 EST |
| bob-cli | [`1d4b7e0`](https://github.com/bobs-org/bob-cli/commit/1d4b7e0d09c49a8a253dfb9b3c8a93884ef28805) | test(records): assert restamp diff bullet prefixes | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 15:36:24 EST |
| bob-cli | [`369985d`](https://github.com/bobs-org/bob-cli/commit/369985d592612595a4bda528ed954ba30c5938e7) | test(records): trim tidy commit subject output | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 15:50:45 EST |
| bob-cli | [`4840038`](https://github.com/bobs-org/bob-cli/commit/48400385ccca455f3d23aeeb147961a6d321f850) | fix(check): clear clippy blockers and align nightly assertions | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 16:31:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tu.2--1][1] | Need the phase scope, design file, notes, and epic decision constraints | 1 |
| read-by | [agent:bob-cli-tu.2--3][1] | Need current phase scope and close requirements before resolving its epic symbols | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tu.2.md

<!-- sase:referenced-by:end -->
