# Bead: bob-cli-8a — bob capture swallows unknown flags as task text, so Bob Mac Capture's --require-pull-in-choice fallback can never fire

[Bead Pages](../README.md) / bob-cli-8a

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.1n.linker.w0` · **Size:** small
**Created:** 2026-10-16 08:17:34 EDT · **Closed:** 2026-11-18 01:41:04 EST

## Previously Closed

> ↺ Closed 2026-10-24T11:27:00Z · done
>
> (none)
>
> Reopened 2026-11-04T17:50:25Z by a +1 from @bob-cli-go.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-c4][1] | Closed task whose fix (0afeb2f3) introduced capture_flag_guard and this help wording |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-c4/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-mac-capture Sources/CaptureCore/BobProcessClient.swift isUnsupportedGuardFlagFailure; bob-cli src/native/capture/cli.rs text_arg`

Against a throwaway vault (`BOB_DIR` and `XDG_STATE_HOME` set to a temp dir, `mac_inbox.md` present), with today's bob (`~/.cargo/bin/bob`, bob-cli master `ca88db38`):

\```bash
bob capture --format json --require-pull-in-choice-x -- hi; echo "exit=$?"
\# {"ok":true,"dry_run":false,...,"text":"--require-pull-in-choice-x -- hi",
\#  "task_line":"- [ ] #task --require-pull-in-choice-x -- hi [created::2026-10-16]",...}
\# exit=0
\```

`bob capture`'s `TEXT` positional is `trailing_var_arg(true)` plus `allow_hyphen_values(true)` (`src/native/capture/cli.rs` `text_arg`), so an unknown `--flag` in Bob Mac Capture's argv order (`capture --format json <flag> -- <draft>`) becomes the start of TEXT: bob captures the flag, the `--`, and the whole draft as one task and exits 0. No "unexpected argument" error is ever printed.

`BobProcessClient.capture` sends `--require-pull-in-choice` and relies on `isUnsupportedGuardFlagFailure` (exit 2 + "unexpected argument '--require-pull-in-choice'") to fall back for an older bob. That branch can never fire for `bob capture`, so an older bob without the guard flag writes a garbage task containing the draft instead of falling back.


Low frequency (Bryan normally updates bob and the app together), but the failure mode is silent vault corruption: a junk inbox task holding the flag text and the entire draft, reported to the app as a successful capture. Any future internal capture flag shares the hazard; the saved-templates epic plans an identity gate for `--template-origin` for exactly this reason. Fix options: gate the guard flag on a positive capability bob already advertises (for example `pull_in.supported` from a preview of the same executable identity) and delete the dead fallback, or have bob refuse unknown `--long` options that appear before `--`.

## Notes

[2026-10-16T16:00:24Z · bob-cli-8b.land] bob-cli-8b.land: bob-cli-8b hit the same root cause for the hidden --template-origin flag and worked around it in the Mac app only: BobProcessClient sends --template-origin only after a capture-templates list from the same executable identityToken succeeded (bob-mac-capture Sources/CaptureCore/BobProcessClient.swift ~298-310, 403-409). That identity gate is a precedent for --require-pull-in-choice; a bob-side fix for unknown-flag swallowing would make both gates unnecessary.

[2026-10-24T11:27:00Z · bob-cli-an.6.6.6.land] Verified on this tree after the short-cluster walker in src/native/capture_flag_guard.rs. consume_short_cluster walks mixed switch+value clusters (-nf json, -nfjson, equals-only -c combined with another declared short) and then sees --bogus. Unknown alphabetic long flags in option position exit 2 with the clap unexpected-argument error (JSON via --format json). Isolated-vault probes leave the inbox and capture-templates shelf unchanged. Integration cargo test --test cli capture::flag_guard: 9 passed, including capture-complete --cursor 0 --format json --bogus. Unit tests include mixed clusters, attached-value TEXT on -fn json, undeclared cluster TEXT, and guard_specs_match_clap_declarations against build_cli(). just check green (cargo fmt --check, clippy -D unused, CLI suites). Decision capture_flag_guard=refuse honored. Mac pull-in argv tests now omit --require-pull-in-choice unless a same-executable preview had pull_in.supported; guard-refusal first obtains a capability-bearing no-offer preview then a write-only refusal via FAKE_BOB_CAPTURE_WRITE_STDOUT. just portable-check 1555/0. Known b7 RefsLibraryTests remain out of scope.

[2026-11-06T00:52:42Z · bob-cli-h8.land] Narrowing note from the bob-cli-h8 land agent (per the h8 audit plan), 2026-11-05 after bob-cli-h0 landed: long unknown flags are refused ('bob capture --dry-run -f json --oops -- hello' -> {"error":"unexpected argument '--oops' found","ok":false}). Short unknown flags are still swallowed as TEXT ('bob capture --dry-run -f json -o -- hello' -> ok:true, task_line '- [ ] #task -o -- hello'), with installed bob 0.4.0 on athena in an isolated temp vault. The remaining scope is the short-flag half of the bob-cli-go.land +1.

[2026-11-18T06:41:04Z · bob-cli-n5.land] Fixed by bob-cli-n5.2 (bob-cli f2a61792): src/native/capture_flag_guard.rs find_unknown_flag now refuses unknown ASCII-alphabetic short options (alone or in a mixed known cluster) in option position for capture, capture-parse, capture-rewrite, capture-complete and capture-templates save; bare -, numeric -N/--N, '- foo', non-ASCII and anything after -- stay literal. Lander verified on master f1d98b7f with a fresh debug build in a throwaway vault: 'bob capture --dry-run -f json -o -- hello' -> {"error":"unexpected argument '-o' found","ok":false} exit 2 (narrowing note #3 / +1 repro); 'bob capture-parse -f json -b /tmp -- "@a+x > @c"' -> unexpected argument '-b' exit 2 (+1 repro); '--oops' still refused; 'bob capture -- -o hello' keeps '-o hello' literal. cargo test --lib capture_flag_guard 12/12, cargo test --test cli capture::flag_guard 11/11, sase tool run check succeeded, just docs-check passed. Bob Mac Capture and bob-mail plugin callers all pass -- before draft text, so no client breaks.

## +1 Evidence

> **+1** by `bob-cli-go.land` · 2026-11-04 12:50:25 EST
> **Observed since:** 2026-11-04 12:50:25 EST
>
> Proposed by bob-cli-go.13 note #1 (PROPOSED FOLLOW-UP); triaged by bob-cli-go.land. The 8a fix refuses unknown LONG flags but short flags are still swallowed as TEXT. Reproduced by the lander on bob-cli master a6c55cbb (contains the 8a close), using a debug build in a throwaway vault: 'bob capture --dry-run -f json -o -- hello' exits 0 with task_line '- [ ] #task -o -- hello', while '--oops' now errors 'unexpected argument'. capture-parse has the same gap: 'bob capture-parse -f json -b /tmp -- "@a+x > @c"' reports input '-b /tmp -- @a+x > @c' and mode task. Remediation: extend the unknown-option refusal before '--' to single-dash short flags (keeping documented operator text such as '-', '--', '-N', '- foo' literal) in capture and capture-parse.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8a: bob capture swallows unknown flags as task text, so Bob Mac Capture's --require-pull-in-choice fallback can never fire [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.land][1] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:bob-cli-go.13][3] | confirm capture-swallows-flags report scope and status | 1 |
| read-by | [agent:bob-cli-h8.land][4] | Land-agent narrowing note per h8 plan | 2 |
| read-by | [agent:bob-cli-my.land][5] | Re-triage wrong-write candidate and all prior notes for next five-task epic | 1 |
| read-by | [agent:bob-cli-n5.5][6] | Check prior task status | 1 |
| read-by | [agent:bob-cli-n5.land][7] | Need task scope and notes to verify the epic resolved it | 1 |
| read-by | [agent:research.3b.cdx][8] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.cld][9] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-go.13/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.5/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
