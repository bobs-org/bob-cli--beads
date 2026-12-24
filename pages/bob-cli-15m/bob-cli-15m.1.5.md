# Bead: bob-cli-15m.1.5 — Mac relation card rows, naming question, and hover text

[Bead Pages](../README.md) / [bob-cli-15m.1](bob-cli-15m.1.md) / bob-cli-15m.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.5` · **Size:** medium
**Created:** 2026-12-23 23:46:41 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

## Description

mac: give the Mac relation card 48-point two-line rows and the naming question, handle an undescribed label typed straight into a draft, and show meanings on hover in the preview line and the already-linked badge.

## Notes

[2026-12-24T11:28:01Z · bob-cli-15m.1.5] PROPOSED FOLLOW-UP: Mac relation rename skips labels in multi-task drafts — finishRelationLabelRename (CapturePanelModel.swift) rewrites the open draft from parse.relations only, but bob files a multi-item draft's relations under items[].relations and omits the top-level key (see Tests/Fixtures/relation-describe-parse-list.json), so the draft keeps the old label after a rename. Found by reading the code, not reproduced in the app; it predates this phase.

[2026-12-24T11:28:06Z · bob-cli-15m.1.5] PROPOSED FOLLOW-UP: bob debug build panics on a relation capture into a named parent — `bob capture -d -f json -- "Note @tasks+owner ~tasks:source"` in a scratch vault hits debug_assert "sub-bullet parent missing in post-state" at src/native/capture/plan.rs:8852 (from 00d49417e). The release build answers normally, so either the assertion or the planned parent is wrong.

## Dependencies

- **Depends on:** [bob-cli-15m.1.2](bob-cli-15m.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15m.1.6](bob-cli-15m.1.6.md) ◐ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15m.1.5.md) | [bob-cli-15m.1.5](bob-cli-15m.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f2189e9`](https://github.com/bobs-org/bob-mac-capture/commit/f2189e9563d1c39187dbbedbe3b6bcadf4d2ac3f) | feat(capture): show what relation labels mean and ask about new ones | [bob-cli-15m.1.5](bob-cli-15m.1.5.md) | 2026-12-24 08:23:22 EST |
