# Bead: bob-cli-vg.7 — Change Parent card in Bob Mac Capture's Refs panel

[Bead Pages](../README.md) / [bob-cli-vg](README.md) / bob-cli-vg.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8b.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8b.plan.md) · **Assignee:** `bob-cli-vg.7` · **Size:** large
**Created:** 2026-12-06 21:46:06 EST · **Closed:** 2026-12-07 19:53:59 EST
**Plan:** [202612/ref\_reparent\_residence\_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)

## Description

mac-change-parent: add a ⌘K Change Parent card to the Bob Refs panel that ranks destinations from cached capture-targets, previews by dry-run, runs `bob ref reparent -o -f json` in its own mutation lane, and offers move-back.

## Notes

[2026-12-08T00:54:41Z · bob-cli-vg.7.1.land--c] mac-change-parent is complete: child epic bob-cli-vg.7.1 (Change Parent in Bob Refs) and both of its phases are closed.

Bob Refs now previews and applies `bob ref reparent` from the ⌘K Change Parent card (⌘⇧M), ranks destinations from the shared capture-targets cache, runs apply/move-back on the serialized mutation lane, and offers offline ⌘Z move-back.

Verified by snapshot macOS CI run https://github.com/bobs-org/bob-mac-capture/actions/runs/47953026090 (monitor 7amrq8k5w9yc, Scripts/macos-ci-check exit 0) on snapshot SHA b47291ab / HEAD 03afdc5c: Lint, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall all green. Athena portable-check 3184/0 and Mac scratch bundle+typecheck passed on the landing-repair tree.

Do not close parent epic bob-cli-vg; Obsidian reference-side gestures (bob-cli-vg.6) remain in progress. Honor original approvals unchanged.

## Dependencies

- **Depends on:** [bob-cli-vg.3](bob-cli-vg.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) | [bob-cli-vg.7](bob-cli-vg.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.7.1.land][1] | Need parent phase scope and closeout requirements | 1 |
| read-by | [agent:bob-cli-vg.7.1.land--c][1] | Confirm close note with macOS evidence is on phase 7 | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md

<!-- sase:referenced-by:end -->
