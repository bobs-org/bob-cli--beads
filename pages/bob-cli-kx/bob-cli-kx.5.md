# Bead: bob-cli-kx.5 — Gated live enable and verification

[Bead Pages](../README.md) / [bob-cli-kx](README.md) / bob-cli-kx.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1bt](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1bt.md) · **Assignee:** `bob-cli-kx.5` · **Size:** medium
**Created:** 2026-11-12 11:11:53 EST · **Closed:** 2026-11-14 13:09:17 EST
**Plan:** [202611/gmail\_archive\_on\_task\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gmail_archive_on_task_close.md)

## Description

enable: Opt Bryan in and verify live with him in the loop: set gmail.sync.archive on in the chezmoi bob config, update the Mac's bob to a released build, have Bryan grant login -s modify, preview the backlog with sync -d, run the digest-confirmed live sync through a gate, verify every closed-task bob-labelled thread archived with its receipt, and exercise unarchive and let-go on a test thread.

## Notes

[2026-11-13T22:04:01Z · bob-cli-kx.5] RELEASE BLOCKER: Mac is reachable and runs bob 0.5.0, the latest released tag (2026-11-07). Current checkout is 276 commits beyond v0.5.0; the released tag has no Gmail archive implementation. Waiting for a release containing core + receipts before enabling or granting the live archive path.

[2026-11-14T10:00:00Z · bob-cli-kx.5] RELEASE PREREQUISITE RECHECK (2026-11-14): latest published stable release is still v0.5.0 (2026-11-07); git merge-base confirms it does not contain receipts/undo commit 610b809f1a38c2d4b4f9792d1642492e5eafe071. Mac SSH is reachable. Its installed bob reports 0.5.0 but now exposes archive sync flags, so the version string alone is not release provenance. Read-only doctor: archive off, receipt bob/closed, max 10, scopes readonly+compose (no modify), no writer pin, 0 archived this week. Chezmoi source has no archive opt-in. No source/config/Gmail mutations performed. The remaining work still fits this operational phase once a qualifying release exists; the earlier open remainder was an external release prerequisite, not excess coding scope. Will stage a zero-weight release monitor requiring the receipts commit in a stable published release, then resume pinned Mac upgrade, config opt-in, Bryan's interactive modify grant, exact dry-run gate, and live receipt/undo/let-go/notification verification. Keep phase open until those are actually verified.

[2026-11-14T10:00:04Z · bob-cli-kx.5] PROPOSED FOLLOW-UP: Restore the daily release train so live enablement can proceed — latest completed release run https://github.com/bobs-org/bob-cli/actions/runs/43479527650 (SHA 1501c0c3e00792a27df81df4aa85caf73183002f) skipped publishing after Linux/macOS lint failures involving the Gmail AttemptPlan error variant, and Linux test failures public_leaves_are_entries_or_excluded and sync_args_read_last_n_days_aliases_and_default_to_none. The latter is already tracked by bob-cli-l2. These are historical run results, not a new reproduction on current HEAD; land agent should reconcile already-landed fixes before filing any task. The released-build prerequisite itself remains unmet regardless.

[2026-11-14T14:32:57Z · dz] STATUS 2026-11-14 ~09:45 EST (agent dz, asked by Bryan to finish and close bob-cli-kx): RELEASE TRAIN. dz fixed three master blockers in its commit on top of 9a6013a2: macOS ptsname_r compile error (TIOCPTYGNAME helper), closed task bob-cli-l2 (stale gcal assertion), and lh.1's missing 'bank report:period' completion decision, plus a flock re-acquire race in tests/gmail_sync.rs live_sync_records_success_and_stale_busy_skip_exits_1. Exact-snapshot CI https://github.com/bobs-org/bob-cli/actions/runs/43598958555 shows macOS lint now passes, but macOS's newly reachable test step has 15 deterministic macOS-only failures in unrelated areas: bob-cli-l9 (4 case-insensitive album/record tests), bob-cli-kl (2 pipe-drain tests; macOS has no setsid), and 9 gcal-ack termios tests (DISCOVERED ISSUE on epic bob-cli-l5). A published release is therefore still days away. MAC FACTS (read-only ssh): bob 0.5.0-labelled build installed 2026-11-14 08:04 by just install-all from ~/projects/github/bobs-org/bob-cli at 9a6013a2, which contains receipts commit 610b809f. It exposes gmail login -s modify, sync -c/-n, and unarchive. Doctor: scopes readonly+compose, archive off, receipt bob/closed, limit 10, no writer pin, last sync success 23 min earlier, watching 7. Cron: '7 * * * * cronrun bob-gmail-sync bob gmail sync -q'. ORDERING HAZARD: set gmail.sync.archive: on in chezmoi only AFTER Bryan's modify grant, or the hourly cron exits 2 (missing scope). Then run sync -d, gate, and -c <digest> promptly; until confirmed, the cron's backlog pause exits 1 each hour. Asked Bryan via sase questions whether to proceed on the Mac's pinned master build (9a6013a2) instead of waiting for a release, and whether the modify grant is done. Remaining runbook = plan enable steps 2-7.

