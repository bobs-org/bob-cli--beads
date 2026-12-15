# Bead: bob-cli-tu.2 — bob records tidy restamps date-colon notes

[Bead Pages](../README.md) / [bob-cli-tu](README.md) / bob-cli-tu.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jo](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jo.md) · **Assignee:** `bob-cli-tu.2` · **Size:** medium
**Created:** 2026-12-03 13:32:03 EST · **Closed:** 2026-12-03 17:24:56 EST
**Plan:** [202612/stamped\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/stamped_record_notes.md)

## Description

tidy-restamp: teach tidy (and therefore nightly) to rewrite legacy date-colon `## Notes` bullets in dated albums to the canonical lead, with additive JSON and human reporting, verification, tests, and docs.

## Notes

[2026-12-03T21:28:57Z · bob-cli-tu.2--4] Verification update: cargo test --lib restamp, the focused records tidy CLI test, both nightly assertion tests, and just fmt pass. The justfile has no fix recipe. The required sase tool run check passes Clippy but fails in the bob-obsidian lib test target with seven unrelated failures: two Gap Notes catalog/completion tests and five album snapshot/edition tests owned by active work. The earlier nightly assertion failures caused by this phase are corrected and pass. Keeping this phase open until the shared check is green; epic-symbol cleanup and close remain pending.

[2026-12-03T22:19:59Z · bob-cli-tu.2] PROPOSED FOLLOW-UP: Fix the clean-base Clippy failure in host_catalog transactional removals — sase tool run check (run 6e21fb50ec6a4b67ae2987572991f667) on untouched base 6d5b2c49dd26afd607380b93d6b5bc30db6c35ba passed formatting but failed before tests at src/native/host_catalog/txn.rs:945: clippy::redundant_closure rejects .map_err(|message| changed_after_planning(message)). git blame attributes it to 6d5b2c49 (feat(host-catalog): add guarded transactional removals), outside this phase; use .map_err(changed_after_planning). No bead matched the redundant closure search. This clean-base failure does not block phase closure per the launch instructions.

[2026-12-03T22:24:56Z · bob-cli-tu.2] Confirmed the implementation already landed in 3d1908e6 with follow-up fixes 1d4b7e0d, 369985d5, and 48400385; no additional source changes were needed. Reviewed stamp classification, preservation rules, dated-album gating, additive schema-v1 reporting, transaction verification, docs, and single-commit/idempotence coverage. On clean base 6d5b2c49: cargo test --lib --test cli -- tidy nightly passed (44 lib + 30 CLI); cargo test --lib --test cli -- restamp docs_reference passed (10 lib + 13 CLI); just docs-check passed (449 documentation tests, one optional font test skipped). Required sase tool run check passed formatting but stopped at the unrelated host_catalog/txn.rs:945 Clippy redundant-closure failure, recorded as PROPOSED FOLLOW-UP with exact base and run evidence. sase bead epic-symbols bob-cli-tu.2 reports no entries. Only this phase is closed; parent and other phases remain untouched.

## Dependencies

- **Depends on:** [bob-cli-tu.1](bob-cli-tu.1.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tu.3](bob-cli-tu.3.md) ✓ · ⧖ 2026-12-03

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
| read-by | [agent:bob-cli-tu.2--4][1] | Verify the corrected gate-status note and phase status | 3 |
| read-by | [agent:bob-cli-tu.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tu.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md

<!-- sase:referenced-by:end -->
