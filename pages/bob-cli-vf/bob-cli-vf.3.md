# Bead: bob-cli-vf.3 — Scope the Highlights ⌘S scan to the saved PDF in Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-vf](README.md) / bob-cli-vf.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8a.plan.md) · **Assignee:** `bob-cli-vf.3` · **Size:** medium
**Created:** 2026-12-06 21:42:35 EST
**Plan:** [202612/highlights\_cmd\_s\_scoped\_ref\_scan.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_cmd_s_scoped_ref_scan.md)

## Description

mac-save-scope: pass the saved path from FSEvents or a post-settle AX read, run a targeted scan without -a, flush editor_active holds on deactivate, and fall back for old bob.

## Notes

[2026-12-07T11:45:07Z · bob-cli-vf.3] Doctor (Mac, /Users/bbugyi/.cargo/bin/bob ref doctor): pre_scan_hook: none; pdf_write_coordination: on; pdf_count: 865; result ok. Rules out a stray BOB_HIGHLIGHTS_PRE_SCAN_HOOK override. Warnings were missing sidecars, xelatex PATH, listen launcher, 2 diagnostics, 5 orphans.

[2026-12-07T11:48:25Z · bob-cli-vf.3] PROPOSED FOLLOW-UP: Full-scan performance (P1 consolidate 8–10 SHA-256 passes / stat-fingerprint change detection / de-dupe complete_comparison_evidence / fix assign_tree_owner / shrink bob_sync.lock revalidation; P3 persistent pdf-marker-facts cache; P4 RefTaskIndex caching and read-only index builds during unlocked planning) — reconcile with bob-cli-ne, whose per-PDF skip cache is narrower.

[2026-12-07T11:48:46Z · bob-cli-vf.3] PROPOSED FOLLOW-UP: Polish — shrink the NSFileCoordinator critical section; run GUI-launched full scans at .utility QoS; refresh tick refs fingerprint after a successful writing scan; audit vault_cache needs_persist ping-pong; skip the post-scan bob ref list refresh when a targeted scan changed nothing; revisit the panel 300 s timeout.

[2026-12-07T11:48:53Z · bob-cli-vf.3] PROPOSED FOLLOW-UP: Note-first deferral split — defer unless held-save lag is reported after this epic lands (moot under save_argv=keep_attended).

## Dependencies

- **Depends on:** [bob-cli-vf.2](bob-cli-vf.2.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vf.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vf.3.md) | [bob-cli-vf.3](bob-cli-vf.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@5cdf149`](https://github.com/bobs-org/bob-mac-capture/commit/5cdf14906decf583bc3c9837dd0c1b52bc069ce8) | feat(mac-capture): scope Highlights Cmd-S scan to the saved PDF | [bob-cli-vf.3](bob-cli-vf.3.md) | 2026-12-07 07:01:00 EST |
