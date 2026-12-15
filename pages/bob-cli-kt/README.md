# Bead: bob-cli-kt — Subscriptions album under bank: seed discretionary charges, link bank rows, propose price and candidate findings

[Bead Pages](../README.md) / bob-cli-kt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kd.land/README.md) · **Size:** large
**Created:** 2026-11-12 10:26:05 EST · **Closed:** 2026-11-15 22:13:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kd][1] | Bank epic that defines the subscriptions album design and the discretionary scope decision |
| related | [bead:bob-cli-vx][2] | The subscriptions-album candidate feature established this finding surface; this bug narrows the candidate hint and grouping behavior. |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kd/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vx/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-kd.7 (bank epic wrap-up, note #1) and specified in the bank epic plan
`plan:202611/bank_daily_acknowledgment.md`, section "Follow-up: the subscriptions album".
Reviewer decision carried from that plan: **subscriptions_scope = discretionary**.

Scope (from the plan):

- Create the album with `bob albums create`: parent `bank`, stem `subscriptions`, noun
  `subscription`, emoji 🔁, title `Subscriptions`, summary "Everything that charges us on
  repeat, and whether it still earns its keep.", `index_facets: [amount, cadence, category]`.
- Fields: `status` (`to_cancel: ✂️ To cancel`, `active: 💚 Active`, `cancelled: 🚫 Cancelled`,
  actionable group first); `amount` (number, min 0, required); `cadence` (`monthly`,
  `yearly`, required); `payee` (suggest; the bank-row payee it shows up as); `category`
  (suggest); `renews` (date); `url`.
- Seed only keep-or-cancel charges from `old_recur.md`'s active rows (discretionary
  scope: mortgage, student loans, car insurance, utilities, and Kelly's salary stay bank
  categories/rules). Then de-zorg `old_recur.md` into a `legacy_recur` notebook under
  `cash` following the `eat.md` recipe (keep every block ID; rewrite or report every
  inbound link).
- Link existing bank rows to their records (`[[subscriptions/<stem>|🔁]]`) so learned
  naming carries the link to future imports.
- `bob bank check` proposes, never creates: `bank_subscription_price` (linked row amount
  differs from the record's `amount`) and `bank_subscription_candidate` (3+ charges from
  one merchant ~30 or ~365 days apart with no linked record).
- Point `cash.md ^audit-monthly-subscriptions` at the album.

Depends on bob-cli-k3 (albums: `bob albums create`, the registry, the cutover), which is
still in progress. Bank import (bob-cli-kd.4) has landed. Recurring charges stay out of
bank month notes as records; transactions remain bank rows.

---

\## Feature proposal

A bank/subscriptions album of discretionary keep-or-cancel charges, seeded from old_recur.md, linked from bank rows, with bob bank check proposing price changes and new subscription candidates.

The bank epic plan files it as a task, not a phase, because it depends on the separate albums epic bob-cli-k3, which is still in progress.

## Notes

[2026-11-16T03:13:15Z · bob-cli-ls.10] ADJ-1..ADJ-14 adopted with no deviations. ADJ-1 records link rows via match lists; learned never propagates subscription links (filtered_learned strips them; resolve order rule, subscription, learned, restaurant). ADJ-2 match is an optional Shows-up-as list; record title is the row payee (payee_source=record_title verified in resolve_name). ADJ-3 cadences monthly/four_weekly/quarterly/yearly in album schema. ADJ-4 to_decide sits between to_cancel and active. ADJ-5 pricing fixed/variable defaults fixed. ADJ-6 category is a validated bank key. ADJ-7 renews is an override with derived next-expected plus ended for cancelled. ADJ-8 price findings use the fixed/last-two-agree rule. ADJ-9 candidates use the marker plus interval clustering; summary reworded to the discretionary scope. ADJ-10 seed came from the journal union and obligation rules live in bank.rules. ADJ-11 de-zorg preserved every block ID and discretionary history links point at records (backlinks verified). ADJ-12 Category-card linker shipped and both live rows are hand-linked. ADJ-13 index_by category with index_facets amount/cadence. ADJ-14 this acceptance closes the delivery. Reviewer memory decisions both no: zero memory edits. Vault proof: 28 seeded records, 0 bank_subscription_candidate findings, 0 errors/warnings across bank check, albums check and records check, no source:match rows left unlinked, no fresh export so no re-import per plan, no questions round needed. Gates: just check fully green (fmt, configured clippy, all test targets, doc-tests) plus 77 subscription-filtered tests green. One pre-existing deviation outside this epic: just docs-check lint fails only on the untouched ledger-tools word budget, tracked by bob-cli-il.

[2026-11-16T03:13:29Z · bob-cli-ls.10] Acceptance verified on the real vault: 28-record album with reviewed seed, both live rows linked, 0 candidate findings and 0 errors/warnings across bank/albums/records checks, no unlinked match-attributed rows, audit task points at the album, de-zorg preserved every block ID with history links on records, subscriptions report/chips/linker/surfaces shipped, docs updated with no memory edits per reviewer decisions, just check fully green; only pre-existing failure is the untouched ledger-tools docs budget tracked by bob-cli-il

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kt: Subscriptions album under bank: seed discretionary charges, link bank rows, propose price and candidate findings [closed]"]
```

## Dependencies

- **Depends on:** [bob-cli-k3](../bob-cli-k3/README.md) ✓ · ⧖ 2026-11-11

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4i.grk][1] | Need subscriptions-album follow-up so category design does not collide | 1 |
| read-by | [agent:research.4s.cdx][2] | Independent cdx research into subscriptions album scope and completion criteria | 1 |
| read-by | [agent:research.4s.cld][3] | research context for bank subscriptions album design | 1 |
| read-by | [agent:research.4s.final][4] | Lead researcher consolidating bank subscriptions album research; bead provides request context | 2 |
| read-by | [agent:research.4s.gem][5] | Understand requirements and context for adding a bank subscriptions album | 1 |
| read-by | [agent:research.4s.grk][6] | Need the full subscriptions album bead description including feature proposal | 2 |
| read-by | [agent:research.4s.mus][7] | Need context for bank subscriptions album research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4i.grk/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4s.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4s.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4s.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4s.gem/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4s.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4s.mus/README.md

<!-- sase:referenced-by:end -->
