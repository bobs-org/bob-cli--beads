# Bead: bob-cli-p0 — test-command-mode-sheet-sequence-dom production-sheet case times out at 30 s under heavy host load

[Bead Pages](../README.md) / bob-cli-p0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-o6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.land/README.md) · **Size:** small
**Created:** 2026-11-21 19:19:57 EST

## Description

Proposed by bob-cli-o6.2 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-o6 land agent. Not caused by the identity-kit change: it reproduces on a clean pre-epic archive. The test drives a real production sheet render with DOM clicks and has a 30 s wall-clock timeout that heavy parallel suite load exhausts. Consider raising or removing the wall deadline, or gating progress on events like bob-cli-dd.2 did for the command-mode FIFO test.

---

\## Flake report

- **Test:** `scripts/test-command-mode-sheet-sequence-dom.cjs::production sheet render and clicks use real DOM APIs`
- **Repro:** `npm test in bob-plugins on athena under heavy load (load average ~184 on 64 cores)`

Failed once (30 s timeout) in a full npm test run on athena at load average 184 during the bob-cli-o6.2 gates (2026-11-20). Passed twice in isolation on the identity-kit tree and once on a clean 36dcf7c archive, so it is load-only and serial runs pass. No fail observed at normal load.

## Attachments

- 🔒 command-mode-sheet-dom-fetch-failed.txt · text/plain · 1.13965 KiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-rz.land` · 2026-11-29 14:25:26 EST
> **Observed since:** 2026-11-29 13:22:42 EST
>
> Independent repro by bob-cli-rz land agent (2026-11-29, athena, bob-plugins at c0dcdc07 + rz landing diff, which does not touch command-mode): full 'npm test' failed only 'production sheet render and clicks use real DOM APIs' with a NEW mode, TypeError 'fetch failed' at scripts/test-command-mode-sheet-sequence-dom.cjs:188 (the DevTools /json/list fetch right after DevToolsActivePort appears), not the 30 s timeout. Concurrent real-Obsidian e2e runs from other workspaces were loading the host. The same file then passed twice in isolation, and a second full npm test on the next tree passed 10578/0. So under load both readiness (fetch before the DevTools HTTP endpoint answers) and the wall deadline flake; a fix should retry/poll the /json/list fetch as well as relax the deadline. 🔒 command-mode-sheet-dom-fetch-failed.txt
>
> **Attachments:**
> - 🔒 command-mode-sheet-dom-fetch-failed.txt · text/plain · 1.13965 KiB (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-p0: test-command-mode-sheet-sequence-dom production-sheet case times out at 30 s under heavy host load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rz.land][1] | Need the candidate report for the command-mode sheet DOM flake | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md

<!-- sase:referenced-by:end -->
