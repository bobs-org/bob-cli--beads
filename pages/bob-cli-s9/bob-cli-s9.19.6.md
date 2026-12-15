# Bead: bob-cli-s9.19.6 — Scope github.com SSH multiplexing per the github\_mux decision

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.6` · **Size:** small
**Created:** 2026-12-04 04:01:47 EST · **Closed:** 2026-12-04 04:23:10 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

## Description

ssh-scope: in chezmoi, apply the github_mux decision to the managed github.conf include, keeping keepalives and connect timeouts on both host aliases, update its tests, apply on athena, and verify with ssh -G.

## Notes

[2026-12-04T09:22:59Z · bob-cli-s9.19.6] PROPOSED FOLLOW-UP: cronctl_test.sh "Run executes the job through cronrun as cron would" fails identically on the clean base tree (78b6ece8), unrelated to this phase

[2026-12-04T09:23:10Z · bob-cli-s9.19.6] github_mux=mac_only applied in chezmoi: private_github.conf is now a .tmpl, github-bob keeps ControlMaster/ControlPath/ControlPersist everywhere while github.com gets them only on darwin, both aliases keep ServerAliveInterval 15/ServerAliveCountMax 2/ConnectTimeout 10 everywhere. Tests: tailnet_ssh_identity_test.sh 12/12 pass incl. new per-OS split tests; hook hash/include-first tests green; just fmt-check+lint+nvim+hammerspoon+python pass; full bash suite 742/743 with the single cronctl failure reproduced identically on clean base 78b6ece8 (recorded as PROPOSED FOLLOW-UP). Applied on athena via chezmoi apply for that file: ssh -G github.com shows controlmaster false/no controlpath with keepalives, ssh -G github-bob shows controlmaster auto + cm-github-bob socket with keepalives. Mac preview via its own chezmoi execute-template renders both aliases multiplexed. No epic-symbol leftovers.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.6/README.md) | [bob-cli-s9.19.6](bob-cli-s9.19.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@9be2c31`](https://github.com/bbugyi200/dotfiles/commit/9be2c3154b25256717902fcf64d871fffef3343f) | feat(ssh): multiplex github.com only on the Mac | [bob-cli-s9.19.6](bob-cli-s9.19.6.md) | 2026-12-04 04:24:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.6][1] | Need full bead body including notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.6/README.md

<!-- sase:referenced-by:end -->
