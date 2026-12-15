# Bead: bob-cli-kx — Gmail archive on task close

[Bead Pages](../README.md) / bob-cli-kx

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1bt](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1bt.md) · **Assignee:** `bob-cli-kx.land`
**Created:** 2026-11-12 11:11:53 EST · **Closed:** 2026-11-14 13:09:39 EST
**Plan:** [202611/gmail\_archive\_on\_task\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gmail_archive_on_task_close.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/gmail_archive_on_task_close.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-ll][2] | Epic that shipped the digest; its note #4 holds the original live evidence from kx.5 |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gmail_archive_on_task_close.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ll/README.md

<!-- sase:links:end -->

## Description

bob gmail sync archives a bob-labelled thread's saved messages exactly once when every linking Obsidian task is closed, visibly, undoably, and opt-in; Bryan is opted in and a gated live run on the Mac writer verifies the expected threads were archived.

## Notes

[2026-11-13T17:02:07Z · bob-cli-ld.2] DISCOVERED ISSUE: On clean master 2709046a, just check fails with five deny-level clippy errors in src/native/gmail/unarchive.rs, all introduced by commit 2ddfc944 for bob-cli-kx.3.1.3: clippy::needless_borrow at lines 283 twice, 313, and 330; and clippy::useless_conversion at line 464. The same diagnostics reproduce byte-for-byte on clean HEAD. Follow-up should fix these errors in the Gmail archive epic.

[2026-11-13T22:37:46Z · 1c9] DISCOVERED ISSUE: cd6aefae (bob-cli-kx.3.1.4) moved vault_sync's #[cfg(not(target_os = "macos"))] fn command_on_path into src/native/desktop_notify.rs as an un-gated pub(crate) fn whose only caller is the non-macOS branch of notification_command. On macOS it is dead code: 'just install' warns and the macOS CI 'Lint macOS-only targets' step (just lint, -D unused) fails with 'error: function command_on_path is never used' (run 43513864920 on master 21d12f23). Because release.yml calls ci.yml, this blocks the release that kx.5 is waiting on (alongside bob-cli-l5's macOS ptsname_r error and bob-cli-l2). A standalone tale plan (desktop_notify: drop command_on_path for bob_env::find_on_path) is being proposed now; land agents should not duplicate it.

[2026-11-14T11:39:16Z · 1cd--code] Current workspace `cargo clippy --workspace --all-targets --all-features` passed as part of `sase tool run check`; the five previously tracked deny diagnostics in src/native/gmail/unarchive.rs no longer reproduce.

