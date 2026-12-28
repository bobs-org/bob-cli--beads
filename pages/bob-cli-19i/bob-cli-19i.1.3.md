# Bead: bob-cli-19i.1.3 — Bob Mac Capture paints the REF mark

[Bead Pages](../README.md) / [bob-cli-19i.1](bob-cli-19i.1.md) / bob-cli-19i.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.md) · **Assignee:** `bob-cli-19i.1.3` · **Size:** small
**Created:** 2026-12-28 11:12:58 EST
**Plan:** [202612/ref\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md)

## Description

mac: give the ref tier its color in the idle agenda's s mark, with tests and a verified macOS CI run.

## Notes

[2026-12-28T16:44:00Z · bob-cli-19i.1.3] PROPOSED FOLLOW-UP: Fix CaptureRecordTests.testGeneratedRecordParseFixturesHaveDisjointSpans on Swift 6.4 Linux — in bob-mac-capture Tests/CaptureCoreTests/CaptureRecordTests.swift:149, fixtureURL(".").deletingLastPathComponent() resolves to Tests/ instead of Tests/Fixtures/ under swift-6.4-RELEASE Foundation on Linux because appendingPathComponent(".") normalizes away "."; fails with 0 fixtures found on untouched base code.

## Dependencies

- **Blocks:** [bob-cli-19i.1.5](bob-cli-19i.1.5.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19i.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.1.3.md) | [bob-cli-19i.1.3](bob-cli-19i.1.3.md) | 0 |
