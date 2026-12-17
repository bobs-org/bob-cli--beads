# Bead: bob-cli-10p — Cold sase agent url lookup takes 2.58–3.59s and races the 3s research capture hook timeout

[Bead Pages](../README.md) / bob-cli-10p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.land/README.md) · **Size:** medium
**Created:** 2026-12-17 17:49:35 EST

## Description

Proposed by bob-cli-10k.2 (note #3). External repo: sase (opened via /sase_repo). Profiling points to AgentIdentitySnapshot.current() -> _discover_known_owner_roots collecting all project inventories for foreign-owner discovery on every cold invocation. Optimize or cache that shared read without bypassing owner, session, or branch resolution.

---

\## Bug

- **Location:** `sase:src/sase/core/agent_identity_facade.py::AgentIdentitySnapshot.current/_discover_known_owner_roots`

Run '/usr/bin/time -f elapsed=%es sase agent url research.9n.final --cwd .' in a Bob workspace. bob-cli-10k.2 measured 2.77–3.59s across repeated calls with the installed Rust binding after deferring recovery imports; bob-cli-10k.land reproduced 2.58s on an idle Bob workspace.

bob_research_capture enforces a 3s timeout on 'sase agent url <prefix>.final --cwd <target-parent>' (chezmoi/home/bin/executable_bob_research_capture). When cold lookup exceeds 3s, linked research publications silently fall back to crediting the linker agent instead of the synthesis lead.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10p: Cold sase agent url lookup takes 2.58–3.59s and races the 3s research capture hook timeout [open]"]
```