[2026-11-14T15:09:25Z · dz--2] DISCOVERED ISSUE (agent dz--2, 2026-11-14, found during kx.5's first live archive): the archive confirmation digest binds each linked task's LINE number (src/native/gmail/sync/archive_preview.rs, DigestTask {path, line, block_id, status} in plan_digest). Any vault edit that shifts lines above a linking task therefore voids a pending 'bob gmail sync -c <digest>', even when nothing semantic changed. Reproduction: Bryan approved -c 76224b9f… at 09:54 EST. His sase.md edits in the preceding 2 minutes (vault commits 60033e4b2 and bb7b08667) moved ^try-fable-5-2 from line 592 to 595, a task linking 1a1c57d9dc91041d (kept:consent_removed). All 9 rows came back paused:confirm_mismatch and nothing archived. Every other bound field was identical; the next preview produced 9f5df929…. Impact: fail-closed, so there is no data risk. But the '-c' workflow, including the hourly cron's own 'confirm with: bob gmail sync -c …' hint, is brittle for someone who edits task files all day, and kx.5 needed a second gate whose wrapper compares the set without line numbers. Likely remedy: bind block_id when the task has one and fall back to line (or a task-text hash) only when it does not, and bump DIGEST_VERSION. IF kx CLOSES BEFORE THIS IS ADDRESSED: file it as a task bead through /sase_new_task (task(bug), size small or medium) with this evidence, so it is not lost with the epic.

[2026-11-14T15:34:44Z · e0] DISCOVERED ISSUE: the archive merge hold is silent and permanent, and it is stricter than plan requirement A2. archive_scan.rs sets merge_hold whenever any linker carries a 'merged into' edge, even when the merge target resolves and is closed. Test fallback_merged_into_and_section_tombstones_hold pins this: 'the hold needs no resolvable merge target'. A2 says 'Merge-retired sources with an unresolved live target hold for review', and research H10 says to follow the merge relation when it resolves reliably. No review surface exists: held threads get no sync archive[] row, no doctor count, and no hint. LIVE IMPACT on 2026-11-14 after the dz--gate-1 run: 2 threads are stuck in the Inbox with every task closed, every message saved, the bob label on, and INBOX set. (1) 1a1cb3b253c1231e: source [-] job.md:55 merged into [x] job.md:48 ^bryan-thomas-converge-referred, which links the same mail note as a child bullet. (2) 1a1c441604ea2e5e: source [-] done/job_done.md:79 merged into [x] job_email_recruiters.md:32 ^ecogpt, same shape. Suggested fix: follow the merge edge and use the resolved target's status; when the target doesn't resolve, emit a visible held row plus a doctor count. Evidence: research:202611/gmail_archive_dz_four_of_eleven.md. This needs a task bead before kx closes.

[2026-11-14T18:09:39Z · dz--4] Closed at Bryan's explicit request (agent session dz). All 5 phases are closed. kx.5 was finished on the Mac's master build (released-build rule waived by Bryan): 4 Gmail threads archived under bob/closed and 5 correctly kept; hourly cron quiet (exit 0); desktop notification confirmed by Bryan. Bryan skipped the live undo test (step 6), so that is covered only by tests/gmail_archive_apply.rs. The dry-run epoch fix 9574e618 is deployed on the Mac. Open follow-ups: bob-cli-ll and epic bob-cli-lk (lk.1 merge hold, lk.2 line-shift-proof digest, lk.3 reply reopen).

[2026-11-14T19:06:31Z · bob-cli-lk.2] Resolved by bob-cli-lk.2: archive confirmation digests now bind block IDs or task-row hashes instead of line numbers, with DIGEST_VERSION 2 and legacy locator parsing.

[2026-11-15T04:24:27Z · bob-cli-lk.land] Correction/completion of note #7: lk.2 removed line from DigestTask (DIGEST_VERSION 2), but plan_digest still bound the line-dependent persisted close generation, so a fresh close after an open observation still mismatched -c after a line shift. Tale plan:202611/gmail_archive_final_safety.md finished that path: DIGEST_VERSION 3 binds opened_by and after_generation, journal hashes keep the pre-lk.2 contract with optional unhashed row_hash metadata, and live_confirms_idless_close_after_line_shift plus mixed-version hash tests cover it. bob-cli-ll closed with that verification.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-kx.1](bob-cli-kx.1.md) | Mutation-path spike | ✓ closed | small | 2026-11-12 | 0 | 0 |
| [bob-cli-kx.2](bob-cli-kx.2.md) | Archive-on-close machinery in bob-cli | ✓ closed | large | 2026-11-12 | 0 | 0 |
| [bob-cli-kx.3](bob-cli-kx.3.md) | Undo command and receipt surfaces | ✓ closed | large | 2026-11-12 | 0 | 0 |
| [bob-cli-kx.4](bob-cli-kx.4.md) | Close-time notice polish | ✓ closed | small | 2026-11-12 | 1 | 1 |
| [bob-cli-kx.5](bob-cli-kx.5.md) | Gated live enable and verification | ✓ closed | medium | 2026-11-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kx: Gmail archive on task close [closed]"]
    n1["bob-cli-kx.1: Mutation-path spike [closed]"]
    n2["bob-cli-kx.2: Archive-on-close machinery in bob-cli [closed]"]
    n3["bob-cli-kx.2.1: Gmail archive-on-close core [closed]"]
    n4["bob-cli-kx.2.1.1: Archive configuration and modify grant [closed]"]
    n5["bob-cli-kx.2.1.2: Positive closed-task and saved-message evidence [closed]"]
    n6["bob-cli-kx.2.1.3: One-shot archive journal and enable baseline [closed]"]
    n7["bob-cli-kx.2.1.4: Constrained label mutations and fake transport [closed]"]
    n8["bob-cli-kx.2.1.5: Archive eligibility and digest-confirmed batch planning [closed]"]
    n9["bob-cli-kx.2.1.6: Archive apply, let-go, and crash reconciliation [closed]"]
    n10["bob-cli-kx.2.1.7: Reports, doctor, documentation, and conformance audit [closed]"]
    n11["bob-cli-kx.2.1.8: Gmail archive-on-close landing repairs [closed]"]
    n12["bob-cli-kx.2.1.8.1: Frozen IDs, receipt identity, and journal ownership [closed]"]
    n13["bob-cli-kx.2.1.8.2: Mutation boundary, let-go, and failure isolation [closed]"]
    n14["bob-cli-kx.2.1.8.3: Sync wiring, hydration capture, and preview parity [closed]"]
    n15["bob-cli-kx.2.1.8.4: Reports, help, docs, and final verification [closed]"]
    n16["bob-cli-kx.3: Undo command and receipt surfaces [closed]"]
    n17["bob-cli-kx.3.1: Gmail archive receipts and explicit undo [closed]"]
    n18["bob-cli-kx.3.1.1: Project authoritative archive receipts for readers [closed]"]
    n19["bob-cli-kx.3.1.2: Materialize archive receipts in mail notes and Bases [closed]"]
    n20["bob-cli-kx.3.1.3: Restore recorded messages through an explicit undo command [closed]"]
    n21["bob-cli-kx.3.1.4: Notify once when sync archives mail [closed]"]
    n22["bob-cli-kx.3.1.5: Render the mail banner and Move-back action [closed]"]
    n23["bob-cli-kx.3.1.6: Show closed-task chips and the morning archive notice [closed]"]
    n24["bob-cli-kx.4: Close-time notice polish [closed]"]
    n25["bob-cli-kx.5: Gated live enable and verification [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n3 --> n7
    n3 --> n8
    n3 --> n9
    n3 --> n10
    n3 --> n11
    n11 --> n12
    n11 --> n13
    n11 --> n14
    n11 --> n15
    n0 --> n16
    n16 --> n17
    n17 --> n18
    n17 --> n19
    n17 --> n20
    n17 --> n21
    n17 --> n22
    n17 --> n23
    n0 --> n24
    n0 --> n25
    n1 -.-> n2
    n2 -.-> n16
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n12 -.-> n13
    n13 -.-> n14
    n14 -.-> n15
    n16 -.-> n24
    n18 -.-> n19
    n19 -.-> n20
    n20 -.-> n21
    n21 -.-> n22
    n22 -.-> n23
    n24 -.-> n25
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-kx.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.1/README.md) | [bob-cli-kx.2.1.1](bob-cli-kx.2.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.2/README.md) | [bob-cli-kx.2.1.2](bob-cli-kx.2.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.2.1.3.md) | [bob-cli-kx.2.1.3](bob-cli-kx.2.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.4/README.md) | [bob-cli-kx.2.1.4](bob-cli-kx.2.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.5/README.md) | [bob-cli-kx.2.1.5](bob-cli-kx.2.1.5.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.6/README.md) | [bob-cli-kx.2.1.6](bob-cli-kx.2.1.6.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.7/README.md) | [bob-cli-kx.2.1.7](bob-cli-kx.2.1.7.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.8.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.8.2/README.md) | [bob-cli-kx.2.1.8.2](bob-cli-kx.2.1.8.2.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.8.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.8.3/README.md) | [bob-cli-kx.2.1.8.3](bob-cli-kx.2.1.8.3.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.8.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.8.4/README.md) | [bob-cli-kx.2.1.8.4](bob-cli-kx.2.1.8.4.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.2.1.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.2.1.8.land.md) | [bob-cli-kx.2.1.8](bob-cli-kx.2.1.8.md) | 2 |
| [bbugyi200.athena.bob-cli-kx.3.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.3.1.1/README.md) | [bob-cli-kx.3.1.1](bob-cli-kx.3.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.3.1.2/README.md) | [bob-cli-kx.3.1.2](bob-cli-kx.3.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.3.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.3.1.3/README.md) | [bob-cli-kx.3.1.3](bob-cli-kx.3.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.3.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.3.1.4/README.md) | [bob-cli-kx.3.1.4](bob-cli-kx.3.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.3.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.6.md) | [bob-cli-kx.3.1.6](bob-cli-kx.3.1.6.md) | 2 |
| [bbugyi200.athena.bob-cli-kx.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md) | [bob-cli-kx.3.1](bob-cli-kx.3.1.md) | 4 |
| [bbugyi200.athena.bob-cli-kx.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.4.md) | [bob-cli-kx.4](bob-cli-kx.4.md) | 1 |
| [bbugyi200.athena.bob-cli-kx.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.land/README.md) | [bob-cli-kx](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`677e740`](https://github.com/bobs-org/bob-cli/commit/677e7407a7dc4b9b65c680784d3d9d8433b0523c) | feat(gmail): add archive config and modify login scope | [bob-cli-kx.2.1.1](bob-cli-kx.2.1.1.md) | 2026-11-12 12:36:22 EST |
| bob-cli | [`92b52e4`](https://github.com/bobs-org/bob-cli/commit/92b52e4f66d619109f9b49c37ecf24931361d972) | feat(gmail)!: add strict archive evidence scan | [bob-cli-kx.2.1.2](bob-cli-kx.2.1.2.md) | 2026-11-12 13:58:04 EST |
| bob-cli | [`4c2cb87`](https://github.com/bobs-org/bob-cli/commit/4c2cb87885f88df245f72243f72a484969fa30dc) | feat(gmail): add archive state journal | [bob-cli-kx.2.1.3](bob-cli-kx.2.1.3.md) | 2026-11-12 15:48:06 EST |
| bob-cli | [`8e78584`](https://github.com/bobs-org/bob-cli/commit/8e78584d5b93b7a978017096adef8bad3587b381) | feat(gmail)!: add constrained archive label transport | [bob-cli-kx.2.1.4](bob-cli-kx.2.1.4.md) | 2026-11-12 16:47:51 EST |
| bob-cli | [`0b806ae`](https://github.com/bobs-org/bob-cli/commit/0b806ae83fc4285c60eee2e631ee5678c757b732) | feat(gmail)!: add digest-confirmed archive batch planning preview | [bob-cli-kx.2.1.5](bob-cli-kx.2.1.5.md) | 2026-11-12 19:45:47 EST |
| bob-cli | [`62ad26d`](https://github.com/bobs-org/bob-cli/commit/62ad26d7472c4ee98153a9ac8a86d661faa5b4f4) | feat(gmail)!: add archive apply, let-go and crash reconciliation | [bob-cli-kx.2.1.6](bob-cli-kx.2.1.6.md) | 2026-11-12 21:21:27 EST |
| bob-cli | [`54fc8c6`](https://github.com/bobs-org/bob-cli/commit/54fc8c61870cf863710fb8051fb4d25c6f1e8117) | feat(gmail)!: complete archive reports and conformance audit | [bob-cli-kx.2.1.7](bob-cli-kx.2.1.7.md) | 2026-11-12 22:59:42 EST |
| bob-cli | [`642e158`](https://github.com/bobs-org/bob-cli/commit/642e1580872c74acc2ce3d30b02ff2cfe510841e) | feat(gmail)!: apply mutation boundary, let-go isolation, and fault tests \[bob-cli-kx.2.1.8.2\] | [bob-cli-kx.2.1.8.2](bob-cli-kx.2.1.8.2.md) | 2026-11-13 05:22:41 EST |
| bob-cli | [`6b9261a`](https://github.com/bobs-org/bob-cli/commit/6b9261a74b0c0f27548de4992501c52c549f4447) | fix(gmail): preserve archive preview and sync safety | [bob-cli-kx.2.1.8.3](bob-cli-kx.2.1.8.3.md) | 2026-11-13 06:01:18 EST |
| bob-cli | [`a8dd820`](https://github.com/bobs-org/bob-cli/commit/a8dd82047ee1ca2ea15d5747ab168dc57447198e) | feat(gmail)!: archive surfaces reports help docs and verification \[bob-cli-kx.2.1.8.4\] | [bob-cli-kx.2.1.8.4](bob-cli-kx.2.1.8.4.md) | 2026-11-13 06:49:00 EST |
| bob-cli | [`fada115`](https://github.com/bobs-org/bob-cli/commit/fada115450d2ab8fc55c461c59401014f97ebd35) | fix(gmail)!: fail closed at archive mutation boundaries | [bob-cli-kx.2.1.8](bob-cli-kx.2.1.8.md) | 2026-11-13 07:55:31 EST |
| bob-cli--plans | [`bob-cli--plans@3a72a54`](https://github.com/bobs-org/bob-cli--plans/commit/3a72a54198c739ac0054d4e40d39c7f0c8351fac) | docs(plans): mark Gmail archive plans done | [bob-cli-kx.2.1.8](bob-cli-kx.2.1.8.md) | 2026-11-13 07:56:29 EST |
| bob-cli | [`c994cfb`](https://github.com/bobs-org/bob-cli/commit/c994cfbd1d0d0a8271b5b27c3db5b6d6d73b0795) | feat(gmail): project archive receipts for readers | [bob-cli-kx.3.1.1](bob-cli-kx.3.1.1.md) | 2026-11-13 08:43:19 EST |
| bob-cli | [`59b6149`](https://github.com/bobs-org/bob-cli/commit/59b6149a41aa7f6f89ad715c4054aef4fe4302b8) | feat(gmail): materialize owned archive receipts into mail notes | [bob-cli-kx.3.1.2](bob-cli-kx.3.1.2.md) | 2026-11-13 09:34:50 EST |
| bob-cli | [`2ddfc94`](https://github.com/bobs-org/bob-cli/commit/2ddfc9444b523367ff70541524302b3cb923ae69) | feat(gmail): add receipt-scoped unarchive command | [bob-cli-kx.3.1.3](bob-cli-kx.3.1.3.md) | 2026-11-13 10:23:44 EST |
| bob-cli | [`cd6aefa`](https://github.com/bobs-org/bob-cli/commit/cd6aefae7974e11557d3d84268ac397b19e993a9) | feat(gmail)!: notify once when sync archives mail | [bob-cli-kx.3.1.4](bob-cli-kx.3.1.4.md) | 2026-11-13 10:57:56 EST |
| bob-cli | [`01ab076`](https://github.com/bobs-org/bob-cli/commit/01ab0767f85ab3fa3ef2467b505e2ce4f676234b) | docs(gmail): document archive receipt UI | [bob-cli-kx.3.1.6](bob-cli-kx.3.1.6.md) | 2026-11-13 13:58:36 EST |
| bob-plugins | [`bob-plugins@e102fe2`](https://github.com/bobs-org/bob-plugins/commit/e102fe2dba808bdcf5c8ba307eee8d94204e1ace) | feat(plugins): render Gmail archive receipts | [bob-cli-kx.3.1.6](bob-cli-kx.3.1.6.md) | 2026-11-13 13:59:25 EST |
| bob-cli | [`e245e46`](https://github.com/bobs-org/bob-cli/commit/e245e46281291c02ff3fa93984b1f0ea59b0fd4a) | fix(gmail): land archive receipt integration fixes | [bob-cli-kx.3.1](bob-cli-kx.3.1.md) | 2026-11-13 14:48:44 EST |
| bob-plugins | [`bob-plugins@cbe8d7e`](https://github.com/bobs-org/bob-plugins/commit/cbe8d7e2203cea2d54617f965af06dddbb1ce527) | fix(bob-mail): pass unarchive options before the note operand | [bob-cli-kx.3.1](bob-cli-kx.3.1.md) | 2026-11-13 14:49:25 EST |
| bob-cli | [`610b809`](https://github.com/bobs-org/bob-cli/commit/610b809f1a38c2d4b4f9792d1642492e5eafe071) | feat(gmail)!: add archive receipts and explicit undo | [bob-cli-kx.3.1](bob-cli-kx.3.1.md) | 2026-11-13 16:45:02 EST |
| bob-cli--plans | [`bob-cli--plans@29c6d66`](https://github.com/bobs-org/bob-cli--plans/commit/29c6d66b04e31ffb4e09432109b9b711c533f8af) | docs(plan): mark Gmail archive receipts done | [bob-cli-kx.3.1](bob-cli-kx.3.1.md) | 2026-11-13 16:45:51 EST |
| bob-plugins | [`bob-plugins@4e197dd`](https://github.com/bobs-org/bob-plugins/commit/4e197dd99285c42f6faf9a0514529493d924524f) | feat(gmail-archive): add managed close notice | [bob-cli-kx.4](bob-cli-kx.4.md) | 2026-11-13 16:56:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Check current existing trackers and planned conditional closures | 3 |
| read-by | [agent:bob-cli-kx.3.1.land--5][2] | Confirm the protected ancestor epic was not changed by phase closeout | 2 |
| read-by | [agent:bob-cli-ld.2][3] | Need to verify and correct the clippy report recorded from this phase | 3 |
| read-by | [agent:bob-cli-lk.2][4] | Need to record this digest fix on the earlier archive epic as specified by the assigned phase | 1 |
| read-by | [agent:dz][5] | User asked me to finish remaining work on this bead and close it | 1 |
| read-by | [agent:dz--3][6] | Check epic's open notes (DISCOVERED ISSUE on digest line numbers) before filing follow-ups and closing | 1 |
| read-by | [agent:e0][7] | Check whether the Gmail archive epic is still active and causally owns the merge-hold gap | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lk.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.dz/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dz.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.e0/README.md

<!-- sase:referenced-by:end -->
