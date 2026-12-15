# Bead: bob-cli-d7.3 — Make the completion PTY and zpty tests load-tolerant

[Bead Pages](../README.md) / [bob-cli-d7](README.md) / bob-cli-d7.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.14v](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.14v.md) · **Assignee:** `bob-cli-d7.3` · **Size:** medium
**Created:** 2026-10-27 14:54:31 EDT · **Closed:** 2026-10-27 15:41:51 EDT
**Plan:** [202610/backlog\_batch\_a1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/backlog_batch_a1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-d9][1] | Recent test-only load-tolerance work on completion tests may offer a useful strategy, though the plugin runner and assertion are distinct. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-d9/README.md

<!-- sase:links:end -->

## Description

completion-load-flakes: reproduce the bash and zsh completion driver failures under load, pin test-only deadlines and replace fixed sleeps with bounded readiness waits, prove repeated loaded runs pass, and close bob-cli-8q.

## Notes

[2026-10-27T19:18:34Z · bob-cli-d7.3] The shared test-only completion deadline also covers tests/cli/aliases.rs::complete_values, so bob-cli-b9 is covered for the next epic to re-check; bob-cli-b9 remains open. Historical bob-cli-8q baseline: 1/1 loaded failure, 0/1 isolated rerun; local pre-fix PTY attempts skipped due the invalid zpty -t usage. Post-fix: 5 consecutive loaded completion-module runs passed (116 each, 0/580 failures). The phase worker will close only bob-cli-d7.3 as instructed.

[2026-10-27T19:41:51Z · bob-cli-d7.3--2] Both monitored full just check runs passed (first and required second run, exit 0); five loaded completion-module runs passed at 116 each with 0/580 failures. epic-symbols reported no entries. Closed only bob-cli-d7.3.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-d7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.3.md) | [bob-cli-d7.3](bob-cli-d7.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f00854b`](https://github.com/bobs-org/bob-cli/commit/f00854be21c20a101dbe4404f98d178fef0f6740) | test(completion): make PTY drivers tolerate load | [bob-cli-d7.3](bob-cli-d7.3.md) | 2026-10-27 15:50:57 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ar--1][1] | Check the active child scope for causal overlap with the plugin command-mode FIFO test | 1 |
| read-by | [agent:bob-cli-d7.3--2][2] | Confirm phase scope and design context before closing after monitored checks | 1 |
| read-by | [agent:bob-cli-dd.2][3] | Need related load-tolerance strategy for test-only flake | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ar.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.2/README.md

<!-- sase:referenced-by:end -->
