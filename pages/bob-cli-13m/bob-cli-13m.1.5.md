# Bead: bob-cli-13m.1.5 — Show saved clips and snippet contents in Mac Capture

[Bead Pages](../README.md) / [bob-cli-13m.1](bob-cli-13m.1.md) / bob-cli-13m.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.5` · **Size:** medium
**Created:** 2026-12-22 14:48:45 EST · **Closed:** 2026-12-23 02:02:39 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

## Description

mac-preview: present Bob’s clip data, gate live clipboard reads and polling, and test restored drafts.

## Notes

[2026-12-23T01:12:56Z · bob-cli-13m.1.5] PROPOSED FOLLOW-UP: `capture-templates save` shelves a template it can never capture — `%t Fix {0} %c` saves with ok:true, but capture-parse and capture always refuse `%c` in a template (`template_clipboard`). Save already refuses `%c:<name>` and `%c*` there. Decide whether save should refuse a live `%c` too. Checked with a grammar 57 build at 2d85cd4d.

[2026-12-23T05:01:26Z · bob-cli-13m.1.5--1] PROPOSED FOLLOW-UP: bob-cli master fails its own docs gate — docs/reference/configuration.md is 6,007 words against the 6,000 cap for reference/ (budget lint) at b1fe36502. It passed at 94c80dd40; 0fc71094b was the next commit to change that page. Reproduced the same way with a clean bob-mac-capture master (562830e3), so it is not from this phase. Trim the page or split it; until then `just docs-check` is red in bob-mac-capture too, because it uses the latest bob-cli master. This phase's docs pass every gate against 94c80dd40.

[2026-12-23T07:02:39Z · bob-cli-13m.1.5--2] Landed in bob-mac-capture as 7ea8cb499d53148d7a06d12c8704e620d57c47a0 (feat(capture): show saved clips and snippet text in the clip card). macos-ci-check --landed on that SHA passed every required job, including both hosted test shards, bundle, signature and launch smoke test: https://github.com/bobs-org/bob-mac-capture/actions/runs/51252762604. Precommit run on base ce274e64 also passed (https://github.com/bobs-org/bob-mac-capture/actions/runs/51216232173); its clip card render fixtures were looked at in light and dark. 3,822 Linux tests and check-scripts passed on base 562830e3; docs-check passed against bob-cli 94c80dd40 (newer bob-cli master fails its own word budget, see note 2). No epic symbols. bob-cli unchanged.

## Dependencies

- **Depends on:** [bob-cli-13m.1.4](bob-cli-13m.1.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13m.1.6](bob-cli-13m.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.1.5.md) | [bob-cli-13m.1.5](bob-cli-13m.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@7ea8cb4`](https://github.com/bobs-org/bob-mac-capture/commit/7ea8cb499d53148d7a06d12c8704e620d57c47a0) | feat(capture): show saved clips and snippet text in the clip card | [bob-cli-13m.1.5](bob-cli-13m.1.5.md) | 2026-12-23 00:04:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Attribute precommit counts, stops and landed waits for the approved bob-cli-13b comparison | 1 |
| read-by | [agent:bob-cli-13m.1.5--1][2] | Confirm status and notes before landing | 1 |
| read-by | [agent:bob-cli-13m.1.7][3] | Evidence commits and verified behavior for the decision record | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.1.5.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
