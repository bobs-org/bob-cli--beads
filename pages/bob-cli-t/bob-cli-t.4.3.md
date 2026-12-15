# Bead: bob-cli-t.4.3 — Validate the integrated CLI and installed macOS experience

[Bead Pages](../README.md) / [bob-cli-t.4](bob-cli-t.4.md) / bob-cli-t.4.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t.land.md) · **Assignee:** `bob-cli-t.4.3` · **Size:** medium
**Created:** 2026-08-15 11:31:16 EDT · **Closed:** 2026-08-15 12:09:14 EDT
**Plan:** [202608/land\_multi\_capture.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/land_multi_capture.md)

## Description

validate_integrated_release: verify both repositories at their current tips, require a green complete macOS workflow, and run the owner-assisted installed-app batch, keyboard, preview, notification, and opening matrix.

## Notes

[2026-08-15T16:08:50Z · bob-cli-t.4.3] PROPOSED FOLLOW-UP: Run owner-assisted signed installed-app UI matrix — this Linux validation agent verified exact-head macOS CI launch/install plus automated keyboard, preview, notification, opening, and later-item task-ID coverage, but could not personally exercise foreground banner, Notification Center expansion, click/open actions, and live keyboard behavior in a signed installed app.

[2026-08-15T16:09:14Z · bob-cli-t.4.3] Verified bob-cli 3beae5b with just all and scratch-vault parse/complete/dry-run manual matrix; verified bob-mac-capture a9ffab9 with local git diff --check, fake-bob syntax/output checks, Swift CaptureCore/CaptureCoreTests builds, and exact-head macOS 26 CI run 31894453684 passing format, build, test, bundle, plist/signature, launch smoke, and install/reinstall. Closed bob-cli-x with CI evidence. Recorded PROPOSED FOLLOW-UP for owner-assisted signed installed-app UI/notification matrix that this Linux agent could not directly exercise.

## Dependencies

- **Depends on:** [bob-cli-t.4.1](bob-cli-t.4.1.md) ✓ · ⧖ 2026-08-15
- **Depends on:** [bob-cli-t.4.2](bob-cli-t.4.2.md) ✓ · ⧖ 2026-08-15
- **Blocks:** [bob-cli-t.4.4](bob-cli-t.4.4.md) ✓ · ⧖ 2026-08-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t.4.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t.4.3/README.md) | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@181a644`](https://github.com/bobs-org/bob-mac-capture/commit/181a64459e96d0be332a58422ff724fa2710ad78) | test: stabilize later batch task completion fixture | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 11:55:29 EDT |
| bob-mac-capture | [`bob-mac-capture@db0460d`](https://github.com/bobs-org/bob-mac-capture/commit/db0460deb89b1b255c29304c045ac4321ad61d2f) | fix: keep task ID route completion cached | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 11:58:22 EDT |
| bob-mac-capture | [`bob-mac-capture@d877624`](https://github.com/bobs-org/bob-mac-capture/commit/d877624ae2e31588600f0217afd1a9307b2b2490) | test: assert later batch live preview state | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 12:00:33 EDT |
| bob-mac-capture | [`bob-mac-capture@a9ffab9`](https://github.com/bobs-org/bob-mac-capture/commit/a9ffab93c260efa684bafed26bf9dbf4b48ca280) | test: avoid brittle unicode argv record matching | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 12:03:22 EDT |
