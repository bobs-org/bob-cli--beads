# Bead: bob-cli-sd.6.1 — Ship bob task relate through capture's shared relation planner

[Bead Pages](../README.md) / [bob-cli-sd.6](bob-cli-sd.6.md) / bob-cli-sd.6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.md) · **Assignee:** `bob-cli-sd.6.1.land`
**Created:** 2026-12-01 11:39:49 EST · **Closed:** 2026-12-01 16:30:41 EST
**Plan:** [202612/task\_relate.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_relate.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_relate.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_relate.md

<!-- sase:links:end -->

## Description

Complete bob-cli-sd.6 with a transactional task relate command whose note bytes and relation JSON match equivalent capture gestures.

## Notes

[2026-12-01T20:00:47Z · bob-cli-sd.6.1.land] LANDING REVIEW at c56a1203: read epic and both children in full (bridge notes 1-2, command note 1), linked plan, governing decisions, and commits 39fb71cb/c56a1203. Both phases are closed but epic is not ready. Remaining epic-owned defects: TaskLocator::parse accepts target:tgt|duplicate and target:tgt||duplicate, and encode_relation_draft embeds the suffix as capture label/hide syntax; an isolated installed grammar-40 capture dry-run of that exact encoded draft produced cancel_effect=cancelled with configured duplicate despite no explicit label. This is parser-level evidence plus current-source tracing; installed bob lacks task relate, so current-build command regressions are still required. Source note names outside the route alphabet (spaces, plus, Unicode, nested paths, .md spelling) cannot be safely encoded as @route+id; quoting alone is not accepted by parse_sub_bullet_route_token, while the existing quoted-source test only compares the string. Human print_report ignores CaptureWarning::Text JSON strings, prints the full live success rendering even after apply refusal, and omits deferred/recovery guidance. Help emits literal backslashes around starts after. Required command lifecycle tests (held lock, pre-sync failure, deterministic retry/timeout and partial apply) and moving cancel/complete command parity plus reconcile no-op remain absent. Plan a single medium repair tale that finishes this landing itself; do not close yet.

[2026-12-01T20:01:26Z · bob-cli-sd.6.1.land] FOLLOW-UP TRIAGE AND INTEGRATION: Neither child has a PROPOSED FOLLOW-UP entry; no distinct unrelated follow-up was discovered, so no task was created, corroborated, attached, or declined. All review findings recorded above are caused by this epic and stay in its repair tale. Reviewed non-epic changes from plan baseline c0f1db2a through c56a1203: parent moving-close ordering/final report repair 8df1f580 is already inherited by the adapter; ca6cc4f1/48f51a6b update shared task-child classification/anatomy; c72086cb/a1668b17/ee2dd35e change clip placement and additive preview rows; b3967e9d changes default-fit reporting; d96ba06a is unrelated PDF diagnostics. The adapter already calls the shared planner/serializer, so no copied transformation must be replaced and no new preview_rows field is required in the MD9 relation envelope. Preserve these changes and verify parity against the integrated tree. Fetched origin: HEAD and origin/master are both c56a1203, no PR/base drift. epic-symbols is empty for bob-cli-sd.6.1 and bob-cli-sd.6; this checkout has no just symvision recipe. No current-build test suite has been run in this review: source defects require repair first. The tale must run all acceptance gates and close bob-cli-sd.6.1 and then only its parent phase bob-cli-sd.6, leaving bob-cli-sd to its own land agent.

[2026-12-01T21:30:41Z · bob-cli-sd.6.1.land--1] LANDING VERIFIED on the integrated tree. just check passed (fmt, clippy with the repo deny gates, cargo test --workspace --no-fail-fast: lib 8620 passed / 0 failed, CLI 4497 passed / 0 failed, remaining binaries green). just docs-check passed (strict Zensical build, published URLs, offline lychee, first-day tutorial, CLI media determinism, 449 docs unit tests). Landing repairs: invalid endpoint block IDs refuse with relate_invalid_block_id and leave notes/journals/state untouched; production relate uses the crate-internal typed planner path so source names with spaces, +, Unicode, nested paths, and .md no longer go through @route+id; human reports distinguish preview, completed, unchanged, refused, and partial, including CaptureWarning::Text; help and generated docs use a copyable "starts after" example; CLI coverage includes lock, pre-sync, invalid IDs, moving cancel/complete vs capture, reconcile dry-run, and relate --label completion that omits hidden labels while still accepting them when typed. Also rustfmt'd leftover clip-resolver files and removed unused clip-placement helpers so the gate is green. sase bead epic-symbols is empty for bob-cli-sd.6.1 and bob-cli-sd.6. Closing this epic then only parent phase bob-cli-sd.6; containing epic bob-cli-sd stays for its land agent.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.land.md) | [bob-cli-sd.6.1](bob-cli-sd.6.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7963364`](https://github.com/bobs-org/bob-cli/commit/79633645cceb0b8933811dfab8827f936bbe63af) | fix(tasks): repair task relate input, reporting, and landing tests | [bob-cli-sd.6.1](bob-cli-sd.6.1.md) | 2026-12-01 16:47:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.6.1.land--1][1] | nested landing close: inspect epic and children before close | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.6.1.land.md

<!-- sase:referenced-by:end -->
