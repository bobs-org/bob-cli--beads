# Bead: bob-cli-ur.3 — Schema Card authoring, then bob requires a description on every new field

[Bead Pages](../README.md) / [bob-cli-ur](README.md) / bob-cli-ur.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ht](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ht.md) · **Assignee:** `bob-cli-ur.3` · **Size:** medium
**Created:** 2026-12-06 03:36:48 EST · **Closed:** 2026-12-06 07:31:27 EST
**Plan:** [202612/described\_album\_fields.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md)

## Description

schema_card: add the required Description input to Add field, rename How to choose, mark and count undescribed fields, make the Track Card ghost actually open the Schema Card, deploy, then land the bob-cli ! flip refusing undescribed field.add.

## Notes

[2026-12-06T12:16:12Z · bob-cli-ur.3] PROPOSED FOLLOW-UP: bob-plugins scripts/test-editor-update-cpu-performance.cjs expanded-workload budget is load-sensitive on apollo (typing 56.78ms/op vs 47.5, then isolated cursor+scroll 36.70 vs 34.5). Reproduced after npm ci on an otherwise green 11402-pass unit suite; unrelated to Schema Card. Do not weaken the gate.

[2026-12-06T12:31:07Z · bob-cli-ur.3] PROPOSED FOLLOW-UP: just check still fails apollo pandoc 3.1.3 commonmark_x+alerts (17 lib + 5 CLI snapshot/meeting/ref tests). Identical to bob-cli-ul; report-not-fix. fmt and clippy passed; album update unit + CLI field.add tests passed.

[2026-12-06T12:31:27Z · bob-cli-ur.3] Schema Card authoring deployed (ledger-tools 1.187.7): required Description on Add field, How-to-choose renamed, field marks + combined undescribed chip, Track Card ghost opens via host albumSchemaOpenFieldDescription, no-early-error. Plugin unit 11402 pass; docs:check pass; writer e2e with BOB_BIN complete (bob-cli-un e2e warning-as-error fix noted there). bob-cli ! flip: omitted field.add refuses field_description_required; explicit null still adds; inverses apply. 61 album-update unit tests pass; CLI field.add tests pass including omitted refusal. just check: fmt+clippy pass; remaining 17 lib + 5 CLI failures are bob-cli-ul pandoc 3.1.3 commonmark_x+alerts. Editor CPU perf flake recorded as follow-up. Memory left for backfill. epic-symbols: none.

## Dependencies

- **Depends on:** [bob-cli-ur.1](bob-cli-ur.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ur.5](bob-cli-ur.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ur.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.3/README.md) | [bob-cli-ur.3](bob-cli-ur.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b978bd0`](https://github.com/bobs-org/bob-cli/commit/b978bd0d74f8a8b0681ae77c8d69a479b15978f2) | feat(albums)!: require a description on every new album field | [bob-cli-ur.3](bob-cli-ur.3.md) | 2026-12-06 07:34:07 EST |
| bob-plugins | [`bob-plugins@e71130c`](https://github.com/bobs-org/bob-plugins/commit/e71130c0df576475c8efc622a499a0be85599215) | feat(bob-ledger-tools): author field descriptions in the Schema Card | [bob-cli-ur.3](bob-cli-ur.3.md) | 2026-12-06 07:34:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.3][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-ur.5][2] | Need Schema Card phase acceptance details for this phase's hand-off | 1 |
| read-by | [agent:bob-cli-ur.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