[2026-11-14T14:49:14Z · dz--1] PROGRESS 2026-11-14 ~09:50 EST (agent dz, after Bryan's gate answers: proceed on the Mac's master build; modify grant done). BUILD WAIVER: Bryan waived the plan's released-build-only rule for this enable. Pinned Mac build: checkout ~/projects/github/bobs-org/bob-cli at 11abff0b65b92959c3906df5661597e2530142be, binary ~/.cargo/bin/bob installed 2026-11-14 09:43 EST (path install, reports 0.5.0; contains receipts commit 610b809f). GRANT VERIFIED: bob gmail doctor on the Mac shows scopes readonly+modify+compose, 'modify grant granted'. CONFIG: chezmoi home/dot_config/bob/config.yml now sets gmail.sync.archive: on (defaults kept: receipt bob/closed, archive_max 10; writer: left commented per bob-cli-ew), committed by this turn's finalizer. NOT yet applied on the Mac (Mac chezmoi source was clean at a551ea9c and has no auto-update cron, so the :07 cron still runs archive off until the gate applies it). DRY RUN (read-only, BOB_CONFIG_FILE temp copy with archive on, run twice with identical results): 9 backlog threads, digest 76224b9f422ef64cf0d1dd2e132442b15c2b0afd33d01a7474d9537988a5e4a7. would_archive (4): 19fb7a5baf354fe4 Expiration Pending exit packet (cash.md:210); 1a1a1fb4358291f0 PermitFlow Principal Engineer (done/job_done.md:42,85; 3 msgs); 1a1c6bf3324c79f8 Luzern Risk Paraform referral (job_email_recruiters.md:36); 1a1cdce07f6be01f PermitFlow Call Update (job.md:57). kept (5): 1a18cce7ebdd4276 Product Engineer, 1a1c5d3845e04252 EcoGPT founding engineer, 1a1ccfd4db9bc676 Converge Paraform referral = kept:unsaved (unsaved Inbox reply); 1a1c57d9dc91041d Claude Code newsletter = kept:consent_removed; 1a1d3b46f82bae33 EcoGPT - Founding Engineer = kept:manual. NEXT: gate turn runs chezmoi update -a on the Mac, checks archive: on, then the single 'bob gmail sync -c <digest> -f json' (saved under ~/.local/state/bob/kx5_archive_sync_*.json on the Mac); follow-up verifies plan enable steps 5-7, then closes kx.5 and kx.

[2026-11-14T15:08:20Z · dz--2] ATTEMPT 1 RESULT 2026-11-14 09:54 EST (agent dz--2): Bryan approved gate custom-789fd29d. The Mac applied the chezmoi opt-in (dotfiles a551ea9c..cc1f8308), and doctor showed scopes readonly+modify+compose and archive on. The live 'bob gmail sync -c 76224b9f…' exited 1 with every row paused:confirm_mismatch. NOTHING was archived and no Gmail mutation happened; saved output is in the Mac's ~/.local/state/bob/kx5_archive_sync_20261114T095445.json. ROOT CAUSE (benign; fail-closed working as designed): Bryan's own sase.md edits (vault commits 60033e4b2 09:52:53 and bb7b08667 09:54:00) inserted 3 lines above task ^try-fable-5-2. That moved it from sase.md:592 to :595. The task links thread 1a1c57d9dc91041d (kept:consent_removed), and the digest binds task line numbers (archive_preview.rs DigestTask). Every other row was identical. SIDE EFFECTS of the live run (expected baseline): the Mac journal .bob/gmail/kellys-macbook-pro-local.jsonl got gmail.archive_enabled plus 5 open observations (vault commit ee6e3b3c5), and mail.base gained the 'Archived by Bob' view. Fresh read-only preview at 10:03: the same 4 would_archive and 5 kept rows with identical messages, new stable digest 9f5df929d9b14413c2204828f29ff5d23aa9e88412659d93c5ace8ce491718fe. The 10:07 cron paused on backlog_unconfirmed and exited 1 with the same digest, which is expected until confirmation. chezmoi update -a --force was applied on apollo (no gmail cron there; the bob-gmail-sync cron is mac-only). NEXT: a second gate whose command re-runs 'sync -d -f json', checks the exact approved set ignoring line numbers (thread, decision, message IDs, note, task path+block id), then runs 'sync -c <that preview's digest>'.

