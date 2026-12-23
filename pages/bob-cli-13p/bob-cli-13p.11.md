# Bead: bob-cli-13p.11 — Prove the whole flow and publish the guide

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.11` · **Size:** medium
**Created:** 2026-12-22 16:25:58 EST · **Closed:** 2026-12-23 04:05:09 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

accept: run the end-to-end cases on a scratch vault, confirm what is deployed, publish the how-to guide, and write any approved memory records.

## Notes

[2026-12-23T09:02:50Z · bob-cli-13p.11] Screenshots from the scratch vault (light, dark and forced colors in one sheet per scene) and the two acceptance scripts. Same files as artifacts on apollo: pills file:explicit:e4c6e8ea21103eab90487911, flow file:explicit:f500427b5fe67bdb9781f336, ask card file:explicit:7609b29f4bdc90d2236f1c2e, Obsidian script file:explicit:46e3e4c341966a02387d07c4, CLI script file:explicit:fccde8f5f59beaf3aea4d33d.

🔒 todo-pills.png
🔒 todo-flow.png
🔒 todo-ask-card.png
🔒 accept-todos-e2e.cjs
🔒 accept\_cli.py

[2026-12-23T09:04:40Z · bob-cli-13p.11] PROPOSED FOLLOW-UP: Commit the task-TODO reopen, promotion and flow cases as a bob-plugins real-Obsidian e2e. The unit tests stub the lifecycle API and miss the Ctrl+Enter gesture guard, so they passed while two defects shipped (the ^prj reopen never showed the ask card; Enter did not close a card opened by Ctrl+Enter). accept-todos-e2e.cjs, attached to this bead, already covers these cases and can be the starting point.

[2026-12-23T09:04:49Z · bob-cli-13p.11] PROPOSED FOLLOW-UP: The sase_artifact skill is out of date (sase, not bob-cli). It documents -n/--label and says the command moves the file; the CLI takes -l/--label and copies unless --move is given, so the documented command exits with an error. Also seen, not diagnosed: a batch of sase artifact create --bead calls ran past 2 minutes with no output, while the same calls without --bead took about 7 s each.

[2026-12-23T09:05:09Z · bob-cli-13p.11] Accepted on scratch vaults in real Obsidian (athena) and with the current bob build; nothing was dispatched and the live vault was not used for cases.

VERIFIED: the ^tasks-todos wording counts 0. Capture, Tags, Delegate, promotion and explicit reopen each ask once; Enter never approves; a changed marker invalidates the approval; a repeated tag stays quiet; a hand-typed #agent shows the warning pill and no card; requests report 1; the sase-bob worker description names the count; resolving the last marker removes every pill. Light, dark and forced colors viewed, labels checked, screenshots attached.

TWO DEFECTS FOUND AND FIXED in bob-plugins: (1) reopening a cancelled #agent ^prj task was only refused, because bob-ledger-tools dropped bob's agentTodo report (1.199.1); (2) Enter did not close a card opened by Ctrl+Enter (task-status-cycler 1.71.1). Both retested in Obsidian with the exact bytes now deployed on apollo.

CHECKS: cargo fmt, clippy and all cargo tests pass; just docs-check passes; bob-plugins unit 14075 pass, 0 fail, 9 skipped, perf 62/62, validate 14/14. sase-bob tests were not rerun.

DOCS AND MEMORY: guide docs/guides/finish-a-task-before-an-agent.md; one decision strand and one glossary strand, as approved.

NOT YET UPDATED (no sync was forced): bob is 0.10.0+174 on apollo and athena (no capture, split or reopen gate) and +180 on the Mac (capture gate only): just install in the bob-cli checkout; the Mac takes a CI build. Plugins are current on apollo only; athena and the Mac need bob plugins sync. The Mac app is 0.1.0+1027.g562830e, without the card: just install ~/Applications in bob-mac-capture. sase-bob on apollo (e164684) lacks the worker TODO line: git pull in its checkout. These commands come from the docs and were not run.

NOT VERIFIED: nobody has clicked the card in the installed Mac app; evidence there is CI and phase 9's panel probe.

## Attachments

- 🔒 accept-todos-e2e.cjs · text/plain · 22.9062 KiB (private attachment)
- 🔒 accept\_cli.py · text/x-python · 6.65234 KiB (private attachment)
- 🔒 todo-ask-card.png · image/png · 3112×3370 · 697.354 KiB (private attachment)
- 🔒 todo-flow.png · image/png · 3112×2530 · 854.676 KiB (private attachment)
- 🔒 todo-pills.png · image/png · 2740×4170 · 837.033 KiB (private attachment)

## Dependencies

- **Depends on:** [bob-cli-13p.10](bob-cli-13p.10.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13p.8](bob-cli-13p.8.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13p.9](bob-cli-13p.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md) | [bob-cli-13p.11](bob-cli-13p.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b3e1142`](https://github.com/bobs-org/bob-cli/commit/b3e11428b8daad6c177aa4023489b5d746f205b9) | docs(tasks): show how to finish a task before handing it to an agent | [bob-cli-13p.11](bob-cli-13p.11.md) | 2026-12-23 04:06:20 EST |
| bob-plugins | [`bob-plugins@a9692fd`](https://github.com/bobs-org/bob-plugins/commit/a9692fd8fe5053db12bad69fab2e4634b5c9a234) | fix(tasks): ask before reopening a cancelled agent project with TODOs | [bob-cli-13p.11](bob-cli-13p.11.md) | 2026-12-23 04:07:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Check existing notes before recording mine | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md

<!-- sase:referenced-by:end -->
