# Bead: bob-cli-x2 — Agent-signed record notes

[Bead Pages](../README.md) / bob-cli-x2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.91.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.91.plan.md) · **Assignee:** `bob-cli-x2.land`
**Created:** 2026-12-11 11:58:27 EST · **Closed:** 2026-12-11 15:35:13 EST
**Plan:** [202612/agent\_signed\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agent_signed_record_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md

<!-- sase:links:end -->

## Description

When an agent adds a first-level note to a dated album record through bob, the note's italic lead names the agent right after the write minute (`*2026-12-11 11:22 · 🤖 research.91.grk* — body`). Bob takes the name from environment variables listed in host config and ships with the list empty, so bob has no SASE coupling. Human notes keep today's exact bytes. Every reader (bob-cli, Bob Ledger Tools, Bob Mac Capture) understands the signed lead before Bryan's config turns the feature on.

## Notes

[2026-12-11T17:28:56Z · bryanbugyi34@gmail.com] Sase agent names are only unique on a single machine, so we need to prepend the agent name with '<machine_name>.'. We don't need the username (we can assume it is always mine). The epic lander agent should make this improvement/correction before landing.

[2026-12-11T20:35:13Z · bob-cli-x2.land] Landed by bob-cli-x2.land.

VERIFIED (step 1): all 5 phases closed. Read every child note and the epic's commits f3b20fdc (x2.3), f969bc3b (x2.4), 73172297 (x2.5) in bob-cli, a71680b5 in bob-plugins (x2.1), 25def3e7/0602b3e6/b2e9b35e in bob-mac-capture (x2.2, exact-SHA macOS CI green per its note), and ccac579c in chezmoi (x2.5). Code matches the plan and DECISIONS: lead_glyph=robot (` · 🤖 NAME` with U+1F916, string-split classify_canonical), ai_agent_fallback=yes (chezmoi lists SASE_AGENT_NAME then AI_AGENT), sign_canonical=no (an unsigned canonical lead stays verbatim; a signed one is never signed twice), memory_feature_record=no (no decisions or glossary edits), memory_record_writes=yes (the records-only-through-bob rule is in chezmoi home/sase/memory/obsidian.md). Tidy never signs. Bob ships the list empty, and dry-run bytes equal commit bytes. Bench numbers are in x2.4 note #1, with no lane over 20%.

EPIC NOTE #1 (machine-name prefix), done in this landing: agent_signature::resolve_agent_signature now takes a host thunk and signs as HOST.VALUE, where HOST is bob's existing host label vault_sync::hostname_slug (HOSTNAME, else `hostname`, slugged). This keeps bob decoupled from SASE. The host is read only after the value passes the NAME grammar, and the qualified name must pass it too (<=64 chars), else agent_name_invalid and an unattributed write. A smoke test with a fresh debug build on apollo and HOSTNAME unset gave `*… · 🤖 apollo.bob-cli-x2.land* — Spicy broth` plus `🤖 signed as apollo.bob-cli-x2.land (SASE_AGENT_NAME)`; with both vars unset it gave today's unsigned bytes, and the AI_AGENT fallback signed apollo.claude-code_2-1-341_agent in capture JSON. No reader changes were needed: the Ledger Tools regex and the Mac scan accept dotted names up to 64 chars. Caveat: the Mac signs with bob's host label (kellys-mbp / kellys-macbook-pro-local, which drifts until bob-cli-ew pins its HostName), not SASE's id.machine_name `kellys_mbp`. Mac-local agent runs are rare. Lookup cost: one `hostname` spawn per signing invocation (capture caches it per request), and only when a signer resolves, so Mac panel keystroke lanes, which have no signer, are untouched. Tests: 3 new resolver units; capture unit tests pin HOSTNAME="Apollo Test" (slug apollo-test); CLI records/capture tests pin HOSTNAME=apollo. Docs (records.md, capture.md, configuration.md) and the chezmoi bob config comment now describe the HOST.NAME form.

EPIC-CAUSED ISSUE FIXED: just docs-check lint failed on reference word budgets. The phase notes called this pre-existing, but bob-docs count_words shows the epic pushed the pages over: before → after for configuration / json-outputs / vault-format were 5999/5998/5999 at a6805039 and 6113/6059/6042 at 73172297. Moved the detailed agent rules (name_env grammar, warnings, JSON null vs absent, ` · …` non-canonical) into the records.md#agent-signed-notes contract, which has no budget. Left terse pointers in the reference pages and trimmed a few redundant reference words; the pages are now 6000/6000/5998. With docs/reference/glossary.md regenerated, all of just docs-check passes: lint, drift, strict build, URLs, lychee, search, tutorial, media. Without that regeneration it fails only the pre-existing glossary drift (bob-cli-x6).

INTEGRATION (step 2): no non-epic bob-cli commits landed after the epic started (16:58Z). The bob-plugins and bob-mac-capture commits since then are all x2's own. Nothing duplicated or conflicted.

GATES: cargo fmt --check clean; the clippy gate (just lint) passes. just test: lib 9543 passed / 1 failed, cli 4909 passed / 2 failed, every other binary green. The only failures are the 3 pre-existing book-birth tests tracked by bob-cli-x3. epic-symbols: none.

FOLLOW-UP TRIAGE:
(a) x2.1 #1, bob-plugins docs:check glossary drift: confirmed; caused by pre-epic a6805039 (bob-cli-x0.3 edited glossary:ref-panel without docs-gen). Created bob-cli-x6 (task(ci), xsmall, ready).
(b) x2.3 #1 / x2.4 #3, book-birth test failures: duplicate of bob-cli-x3; recorded a +1 with independent repro.
(c) x2.3 #2 / x2.4 #4 / x2.5 #1, reference word budgets: declined as a follow-up because it was caused by this epic and is fixed in this landing (see above). No +1 on bob-cli-s2: json-outputs is back at the cap, not over.
Also noted on bob-cli-x1 that the resolver now returns host-qualified names.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-x2.1](bob-cli-x2.1.md) | Ledger Tools reads signed record-note leads | ✓ closed | small | 2026-12-11 | 1 | 1 |
| [bob-cli-x2.2](bob-cli-x2.2.md) | Mac Capture previews render signed leads | ✓ closed | small | 2026-12-11 | 1 | 3 |
| [bob-cli-x2.3](bob-cli-x2.3.md) | bob-cli signer config, resolver, lead grammar, and records CLI | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [bob-cli-x2.4](bob-cli-x2.4.md) | bob-cli capture surfaces sign record notes | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [bob-cli-x2.5](bob-cli-x2.5.md) | Turn the feature on in Bryan's config | ✓ closed | small | 2026-12-11 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x2: Agent-signed record notes [closed]"]
    n1["bob-cli-x2.1: Ledger Tools reads signed record-note leads [closed]"]
    n2["bob-cli-x2.2: Mac Capture previews render signed leads [closed]"]
    n3["bob-cli-x2.3: bob-cli signer config, resolver, lead grammar, and records CLI [closed]"]
    n4["bob-cli-x2.4: bob-cli capture surfaces sign record notes [closed]"]
    n5["bob-cli-x2.5: Turn the feature on in Bryan's config [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x2.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.1/README.md) | [bob-cli-x2.1](bob-cli-x2.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-x2.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x2.2.md) | [bob-cli-x2.2](bob-cli-x2.2.md) | 3 |
| [bbugyi200.apollo.bob-cli-x2.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.3/README.md) | [bob-cli-x2.3](bob-cli-x2.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-x2.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.4/README.md) | [bob-cli-x2.4](bob-cli-x2.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-x2.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.5/README.md) | [bob-cli-x2.5](bob-cli-x2.5.md) | 2 |
| [bbugyi200.apollo.bob-cli-x2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.land/README.md) | [bob-cli-x2](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@25def3e`](https://github.com/bobs-org/bob-mac-capture/commit/25def3e797e61eb084f707dcaeb6c2bf6bf7e87c) | feat(capture): render signed record note leads | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:09:39 EST |
| bob-plugins | [`bob-plugins@a71680b`](https://github.com/bobs-org/bob-plugins/commit/a71680b5c2704dc81f0a195a1f086c95c7ef3f40) | feat(record-links): read agent-signed italic stamp leads | [bob-cli-x2.1](bob-cli-x2.1.md) | 2026-12-11 12:18:07 EST |
| bob-mac-capture | [`bob-mac-capture@0602b3e`](https://github.com/bobs-org/bob-mac-capture/commit/0602b3e62a0b0c240e4ffb486efc8801862a6945) | fix(capture): build signed record note previews | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:25:28 EST |
| bob-mac-capture | [`bob-mac-capture@b2e9b35`](https://github.com/bobs-org/bob-mac-capture/commit/b2e9b35e9f5fdb543bd23d7d0ce1bdc462d2feed) | fix(capture): use shape style for actor lead | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:37:28 EST |
| bob-cli | [`f3b20fd`](https://github.com/bobs-org/bob-cli/commit/f3b20fdc17bba32f9db1f877436fd04d64a1a960) | feat(records): sign dated record notes with the configured agent name | [bob-cli-x2.3](bob-cli-x2.3.md) | 2026-12-11 13:32:50 EST |
| bob-cli | [`f969bc3`](https://github.com/bobs-org/bob-cli/commit/f969bc3bacb68f113b571a1608542a125d6f7930) | feat(capture): sign record notes with the configured agent name | [bob-cli-x2.4](bob-cli-x2.4.md) | 2026-12-11 14:38:46 EST |
| bob-cli | [`7317229`](https://github.com/bobs-org/bob-cli/commit/73172297db6167b81e589312c80e26681d9c139e) | docs(config): match the agent name grammar to its 64-character limit | [bob-cli-x2.5](bob-cli-x2.5.md) | 2026-12-11 14:50:52 EST |
| chezmoi | [`chezmoi@ccac579`](https://github.com/bbugyi200/dotfiles/commit/ccac579c6a93dbb620adc9ad6fc9d1b757dddb6b) | feat(bob-config): sign agent record notes with SASE\_AGENT\_NAME or AI\_AGENT | [bob-cli-x2.5](bob-cli-x2.5.md) | 2026-12-11 14:51:35 EST |
| bob-cli | [`9ce4b7f`](https://github.com/bobs-org/bob-cli/commit/9ce4b7f35014b8adfdc89e194673a29445d60911) | feat(records): qualify agent-signed record notes with the host label | [bob-cli-x2](README.md) | 2026-12-11 15:36:32 EST |
| chezmoi | [`chezmoi@9c03f07`](https://github.com/bbugyi200/dotfiles/commit/9c03f07a25129eae34be9fa83f351e06d75bc253) | docs(bob-config): note that agent signatures carry this host's label | [bob-cli-x2](README.md) | 2026-12-11 15:37:15 EST |
| bob-cli--plans | [`bob-cli--plans@1701665`](https://github.com/bobs-org/bob-cli--plans/commit/17016658cdbb997a1933c0acbddc0a98d6879faa) | chore(plans): mark agent\_signed\_record\_notes done | [bob-cli-x2](README.md) | 2026-12-11 15:37:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x0.land][1] | Check x2 epic status | 2 |
| read-by | [agent:bob-cli-x2.4][2] | Need epic context and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.4/README.md

<!-- sase:referenced-by:end -->
