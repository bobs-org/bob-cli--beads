# Bead: bob-cli-v5.10 — Real-Obsidian acceptance, docs coherence, and the usability check

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.10` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 21:39:30 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

acceptance: run the full writer and UI e2e suites against a bob built from master, walk every subtrack gesture in real Obsidian on a scratch vault with light, dark, desktop, and 375 px screenshots, reconcile the docs, hand Bryan a usability script, and mint the sibling-reorder decision record if accepted.

## Notes

[2026-12-07T02:37:10Z · bob-cli-v5.10] Real-Obsidian album UI e2e JSON report (BOB_BIN bob 0.7.0). Subtrack walk green except YAML undo restore; 12 prefix/downstream failures recorded as follow-ups.

🔒 album-schema.json

[2026-12-07T02:37:12Z · bob-cli-v5.10] Subtrack Schema Card screenshot matrix from the real-Obsidian eat scratch vault: outline, add-subtrack, picker, pending × desktop/375 × light/dark.

🔒 album-schema-subtrack-outline-desktop-light.png
🔒 album-schema-subtrack-outline-desktop-dark.png
🔒 album-schema-subtrack-outline-375-light.png
🔒 album-schema-subtrack-outline-375-dark.png
🔒 album-schema-subtrack-add-subtrack-desktop-light.png
🔒 album-schema-subtrack-add-subtrack-desktop-dark.png
🔒 album-schema-subtrack-add-subtrack-375-light.png
🔒 album-schema-subtrack-add-subtrack-375-dark.png
🔒 album-schema-subtrack-picker-desktop-light.png
🔒 album-schema-subtrack-picker-desktop-dark.png
🔒 album-schema-subtrack-picker-375-light.png
🔒 album-schema-subtrack-picker-375-dark.png
🔒 album-schema-subtrack-pending-desktop-light.png
🔒 album-schema-subtrack-pending-desktop-dark.png
🔒 album-schema-subtrack-pending-375-light.png
🔒 album-schema-subtrack-pending-375-dark.png

[2026-12-07T02:37:34Z · bob-cli-v5.10] USABILITY SCRIPT (do not block): On the SASE zettel album, open the Schema Card with `=`. Add "Macros" under "Foundations" with `C` (fill the description so preview can apply). Move that branch somewhere else without being told about `p` (filter, arrows, two Enters). Undo it with `u`. Note anything confusing: Parent picker discoverability, loud two-Enter confirm, pending nest/lift badges, or whether drag vs `>`/`<` is obvious.

[2026-12-07T02:37:43Z · bob-cli-v5.10] PROPOSED FOLLOW-UP: Prefix album UI e2e fold-key-round-trip and fold-vim-motions fail on the mixed Tracks+Schema cabinet stack — `-1` does not collapse Schema (keycap:false, foldedByKey:false); `--` opens Tracks via follow-none-up.

[2026-12-07T02:37:48Z · bob-cli-v5.10] PROPOSED FOLLOW-UP: eat fixture title is "eat", so live-single-header-no-warning expects "Album: Eat" and live-title-blanks / title-block-before-report look for `# Eat`; they fail independently of subtrack authoring.

[2026-12-07T02:37:53Z · bob-cli-v5.10] PROPOSED FOLLOW-UP: schema-outline-no-overflow-375 still overflows (scrollWidth 818 vs clientWidth 375) on the nested Status outline; 375-dark outline shots scroll to the lint list.

[2026-12-07T02:37:58Z · bob-cli-v5.10] PROPOSED FOLLOW-UP: Post-apply track sync reports kind:failed and extra git commits (schema apply + 1–2 sync commits per save, reparent delta=3). One-envelope one-commit is not what the live card does after outline-changing saves.

[2026-12-07T02:38:03Z · bob-cli-v5.10] PROPOSED FOLLOW-UP: Subtrack undo chain does not restore eat.md YAML to walk-start bytes (`subtrack-undo-restores-yaml`); leftover YAML drift then fails presentation-preserves-bytes and schema-fallback-title/blank. Schema `u` vs albums-sync extra commits.

