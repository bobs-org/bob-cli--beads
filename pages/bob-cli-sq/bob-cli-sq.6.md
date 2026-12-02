# Bead: bob-cli-sq.6 — Link-line and wire marks plus the relation wrap fix

[Bead Pages](../README.md) / [bob-cli-sq](README.md) / bob-cli-sq.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.71.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.71.linker.w0.md) · **Assignee:** `bob-cli-sq.6` · **Size:** medium
**Created:** 2026-12-01 11:51:31 EST · **Closed:** 2026-12-01 16:53:44 EST
**Plan:** [202612/task\_anatomy\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_anatomy_marks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:2c592b771189c17153b5a0c9 | attached via sase artifact create --bead |
| related | file:explicit:8f5b2d82227cc54e784a9407 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

link-marks: draw per-kind link and wire glyphs and drop the chip widgets' label emoji under the gate. Fix the orphan-dot relation wrap in both toggle states. Prove the screenshot task end to end and publish before/after screenshots as artifacts.

## Notes

[2026-12-01T21:52:55Z · bob-cli-sq.6] Before/after screenshots of the reference screenshot task (verbatim bob.md ^ranked-task-links, real Obsidian on athena, gate off = before, gate on = after). Light Live Preview: before file:explicit:8f5b2d82227cc54e784a9407, after file:explicit:2c592b771189c17153b5a0c9. Light Reading: before file:explicit:7d28103677eb4486d0d2c15b, after file:explicit:239978f1e60b6dc05d195bb7. Dark Live Preview: before file:explicit:baa9320ac7e1687f36496b90, after file:explicit:d1aeed2df89803dc29b4a21b. Dark Reading: before file:explicit:8c4522c3b20e3fc6303d3f05, after file:explicit:76c59dab681a5cdcb144fd92. All-roles sheet (gate on): light LP file:explicit:1c04fcd4a1e0f0ed61135fd5, light Reading file:explicit:778444357a2e42080d8ce6e3, dark LP file:explicit:02c34d5657b2de129397af41, dark Reading file:explicit:584e28b40a8c281ac8fca4b5. View with sase artifact open <ref>.

[2026-12-01T21:53:09Z · bob-cli-sq.6] PROPOSED FOLLOW-UP: Reading-view LINKS/LINKED FROM and BLOCKS chips never decorate in real Obsidian — the async post-processors renderRelationChipsIn (282) and renderBlocksChipsIn (281) build a chip model with chips but never reach relationDecorateReadingRow/blocksDecorateReadingRow on the live render (calling renderRelationChipsIn by hand on the same section element does decorate). The sync dependency renderer (280) works. Reproduced on the untouched b3c3bfc3 baseline; the link-marks Reading label is wired into all three and shows on Depends-On rows today.

[2026-12-01T21:53:17Z · bob-cli-sq.6] PROPOSED FOLLOW-UP: taskAnatomyForestForDoc (264-plugin-task-anatomy-model.js) calls doc.toString() and compares the whole source string on every call, even for a cached immutable CodeMirror Text — the marks layer now caches one model per doc version (taskAnatomyMarkModelForDoc), but other forest callers still pay a full serialisation per call; trust CM6 Text identity in the forest cache too.

[2026-12-01T21:53:27Z · bob-cli-sq.6] PROPOSED FOLLOW-UP: scripts/test-editor-update-cpu-performance.cjs cursor budget (14 ms) still fails on clean HEAD b3c3bfc3 (best 14.53/14.70 ms) as already proposed on bob-cli-sq.5; with link-marks it measures 14.27–14.84 ms best (no regression; selection-only updates now skip rebuilds unless the revealed lines change).

[2026-12-01T21:53:44Z · bob-cli-sq.6] link-marks landed in bob-plugins (bob-ledger-tools) + bob-cli docs. Six per-kind link glyphs (chain, ↗, brick, ↙, reroute, ring-node fork) with origin ink tiers and the wire envelope paint the marker slot in Live Preview and Reading view; chip labels wrap their emoji in .bob-link-label-emoji, hidden only on anatomy link rows under body.bob-task-anatomy-marks; raw link lines and the wire alias hide their leading emoji at rest (lowest-precedence replace, so chip widgets always win); Reading view gets the same quiet label (280/281/282). Relation wrap fix (always on): .cm-line .bob-dep-row max-width calc(100% - 1.5em) — label now shares the marker line with the gate on and off. Also fixed: Reading log-header emoji wrap (no <p> in tight lists), a stray native dot under the drawer tray in Reading view, and per-doc-version mark model caching. Verified: real Obsidian look-e2e on athena 8/8 PASS (all-roles sheet + verbatim screenshot task, light/dark × LP/Reading: dots only on the req note and Notes note, no dot on LINKED FROM/log headers/log rows, ↙ glyph and `linked from` on one line, no duplicate emoji, stroke within 5% of the diamond, ink-contrast ladder link-authored > log-header > link-generated > link-frozen > log-entry, caret reveal, toggle-off restore, bytes unchanged); npm test unit 10810/0 fail (only the pre-existing cursor CPU budget perf test fails, same on clean HEAD); just docs-check and npm run docs:check pass; bob plugins sync deployed. Before/after screenshots published as artifacts (see note).

## Dependencies

- **Depends on:** [bob-cli-sq.5](bob-cli-sq.5.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sq.7](bob-cli-sq.7.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sq.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.6/README.md) | [bob-cli-sq.6](bob-cli-sq.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c1cc6eb`](https://github.com/bobs-org/bob-cli/commit/c1cc6eb30e48a838f1240d8f1c3cc41a9cc16172) | docs(task-anatomy): document link and wire mark geometry | [bob-cli-sq.6](bob-cli-sq.6.md) | 2026-12-01 16:55:15 EST |
| bob-plugins | [`bob-plugins@38f5880`](https://github.com/bobs-org/bob-plugins/commit/38f5880cc97ed1a9e78156d02d27dce680fd9dbd) | feat(bob-ledger-tools): add task anatomy link and wire marks | [bob-cli-sq.6](bob-cli-sq.6.md) | 2026-12-01 16:56:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sq.6][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.6/README.md

<!-- sase:referenced-by:end -->
