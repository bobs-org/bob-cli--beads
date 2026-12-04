# Bead: bob-cli-s9.19.6 — Scope github.com SSH multiplexing per the github\_mux decision

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.6` · **Size:** small
**Created:** 2026-12-04 04:01:47 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

## Description

ssh-scope: in chezmoi, apply the github_mux decision to the managed github.conf include, keeping keepalives and connect timeouts on both host aliases, update its tests, apply on athena, and verify with ssh -G.

## Notes

[2026-12-04T09:22:59Z · bob-cli-s9.19.6] PROPOSED FOLLOW-UP: cronctl_test.sh "Run executes the job through cronrun as cron would" fails identically on the clean base tree (78b6ece8), unrelated to this phase

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.6/README.md) | [bob-cli-s9.19.6](bob-cli-s9.19.6.md) | 0 |
