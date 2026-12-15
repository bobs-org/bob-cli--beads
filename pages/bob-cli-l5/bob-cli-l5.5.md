# Bead: bob-cli-l5.5 — Weekly reminder row at rollout

[Bead Pages](../README.md) / [bob-cli-l5](README.md) / bob-cli-l5.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1c2.md) · **Assignee:** `bob-cli-l5.5` · **Size:** small
**Created:** 2026-11-12 16:39:08 EST · **Closed:** 2026-11-15 14:13:50 EST
**Plan:** [202611/gcal\_external\_event\_ack.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gcal_external_event_ack.md)

## Description

vault: after the release train ships the command, add the weekly Monday ack chore row to ~/bob/gtd_daily.md and sanity-check the rollout.

## Notes

[2026-11-13T08:36:28Z · bob-cli-l5.5] PROPOSED FOLLOW-UP: Release train is red and blocking the ack rollout — last 8+ scheduled Release runs (through 2026-11-12) failed on CI for the exact SHA (macos-latest: -p bob-obsidian --lib and --test cli, e.g. albums/bank/capture_complete failures in run 43281696762); no release since v0.5.0 (2026-11-07) so `bob gcal ack` is unshipped. Triage as a ci task bead if not already tracked.

[2026-11-14T10:00:40Z · bob-cli-l5.5] PROPOSED FOLLOW-UP: Release train remains blocked (corroborates note #1) — on 2026-11-14 the latest published release is still v0.5.0 (2026-11-07); it lacks src/native/gcal/ack.rs and predates CLI commit 1863b39b0c6accf8d12f83f223b729c0191afdaf and final ack repairs cb10892f8fc200272a91db538bb51940981e8961. Latest scheduled release run https://github.com/bobs-org/bob-cli/actions/runs/43479527650 failed in ci / lint, ci / test (macos-latest), and ci / test (ubuntu-latest). The published-release prerequisite for the reminder is still unmet; land agent should triage the release-CI blocker using the existing proposal.

[2026-11-14T10:01:01Z · bob-cli-l5.5] ROLLOUT CHECKPOINT (2026-11-14): Read the approved epic plan and required research. Existing CLI work has landed, but the published-release gate is unmet; local and Mac binaries report 0.5.0 while supporting ack from newer source, which is not evidence of publication. Read-only bob query TASK FROM "gtd_daily.md" confirms no ack reminder and preserves the daily browser RSVP review and weekly Bank row. Mac is reachable: bob gcal ack -l -n 14 -f json exits 0 (0 queued, 1 waiting); list for Nov 14 and Nov 16 has no Swings occurrence, and list JSON does not expose organizer_is_self, so Swings external classification remains unconfirmed (non-blocking, for Bryan). No vault or source edits made. No epic-symbol entries. Remaining work clearly fits one agent: after a published release includes the final ack fixes, insert the single approved Monday reminder with actual write-date/next-Monday dates, verify via vault-sync and readback, then close only bob-cli-l5.5. Stage a zero-weight release monitor instead of abandoning this prerequisite wait.

[2026-11-14T13:27:59Z · bob-cli-l5.5] ROLLOUT CHECKPOINT (2026-11-14 08:25 EST): Published GitHub release is still v0.5.0 (2026-11-07); origin/master contains ack (1863b39b, cb10892f) at 50b015b1. Local cargo bob 0.5.0 already has `bob gcal ack -h` and is not publication evidence. No Release run for 2026-11-14 yet (historical slots ~16:21 and ~18:07 UTC); latest listed failure is 43479527650. gtd_daily.md still has no ack reminder; Bank Monday row and daily RSVP browser row are unchanged. No epic-symbol leftovers. Staging a 7d zero-weight GitHub-release poll (ack.rs at a tag newer than v0.5.0) so the follow-up can insert the approved Monday #pre #terminal row, vault-sync, sanity-check Swings, and close only bob-cli-l5.5. Remaining work still fits one agent. Corroborates notes #1–#2: release train remains the blocker.

[2026-11-15T19:13:50Z · e8--code] Weekly reminder row installed in ~/bob/gtd_daily.md on 2026-11-15: one physical line directly after the weekly Bank row — '- [?] #task #gtd #pre #terminal **Ack external events**: run `bob gcal ack -n 7` · a ack · n note · s skip · empty queue? completing this is the record [repeat:: every week on Monday when done] [created:: 2026-11-15] [scheduled:: 2026-11-16]' ([?] in Blocked beside Bank since 2026-11-16 is after the write date). Badge chip 17→18 blocked; daily RSVP and Bank rows untouched. grep -c 'Ack external events' = 1. bob task reconcile --dry-run -f json clean for the note (absent from grouped_task_sections/applied_files/marked_blocked/unblocked). vault-sync success, no conflicts, pushed (local==remote ff3ed8dec). bob gcal ack -h works and -l reports empty queue on both the Mac and athena (apollo has no gcal OAuth client, expected). Rollout sanity: Mac 'bob gcal list -D 2026-11-15 -f json' shows the Swings! row ack.state=not_required — Bryan organizes Swings!, not external; no docs change. Release-gate waiver: Bryan waived the published-release prerequisite 2026-11-15 (no release wait/monitor; stale polls rshmf6/0rgrky left alone, none started). Nothing in ack completes or may complete this checklist row.

## Dependencies

- **Depends on:** [bob-cli-l5.3](bob-cli-l5.3.md) ✓ · ⧖ 2026-11-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dz][1] | Check whether l5.5 is fixing ptsname_r | 1 |
| read-by | [agent:e8--code][2] | Closeout: verify phase status and notes before closing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.dz/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.e8.md

<!-- sase:referenced-by:end -->
