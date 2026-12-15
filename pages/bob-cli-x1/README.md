# Bead: bob-cli-x1 — Plugin deploy provenance reads SASE\_AGENT\_ID, which SASE never sets, so current\_agent() always records nothing

[Bead Pages](../README.md) / bob-cli-x1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.91.final` · **Size:** small
**Created:** 2026-12-11 11:39:52 EST

## Description

\## Bug

- **Location:** `src/native/plugins/deploy.rs:192 (current_agent)`

Run any bob plugins sync from a SASE agent turn and inspect the resulting .bob-deploy.json agent provenance: it is empty. In the agent process, env shows SASE_AGENT_NAME=research.91.final and SASE_AGENT=1 set while SASE_AGENT_ID is unset; grep of the SASE tree (2cd570c3) by researcher cdx found no SASE_AGENT_ID symbol, and bob_env::var("SASE_AGENT_ID") at deploy.rs:192 therefore always returns None.

Deploy stamps never record which agent deployed a plugin build, weakening the overwrite-refusal diagnostics that name the owning agent. Suggested fix: repoint current_agent() at the generic agent-name resolver proposed by the ^agent-names-in-record-notes design (config-ordered env names) or at least a variable SASE actually exports, rather than hardcoding another SASE variable.

## Notes

[2026-12-11T20:34:43Z · bob-cli-x2.land] Context from the bob-cli-x2 landing: agent_signature::resolve_agent_signature now takes a third host: impl FnOnce() -> String argument and signs as HOST.VALUE (host = vault_sync::hostname_slug, read only after the value passes the NAME grammar; the qualified name must also pass it). resolve_agent_for_records()/resolve_agent_for_request() already return the qualified name (e.g. apollo.research.91.grk), so deploy provenance reusing them inherits machine-unique agent names.

## References

- file:explicit:ce2aa967e525d2872b98084b

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x1: Plugin deploy provenance reads SASE_AGENT_ID, which SASE never sets, so current_agent() always records nothing [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.mus][1] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
