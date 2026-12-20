# Bead: bob-cli-11d.3 — sase: generalized task-attachment import entrypoints

[Bead Pages](../README.md) / [bob-cli-11d](README.md) / bob-cli-11d.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.3` · **Size:** medium
**Created:** 2026-12-20 11:01:39 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

## Description

sase-attachment-import: add host and agent prepare_task_attachment_import entrypoints with per-class content verification (no new runtime dependency), core-decided audience, and synchronous remote confirmation. Move the sase-core CI pin. Existing image entrypoints stay strict and unchanged.

## Notes

[2026-12-20T17:06:04Z · bob-cli-11d.3] Integration for bob-cli-11d.6 — sase.bead.attachments.task_import exports prepare_task_attachment_import and prepare_agent_task_attachment_import with keyword-only expected_kind, plus upload_prepared_task_attachment and confirm_prepared_task_attachment. TaskImageSourceProvenance (alias TaskAttachmentSourceProvenance) accepts purpose="task_mirror". Pass explicit destination and candidate_name including extension for text, SVG and AAC. Continue catching TaskImageImportError and subclasses. Read prepared.mime_type and prepared.wire directly. Only decoded rasters carry dimensions. Public cap refusal uses over_cap. Real Git tests verify host and agent public/private MP4 bytes.

## Dependencies

- **Depends on:** [bob-cli-11d.1](bob-cli-11d.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11d.6](bob-cli-11d.6.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.3/README.md) | [bob-cli-11d.3](bob-cli-11d.3.md) | 0 |
