# Bead: bob-cli-15g.1.9 — Update every machine and install the job switched off

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.9` · **Size:** small
**Created:** 2026-12-23 21:07:34 EST · **Closed:** 2026-12-24 07:28:24 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

rollout: confirm all three hosts run the new builds, then commit the chezmoi config, cron job and route with the switch off.

## Notes

[2026-12-24T12:21:59Z · bob-cli-15g.1.9] Progress: athena, apollo and the Mac all run bob 0.10.0+241.gf354f4a, the drill commit (checked with scripts/dev/bob-host-currency --commit f354f4a1e; athena and apollo compiled it, the Mac took the CI build). Both servers run sase-bob a442db5, the launch-time fix, and their SASE services restarted after it landed. The chezmoi change (gkeep.sync: off with its comment, and the bob-gkeep-sync job on athena) passes cronctl check, a cronrun dry run, the 53 bash test files, keep-sorted and the Markdown check. No route was added, because sase_bob_route = dev. Remaining: after the chezmoi commit is pushed, converge the crontabs, apply config.yml, and see one logged cron run exit 0 with the switch off. A staged monitor does that and its follow-up closes this bead.

[2026-12-24T12:22:24Z · bob-cli-15g.1.9] PROPOSED FOLLOW-UP: bob nightly exits 1 when another host pushes the vault during its task archive step — on 2026-12-23 and 2026-12-24 step 2/10 on athena ended with "bob task archive: git push failed with exit code 1" (rejected, fetch first). The vault-sync step at the end of the same run then merged and pushed, so no work was lost, but cron mails a failure. Older than this epic and unrelated to Keep. Task archive could leave the push to that last vault-sync, or fetch, merge and retry once.

[2026-12-24T12:28:24Z · bob-cli-15g.1.9--1] Rollout verified with the switch off. bob 0.10.0+241.gf354f4a runs on athena, apollo and the Mac (bob --version over ssh); both servers run sase-bob a442db5 (note 1). chezmoi 85af4462 is pushed; cronctl status reports athena, apollo and mac in_sync at that commit, and only athena has the bob-gkeep-sync job. gkeep.sync: off is in ~/.config/bob/config.yml on all three hosts. The first cron run on athena, 2026-12-24T12:25:01Z, ended exit=0 in 0s. Its log does not name the switch because the job uses -q; that it stopped on the switch is shown by sync.rs returning before the token read when the switch is off, by the test the_switch_is_off_by_default_and_never_asks_keep, and by ~/.local/state/bob-cli/gkeep being unwritten since 2026-12-22. sase bob scan --dry-run exits 0 and bob_sase.routes has no sase_bob entry, per sase_bob_route = dev. Turning the switch on is Bryan's step; the sase-bob alias goes in dev.md.

## Dependencies

- **Depends on:** [bob-cli-15g.1.2](bob-cli-15g.1.2.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [bob-cli-15g.1.8](bob-cli-15g.1.8.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15g.1.9.md) | [bob-cli-15g.1.9](bob-cli-15g.1.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@85af446`](https://github.com/bbugyi200/dotfiles/commit/85af4462c2aeb1124b3b7e6a2beb0a7c0568fff2) | feat(bob): install the Google Keep agent job, switched off | [bob-cli-15g.1.9](bob-cli-15g.1.9.md) | 2026-12-24 07:23:05 EST |
