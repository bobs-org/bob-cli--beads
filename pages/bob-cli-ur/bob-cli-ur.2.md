# Bead: bob-cli-ur.2 — bob-plugins: field descriptions on every read surface

[Bead Pages](../README.md) / [bob-cli-ur](README.md) / bob-cli-ur.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ht](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ht.md) · **Assignee:** `bob-cli-ur.2` · **Size:** medium
**Created:** 2026-12-06 03:36:48 EST · **Closed:** 2026-12-06 04:08:45 EST
**Plan:** [202612/described\_album\_fields.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md)

## Description

display: paint the field description where Obsidian shows a field label: Record Card and record sheet labels, the = picker's described-by wiring, the Track Card field crumb, the Tracks cabinet, and the Album Card Schema cabinet's second lines.

## Notes

[2026-12-06T09:08:17Z · bob-cli-ur.2] PROPOSED FOLLOW-UP: test-ledger-tools-track-card.cjs "choice descriptions prefer local schema" fails at line 247 (trackCardCanAddDescription ghost without host returns true); reproduces identically on clean base HEAD e687ed8d, so pre-existing and unrelated to display-phase changes

[2026-12-06T09:08:33Z · bob-cli-ur.2] PROPOSED FOLLOW-UP: real-Obsidian track-ui e2e run (needs Obsidian+Xvfb host) to execute the new track-crumb-carries-field-rule check, the album-schema-cabinet light/dark screenshots, and vault-unchanged proofs; fixture/probe/assertion/self-test are in place and green offline

[2026-12-06T09:08:45Z · bob-cli-ur.2] display done: = picker rule has stable id + aria-describedby on filter/listbox/typed inputs; Record Card + record sheet labels carry title/aria-description with ghost Add Label — sentence and missing Label is required — sentence; Track kicker crumb + Tracks cabinet rows tooltip Status — rule; Schema cabinet paints muted one-line second line + Open Label track — sentence chips with styles. New test-ledger-tools-field-descriptions-display.cjs 10/10 green; record-card/stages/choice-pickers/record-sheet/cabinet-tracks/album-schema-descriptions + track-ui offline self-test all green (194 tests). docs record-card/track-card/albums/cabinets updated; manifest 1.187.6; build:check + validate + docs:check green. Pre-existing track-card line-247 failure reproduced on clean base, recorded as follow-up. bob plugins sync deferred: ws12 codex agent still RUNNING with uncommitted b0b891f deploy (no -F per deployment.md); land agent to sync after commit. Real-Obsidian e2e + cabinet screenshots recorded as follow-up (no Obsidian/Xvfb here).

[2026-12-06T10:38:46Z · bob-cli-ur.2] CLOSED-BEAD LAUNCH: agent bob-cli-ur.2 launched against this closed bead; status left closed.
Launch submitted 2026-12-06T10:37:24.494208Z; run 20261206053727.
Prior close: 2026-12-06T09:08:45Z · done.

[2026-12-06T10:43:19Z · bob-cli-ur.2] PROPOSED FOLLOW-UP: deploy bob-ledger-tools 1.187.6 to the vault — relaunch verified 189250b9 on origin/master (display test 10/10, build:check, validate 12/12 green), but `bob plugins sync -p bob-ledger-tools` still refuses: vault holds a dirty ws12 build stamped b0b891f (2026-12-05T21:47Z, v1.187.5) that no commit on master reproduces byte for byte; land agent should confirm that build is abandoned, then sync with -F

## Dependencies

- **Blocks:** [bob-cli-ur.5](bob-cli-ur.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ur.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.2/README.md) | [bob-cli-ur.2](bob-cli-ur.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@189250b`](https://github.com/bobs-org/bob-plugins/commit/189250b90229e686f66b6411285073a175155537) | feat(bob-ledger-tools): paint field descriptions on every read surface | [bob-cli-ur.2](bob-cli-ur.2.md) | 2026-12-06 04:10:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-ur.5][2] | Check whether the already-recorded Obsidian acceptance follow-up also covers the blocked UI acceptance in bob-cli-ur.5 | 2 |
| read-by | [agent:bob-cli-ur.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
