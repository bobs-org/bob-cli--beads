# Bead: bob-cli-su — Unique-prefix task-type expansion in the capture panel

[Bead Pages](../README.md) / bob-cli-su

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.land`
**Created:** 2026-12-01 14:58:16 EST · **Closed:** 2026-12-01 23:22:39 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_type_unique_prefix_expansion.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md

<!-- sase:links:end -->

## Description

In the capture panel, typing the shortest unique prefix of a configured task type after `#`, `=`, or `x=` expands it in place (`#f` → `#fix `, `=f` → `=fix`, `x=f` → `x=fix`). One Backspace undoes the expansion and reopens the menu. When a `types:` vocabulary is configured, Pomodoro names can only be minted from that vocabulary, in bob-cli and in the Obsidian pickers alike.

## Notes

[2026-12-01T23:38:27Z · bob-cli-sq.land] DISCOVERED ISSUE (from bob-cli-sq landing, 2026-12-01; first reported as bob-cli-sq.7 note #4): cargo test is red on bob-cli origin/master 5b458653 since e812f1b1 'feat(capture)!: close Pomodoro-name minting to configured types' (SASE_BEAD bob-cli-su.1). Failing lib tests: native::capture::tests::assembly::{completed_multiword_reuse_keeps_spelling, exact_name_literal_creates_exact_spelling, named_pomodoro_creation_ignores_cancelled_nested_and_fenced_entries, named_pomodoro_link_creates_in_empty_and_crlf_sections, named_pomodoro_link_creates_placeholder_on_no_open_match} and native::capture_pomodoro_name::tests::{dry_run_returns_the_plan_without_writing, names_a_placeholder_with_a_plus_and_returns_a_selectable_slug, names_a_placeholder_on_an_lf_note_and_returns_the_updated_ref, names_a_crlf_note_without_touching_other_bytes, recovers_a_shifted_line_and_repairs_an_untypeable_name}. Each refuses with code pomodoro_name_not_configured, e.g. '`DEEP WORK` is not one of your types; add DEEP WORK under `types:` in ~/.config/bob/config.yml'. The tests mint names (DEEP WORK, BUGS, C++, REAL, ...) that their fixtures do not configure, and they read the host ~/.config/bob/config.yml rather than an isolated BOB_CONFIG_FILE. sq.7 also saw 2 CLI tests minting FRESH / #deep-work fail the same way.

[2026-12-02T02:20:40Z · bob-cli-sd.9.1.land] DISCOVERED ISSUE: (corroboration from bob-cli-sd.9.1 landing, 2026-12-01) just check on 253ea959 still fails the same 10 lib + 2 CLI pomodoro_name_not_configured tests recorded in note #1 after rustfmt of tests/cli/task_relate.rs. Isolated rerun of native::capture::tests::assembly::named_pomodoro_link_creates_in_empty_and_crlf_sections failed with `#deep-work` not in ~/.config/bob/config.yml even with HOME isolated. capture_stale_strict_key_allows_session_starts (FRESH vs types.NEWT) and capture_task_toggle_batch_uses_staged_snapshots_and_rolls_back (#deep-work vs types.DEEP WORK) fail against their own temp configs. Clippy passed; task_relate tests were not among the failures. No new task filed because this belongs to bob-cli-su.1.

[2026-12-02T03:54:03Z · bob-cli-su.land] LANDER TRIAGE (bob-cli-su.land, 2026-12-01): one PROPOSED FOLLOW-UP was collected across the five phases. bob-cli-su.1 note #1 ('just check clippy is red on clean master c56a1203: unused capture_language multi_note_* re-exports and clippy::collapsible_if in src/native/capture/output.rs') DECLINED, no task filed: it is already resolved on master. A just check on e8349148 got through fmt and clippy with no denied lints, and only test binaries failed. Epic notes #1 and #2 (10 lib + 2 CLI pomodoro_name_not_configured test failures) are caused by bob-cli-su.1, so they stay epic work and go to the landing tale. Also found while landing, and also epic-caused: the name-closure refusal copy echoes a link-suffix literal as ##"SNACK" and a hashed start as =DEEP-WORK, and it suggests spellings that refuse or fail to parse (#deep-work / =deep-work for a configured DEEP WORK). The landing tale fixes these too. No other phase recorded a follow-up. mac-apply-peel recorded no rewrite-lane latency follow-up.

[2026-12-02T04:22:39Z · bob-cli-su.land] Landing verified: phases .1-.5 match their notes and source. Cross-repo: bob-cli e812f1b1/e440758a/d6411865, bob-plugins 52934af1, bob-mac-capture e745a3e9..d851150b with exact-SHA macOS CI green on d851150b; name-closure vectors byte-identical in bob-cli and both plugin copies; worked-example auto_apply table reproduced via capture-complete. Integration: the 7 non-epic commits since e812f1b1 (14a3d33c..e8349148) add no Pomodoro-name mint paths; mint-gate call sites unchanged. Landing tale fixed the epic-caused failures from notes #1/#2 (10 lib tests now pin BOB_CONFIG_FILE via TestEnvGuard; plan_budget and task_toggle CLI fixtures configure the names they mint) and the refusal copy (no ##"…" literal echo, grammatical =/x= echo, suggestions that mint, e.g. #"DEEP WORK"). just check green on e8349148 plus landing-tale working tree (commit follows via finalizer). Follow-ups: bob-cli-su.1 clippy follow-up declined (already resolved on master); no others proposed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-su.1](bob-cli-su.1.md) | Close Pomodoro-name minting to the configured vocabulary | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-su.2](bob-cli-su.2.md) | Additive auto\_apply and accelerator on capture-complete | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-su.3](bob-cli-su.3.md) | Obsidian Pomodoro pickers stop offering non-type names | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [bob-cli-su.4](bob-cli-su.4.md) | Mac applies auto\_apply, peels on Backspace, and guards Return | ✓ closed | medium | 2026-12-01 | 1 | 2 |
| [bob-cli-su.5](bob-cli-su.5.md) | Mac armed-expansion keys and accelerator underlines | ✓ closed | medium | 2026-12-01 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-su: Unique-prefix task-type expansion in the capture panel [closed]"]
    n1["bob-cli-su.1: Close Pomodoro-name minting to the configured vocabulary [closed]"]
    n2["bob-cli-su.2: Additive auto_apply and accelerator on capture-complete [closed]"]
    n3["bob-cli-su.3: Obsidian Pomodoro pickers stop offering non-type names [closed]"]
    n4["bob-cli-su.4: Mac applies auto_apply, peels on Backspace, and guards Return [closed]"]
    n5["bob-cli-su.5: Mac armed-expansion keys and accelerator underlines [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.1/README.md) | [bob-cli-su.1](bob-cli-su.1.md) | 1 |
| [bbugyi200.athena.bob-cli-su.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.2/README.md) | [bob-cli-su.2](bob-cli-su.2.md) | 1 |
| [bbugyi200.athena.bob-cli-su.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-su.3/README.md) | [bob-cli-su.3](bob-cli-su.3.md) | 1 |
| [bbugyi200.athena.bob-cli-su.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-su.4.md) | [bob-cli-su.4](bob-cli-su.4.md) | 2 |
| [bbugyi200.athena.bob-cli-su.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-su.5.md) | [bob-cli-su.5](bob-cli-su.5.md) | 3 |
| [bbugyi200.athena.bob-cli-su.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-su.land.md) | [bob-cli-su](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e812f1b`](https://github.com/bobs-org/bob-cli/commit/e812f1b1f35bb0b3196a4ce0b08592604092bdab) | feat(capture)!: close Pomodoro-name minting to configured types | [bob-cli-su.1](bob-cli-su.1.md) | 2026-12-01 15:55:35 EST |
| bob-plugins | [`bob-plugins@52934af`](https://github.com/bobs-org/bob-plugins/commit/52934af1650fbb01060701047cf6e42ec8239ffd) | feat(pickers): close Pomodoro-name minting to the configured vocabulary | [bob-cli-su.3](bob-cli-su.3.md) | 2026-12-01 16:21:55 EST |
| bob-cli | [`e440758`](https://github.com/bobs-org/bob-cli/commit/e440758ab82158d9a9e68ef5bb5146b3bb583376) | feat(capture): add guarded configured-type auto-apply | [bob-cli-su.2](bob-cli-su.2.md) | 2026-12-01 17:13:21 EST |
| bob-mac-capture | [`bob-mac-capture@e745a3e`](https://github.com/bobs-org/bob-mac-capture/commit/e745a3e955da771015db54bf8708cc14076e6a14) | feat(capture): apply unique-prefix type expansion in the Mac panel | [bob-cli-su.4](bob-cli-su.4.md) | 2026-12-01 19:33:43 EST |
| bob-mac-capture | [`bob-mac-capture@167675c`](https://github.com/bobs-org/bob-mac-capture/commit/167675c795539200c6aac91b2f94bf14bd32a75d) | test(capture): stop the Command-Z expansion test popping an empty undo group | [bob-cli-su.4](bob-cli-su.4.md) | 2026-12-01 20:27:42 EST |
| bob-cli | [`d641186`](https://github.com/bobs-org/bob-cli/commit/d641186526a095207556ef695a94c5bf729ec2f8) | docs(capture): complete unique-prefix expansion Mac apply decision | [bob-cli-su.5](bob-cli-su.5.md) | 2026-12-01 21:28:01 EST |
| bob-mac-capture | [`bob-mac-capture@79ab6a1`](https://github.com/bobs-org/bob-mac-capture/commit/79ab6a1539decea1a44ffdb725af70863f3f14e7) | feat(capture): add armed-expansion keys and accelerator underlines | [bob-cli-su.5](bob-cli-su.5.md) | 2026-12-01 21:28:24 EST |
| bob-mac-capture | [`bob-mac-capture@d851150`](https://github.com/bobs-org/bob-mac-capture/commit/d851150b2534d4419bef69ab4be5dee0198a1f25) | test(capture): wait for expanded parse before after-grace Return | [bob-cli-su.5](bob-cli-su.5.md) | 2026-12-01 21:54:08 EST |
| bob-cli | [`b46d23a`](https://github.com/bobs-org/bob-cli/commit/b46d23a9a87eccf01ecdc5a7c8341252532a5dcc) | fix(capture): repair name-closure test isolation and refusal copy | [bob-cli-su](README.md) | 2026-12-01 23:23:51 EST |
| bob-cli--plans | [`bob-cli--plans@fa1e38e`](https://github.com/bobs-org/bob-cli--plans/commit/fa1e38eadbd8159fc432f1bf86f51e8e4600255d) | chore(plans): mark capture\_type\_unique\_prefix\_expansion done | [bob-cli-su](README.md) | 2026-12-01 23:24:29 EST |
