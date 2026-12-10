# Bead: bob-cli-wc.7 — Bob Mac Capture record\_ref and record\_section rows, spans, tip, and preview

[Bead Pages](../README.md) / [bob-cli-wc](README.md) / bob-cli-wc.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.7` · **Size:** medium
**Created:** 2026-12-09 12:07:36 EST · **Closed:** 2026-12-09 18:10:07 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

## Description

mac-record-capture: render bob's `record_ref`, `record_tag`, and `record_section` rows, spans, the completion-list comma tip, and the preview Links row as a thin client, with version-skew checks and the exact-SHA macOS CI watch.

## Notes

[2026-12-09T22:35:59Z · bob-cli-wc.7] PROPOSED FOLLOW-UP: just docs-check still fails on bob-cli origin/master docs/reference/configuration.md (6031 words) and docs/reference/json-outputs.md (6042); Mac capture-panel/previews/keyboard/protocol/typing-tips are under the 6000 cap. json-outputs is already tracked by bob-cli-s2. Reproduced against cloned origin/master 309b1a0d independently of this phase tree.

[2026-12-09T23:10:07Z · bob-cli-wc.7] Verified: portable-check 3293 tests 0 failures; Mac capture-panel/previews/keyboard/protocol/typing-tips under 6000-word cap; macos-ci-check run 48422203141 green on snapshot 3bf223f3 (Lint, Build, Test, Bundle, smoke, install). Mac scratch typecheck skipped (ssh mac timed out). Leftover docs-check failures are bob-cli origin/master configuration.md 6031 and json-outputs.md 6042 (bob-cli-s2). No --epic-symbol leftovers. Parent epic left open.

## Dependencies

- **Depends on:** [bob-cli-wc.5](bob-cli-wc.5.md) ✓ · ⧖ 2026-12-09
- **Depends on:** [bob-cli-wc.6](bob-cli-wc.6.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.7.md) | [bob-cli-wc.7](bob-cli-wc.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@e65a72d`](https://github.com/bobs-org/bob-mac-capture/commit/e65a72d0ba6e8ba6f3f310c1ec8544698d6eaeb1) | feat(mac-capture): render record\_ref lists, Links row, and comma restore | [bob-cli-wc.7](bob-cli-wc.7.md) | 2026-12-09 18:11:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land--2][1] | Reread descendant notes for full nested closeout review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