[2026-11-14T15:09:56Z · dz--2] GATE 2 STAGED (agent dz--2): custom-88073bf7-d937-4d3a-875d-08082bd6af22, 'Retry: archive 4 Gmail threads…'. Its archive command re-runs 'bob gmail sync -d -f json' on the Mac, requires the exact approved set (thread, decision, message IDs, note, task path+block id; line numbers ignored), then runs 'bob gmail sync -c <that preview's digest> -f json', saving both outputs under ~/.local/state/bob/kx5_archive_{preview,sync}_*.json. Its reject path turns archiving back off. BEFORE CLOSING bob-cli-kx: it carries a DISCOVERED ISSUE note about the digest binding task line numbers. File that as a task bead through /sase_new_task so it outlives the epic.

[2026-11-14T17:20:22Z · dz--3] VERIFIED 2026-11-14 ~12:15 EST (agent dz--3), enable steps 5 and 7, all checks read-only.

GATE 2 RESULT: custom-88073bf7 ran with exit 0 and confirmed digest 9f5df929…. Archived: 19fb7a5baf354fe4, 1a1a1fb4358291f0, 1a1c6bf3324c79f8, 1a1cdce07f6be01f (archived:backlog). Kept: 1a18cce7ebdd4276, 1a1c5d3845e04252, 1a1ccfd4db9bc676 (unsaved); 1a1c57d9dc91041d (consent_removed); 1a1d3b46f82bae33 (manual). This exactly matches the approved set.

STEP 5:
- gog thread get (sanitized, labels only): every saved message of the 4 archived threads lacks INBOX and carries bob/closed (Label_7965699423439927077). Sent messages are untouched. None of the 5 kept threads carries bob/closed. Their Inbox state is consistent with the kept reasons: unsaved replies are still in INBOX, 1a1c57d9 no longer has the bob label (consent removed), and 1a1d3b46 was archived manually.
- Mac mail notes: each of the 4 has `gmail_archived: 2026-11-14T10:14:3x-05:00` and the banner "🗄️ Archived by Bob on 2026-11-14 — to move it back, use Move to Inbox in Gmail." (vault commit 243307878). The 5 kept notes have neither.
- bob gmail doctor: scopes readonly+modify+compose; archive on · receipt bob/closed · limit 10 · this week 4 archived · 5 kept · modify grant granted.
- Journal: 9 gmail.archive_closed (historical, confirmation sha256:9f5df929…) plus 4 gmail.archived and 5 gmail.kept, all in epoch f6e70c4e….

STEP 7:
- cronctl logs bob-gmail-sync --machine mac: the 10:07 EST run paused (backlog_unconfirmed) and exited 1, which was expected before confirmation. The 11:07 and 12:07 EST runs exited 0 with no output (quiet).

… and 4571 more characters

## Dependencies

- **Depends on:** [bob-cli-kx.4](bob-cli-kx.4.md) ✓ · ⧖ 2026-11-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dz][1] | Remaining in-progress phase of bob-cli-kx that user asked me to finish | 1 |
| read-by | [agent:dz--1][2] | Runbook for the live Gmail archive enable after Bryan approved proceeding on the Mac's master build | 3 |
| read-by | [agent:dz--3][2] | Finish kx.5 enable steps 5-7 after the approved archive gate; need latest notes and runbook | 1 |
| read-by | [agent:e0][3] | Check whether dz recorded the 5 kept / held inbox threads | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.dz/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dz.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.e0/README.md

<!-- sase:referenced-by:end -->
