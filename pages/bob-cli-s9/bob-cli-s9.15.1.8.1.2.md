# Bead: bob-cli-s9.15.1.8.1.2 — Run changed-surface real-Obsidian runners

[Bead Pages](../README.md) / [bob-cli-s9.15.1.8.1](bob-cli-s9.15.1.8.1.md) / bob-cli-s9.15.1.8.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.md) · **Assignee:** `bob-cli-s9.15.1.8.1.2` · **Size:** medium
**Created:** 2026-12-02 06:51:34 EST
**Plan:** [202612/editor\_acceptance\_real\_app.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/editor_acceptance_real_app.md)

## Description

surface-acceptance: run the existing real-Obsidian mark, card, and chip runners for every renderer family bob-cli-s9.15.1 changed, triage each failure against the clean base, and fix in-scope regressions.

## Notes

[2026-12-02T12:34:43Z · bob-cli-s9.15.1.8.1.2--1] Surface sweep on cdba25d6 (clean tree, 23 runners, 1 retry each): PASS 6/23 — block-marks, frees-marks, keep-moving-marks, task-anatomy, command-chips-keymap, section-map. FAIL 17/23 — off-clock-link-chips (lp-OR11/OR12), event-link-times (lp-OR11/OR12 + shared-pill looks + row-height + progress-link), task-link-marks (cross-note + swap-rerender), snooze-marks (reading-tomato-regression), task-reqs (Ctrl+]/Alt+[ file/drop), task-drawers (requirement expansion + promote bold), copy-chips (Alt+Click), command-chips (Alt+Click author phase), cabinets (Obsidian SingletonSocket path-too-long, env), record-card (BOB_BIN unset, harness env), record-walk (no CDP page, env), title-block (surface-embed-record 1/65), frontmatter-takeover (bob null, harness env), bank-ui (queue-card-live/reading, invalid-fence, walk-learn), card-foot (BOB_BIN unset, harness env), home-cards (goal decoration + cursor + folds + __catalog spawn), intention-card (BOB_BIN unset, harness env). Full per-runner logs in /tmp/surface-sweep/ (*.log with attempt tails, *.log.try1/try2 full). Base-comparison worktree staged at /tmp/bob-plugins-base-52934af1 (detached 52934af1, outside shared checkout); monitored base sweep + fixed-env reruns to follow.

## Dependencies

- **Blocks:** [bob-cli-s9.15.1.8.1.3](bob-cli-s9.15.1.8.1.3.md) ◐ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.2.md) | [bob-cli-s9.15.1.8.1.2](bob-cli-s9.15.1.8.1.2.md) | 0 |
