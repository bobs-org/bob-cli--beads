# Bead: bob-cli-15m.1.2 — Descriptions and the ask flag on the capture lanes

[Bead Pages](../README.md) / [bob-cli-15m.1](bob-cli-15m.1.md) / bob-cli-15m.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.2` · **Size:** medium
**Created:** 2026-12-23 23:46:40 EST · **Closed:** 2026-12-24 05:27:49 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

## Description

capture: send descriptions, needs_description, and did_you_mean on capture-complete label rows, label_description on task rows, and warnings for undescribed labels in capture and task relate, with before-and-after bench numbers. Additive only.

## Notes

[2026-12-24T10:27:31Z · bob-cli-15m.1.2] Contract for the later phases (additive; every schema_version stays 1).

Label rows in capture-complete: `description`, or `undescribed: true` for a visible label in use that has no sentence. The typed row adds `needs_description: true` when its label is New, whatever the pipe count, and `did_you_mean {label, key, replacement, hide_replacement, reason: inverse|start|near, flips_direction?}` when an existing label is close. `flips_direction: true` means the link must also change between ~ and ~~. A suggestion this source would refuse is dropped, except a flipping one, which starts from the other task. The typed row still never sets `configured`.

Task rows with `existing_label`, and `relation_updates[]`, carry `label_description`.

Warnings are `{code, label, message}`, one per label per batch, listed after the effect warnings: `relation_label_undescribed` (New) and `relation_label_missing_description` (in use, visible). `||` on a label anywhere in the draft exempts it for the whole draft. An unreadable journal or catalog gives a plain warning and never blocks.

For enforce: `undescribed_label_warnings` in src/native/capture/label_facts.rs runs in plan_capture_batch_inner before anything is staged, so the New arm is the place to refuse. `OneOffForm::Hide` marks `bob task relate`, whose label takes no pipes. A New verdict is exact: it is checked against the capture's own vault walk, not the 60 s catalog snapshot. Test helper: `describe_relation_labels(vault, labels)` in tests/cli/support.rs. Fixtures in relations_cancel, relations_complete, relations_dependents, relations, and note_bullets_compose already describe their labels.

Bench (athena, 40 interleaved runs, p95 before -> after): label menu 56.8 -> 44.8 ms; dry run with a label in use 57.1 -> 60.2; new label 59.3 -> 64.4; described label 61.7 -> 58.5; one-off 97.5 -> 73.8. No Mac run was made. Table in docs/develop/capture-performance.md; new bench_capture lanes complete-relation-label and dry-run-relation-label.

[2026-12-24T10:27:49Z · bob-cli-15m.1.2] Label rows, task rows, and relation_updates carry label sentences; the typed row asks with needs_description and did_you_mean; capture, project rows, and bob task relate warn once per undescribed label. Tests show hand-written links, bob task reconcile, recurring tasks, and meeting notes never warn. Verified on base 3ba71d0b8: sase tool run check passed (run 4f3cefccad062c5ab86b03c8dba64428) and just docs-check passed; just check-scripts passed on the earlier base abfa8a940. Bench gate passed: largest p95 rise 9% (new label, 59.3 to 64.4 ms); athena only, no Mac run. The first version failed that gate at +57%, so labels are now settled from the last vault scan.

## Dependencies

- **Depends on:** [bob-cli-15m.1.1](bob-cli-15m.1.1.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15m.1.5](bob-cli-15m.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.2/README.md) | [bob-cli-15m.1.2](bob-cli-15m.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a348962`](https://github.com/bobs-org/bob-cli/commit/a34896292b41d0d81e4152ff3fa01350a503293b) | feat(relations): show label descriptions in capture and warn without one | [bob-cli-15m.1.2](bob-cli-15m.1.2.md) | 2026-12-24 05:29:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15m.1.2][1] | Check for changes and existing notes before adding phase notes | 3 |
| read-by | [agent:bob-cli-15m.1.7][2] | Check what earlier phases landed and noted | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.7/README.md

<!-- sase:referenced-by:end -->