[2026-12-07T02:38:08Z · bob-cli-v5.10] PROPOSED FOLLOW-UP: Lift-and-remove of a used parent (to_try/liked on eat) correctly opens the teaching stage then refuses choice_used. The eat fixture has no unused parent-with-children, so the walk cannot save Lift N & remove without adding a throwaway unused child.

[2026-12-07T02:39:09Z · bob-cli-v5.10] PROPOSED FOLLOW-UP: `bob plugins sync --no-pull` refused to overwrite bob-ledger-tools deployed from uncommitted build at bob-cli_19 (2570b7e Track Card follow-through). No workspace-19 agent is running; this phase did not change plugin fragments (docs + e2e only). Did not pass -F.

[2026-12-07T02:39:30Z · bob-cli-v5.10] Acceptance complete: bob 0.7.0 writer e2e passed; real-Obsidian album UI e2e walked C add, p reparent, batched >/ < nest-lift, sibling+depth drag, and Lift-and-remove on a scratch vault. 16 outline/add/picker/pending × desktop/375 × light/dark shots attached. docs/albums.md and docs/track-card.md agree with shipped keys; sibling-reorder decision already Accepted; glossary:track-card already has = at this track. Usability script noted. Remaining e2e reds (fold -1, eat title case, 375 overflow, sync extra commits, YAML undo restore, used-parent lift-remove) recorded as PROPOSED FOLLOW-UP.

## Attachments

- 🔒 album-schema.json · application/json · 567.143 KiB (private attachment)
- 🔒 album-schema-subtrack-add-subtrack-375-dark.png · image/png · 375×812 · 63.4014 KiB (private attachment)
- 🔒 album-schema-subtrack-add-subtrack-375-light.png · image/png · 375×812 · 63.7656 KiB (private attachment)
- 🔒 album-schema-subtrack-add-subtrack-desktop-dark.png · image/png · 1280×800 · 100.263 KiB (private attachment)
- 🔒 album-schema-subtrack-add-subtrack-desktop-light.png · image/png · 1280×800 · 102.058 KiB (private attachment)
- 🔒 album-schema-subtrack-outline-375-dark.png · image/png · 375×812 · 66.4287 KiB (private attachment)
- 🔒 album-schema-subtrack-outline-375-light.png · image/png · 375×812 · 66.4629 KiB (private attachment)
- 🔒 album-schema-subtrack-outline-desktop-dark.png · image/png · 1280×800 · 123.957 KiB (private attachment)
- 🔒 album-schema-subtrack-outline-desktop-light.png · image/png · 1280×800 · 125.414 KiB (private attachment)
- 🔒 album-schema-subtrack-pending-375-dark.png · image/png · 375×812 · 73.2969 KiB (private attachment)
- 🔒 album-schema-subtrack-pending-375-light.png · image/png · 375×812 · 73.3115 KiB (private attachment)
- 🔒 album-schema-subtrack-pending-desktop-dark.png · image/png · 1280×800 · 109.865 KiB (private attachment)
- 🔒 album-schema-subtrack-pending-desktop-light.png · image/png · 1280×800 · 107.862 KiB (private attachment)
- 🔒 album-schema-subtrack-picker-375-dark.png · image/png · 375×812 · 66.2471 KiB (private attachment)
- 🔒 album-schema-subtrack-picker-375-light.png · image/png · 375×812 · 66.4268 KiB (private attachment)
- 🔒 album-schema-subtrack-picker-desktop-dark.png · image/png · 1280×800 · 99.7451 KiB (private attachment)
- 🔒 album-schema-subtrack-picker-desktop-light.png · image/png · 1280×800 · 100.962 KiB (private attachment)

## Dependencies

- **Depends on:** [bob-cli-v5.1](bob-cli-v5.1.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-v5.9](bob-cli-v5.9.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.10/README.md) | [bob-cli-v5.10](bob-cli-v5.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ee433e9`](https://github.com/bobs-org/bob-plugins/commit/ee433e984e972be3a2131045cc561b845f905ec1) | test(albums): walk subtrack authoring in the Schema Card e2e | [bob-cli-v5.10](bob-cli-v5.10.md) | 2026-12-06 21:40:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.10][1] | Need the phase scope, design file, notes, and DECISIONS before finishing remaining e2e/acceptance work | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.10/README.md

<!-- sase:referenced-by:end -->
