# Bead: bob-cli-11d.3 — sase: generalized task-attachment import entrypoints

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.3` · **Size:** medium
**Created:** 2026-12-20 11:01:39 EST · **Closed:** 2026-12-20 12:43:14 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

sase-attachment-import: add host and agent prepare_task_attachment_import entrypoints with per-class content verification (no new runtime dependency), core-decided audience, and synchronous remote confirmation. Move the sase-core CI pin. Existing image entrypoints stay strict and unchanged.

## Notes

[2026-12-20T17:06:04Z · bob-cli-11d.3] Integration for bob-cli-11d.6 — sase.bead.attachments.task_import exports prepare_task_attachment_import and prepare_agent_task_attachment_import with keyword-only expected_kind, plus upload_prepared_task_attachment and confirm_prepared_task_attachment. TaskImageSourceProvenance (alias TaskAttachmentSourceProvenance) accepts purpose="task_mirror". Pass explicit destination and candidate_name including extension for text, SVG and AAC. Continue catching TaskImageImportError and subclasses. Read prepared.mime_type and prepared.wire directly. Only decoded rasters carry dimensions. Public cap refusal uses over_cap. Real Git tests verify host and agent public/private MP4 bytes.

[2026-12-20T17:42:10Z · bob-cli-11d.3] PROPOSED FOLLOW-UP: Restore SASE TUI startup budget on master — test_tui_app_import_stays_under_startup_budget fails with 11,907,433 normalized bytes vs 11,896,376 on both clean 31a0164cc4 and this phase. tools/tui_import_closure --diff confirms 0 bytes and 0 modules added. The importer is absent from startup. No matching bob-cli task found.

[2026-12-20T17:42:17Z · bob-cli-11d.3] PROPOSED FOLLOW-UP: Fix SASE macro terminology on master — test_macro_string_literals_avoid_xprompt_terms fails on clean 31a0164cc4 and check 7a03342851f7fb0e9fd426a6a78bfc90. Clean rerun with --showlocals identifies the %xprompts_enabled:false literal in tests/test_directive_edit.py. No matching bob-cli task found.

[2026-12-20T17:42:24Z · bob-cli-11d.3] PROPOSED FOLLOW-UP: Existing bob-cli-jn still reproduces — in both clean SASE 31a0164cc4 and this phase, test_publication_without_target_warns_but_keeps_primary_successful fails because Rich breaks the long repository path in the warning.

[2026-12-20T17:42:30Z · bob-cli-11d.3] PROPOSED FOLLOW-UP: Investigate flaky SASE AXE test_run_configured_chop_once_records_unresolved_secret_as_check_error — full check 7a03342851f7fb0e9fd426a6a78bfc90 reported skipped vs check_error under 14 workers. Passed on clean 31a0164cc4 and all 19 tests in test_axe_chop_runner_script.py passed on the unchanged phase tree. No matching bob-cli task found.

[2026-12-20T17:43:14Z · bob-cli-11d.3] Implemented host and agent task-mirror imports in SASE, pinned source core 50ef7144d8703e524fb4bb2518e7650d7f44da0a and documented the API. Verified 87 importer tests including real Git remote bytes for both audiences, legacy restrictions, credential refusal before CAS, prior publish refusals, and no over-cap or queued fallback. Ten generated FFmpeg samples passed. All 1,044 bindings available. sase tool run check 7a03342851f7fb0e9fd426a6a78bfc90 passed all lint and docs stages, then 68,340 tests passed, 24 skipped, 4 failed. Three failures reproduced identically on clean 31a0164cc4 and the remaining AXE test passed on both trees and with its 19-test module. Follow-ups recorded, git diff --check clean, no --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-11d.1](bob-cli-11d.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.6](bob-cli-11d.6.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.3/README.md) | [bob-cli-11d.3](bob-cli-11d.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11d.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-11d.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11d.land.md

<!-- sase:referenced-by:end -->
