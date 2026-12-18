# Suggested actions and how they are ranked

A suggested action is one thing the seller can do now to move an **open**
opportunity toward a win. The dashboard lists them with the action most likely
to affect a win first. Composite only suggests. It never performs an action,
and never drafts or sends anything in a source (rule 1 in `SKILL.md`).

Nothing here is stored. Actions are recomputed on every run, so an action
disappears once the sources show it was done (the reply was sent, the envelope
was completed, the meeting was booked).

## Finding actions

Check every open opportunity against this table. Each trigger that fires gives
one action of that type, with the evidence that fired it. A deal can have
several actions, but only one per type: keep the one that has waited longest.
Never suggest an action without a source item behind it, and never for a
closed deal.

| Type | Fires when | Evidence | Points |
|---|---|---|---|
| `reply_owed` | The buyer's most recent message in a deal thread asks for or expects something and the seller has not answered for 2+ days | That message | 40 |
| `commitment_due` | The seller made a commitment ("I'll send the SOW Friday", a Fellow action item assigned to the seller) with no later message or file fulfilling it, and it is due or has no date and is 3+ days old | The email or action item | 36 |
| `signature_pending` | A DocuSign envelope or an Ironclad contract for the deal has been out for signature for 3+ days and is not completed | The envelope or contract and its status | 34 |
| `risk` | A risk on the deal (competitor named, budget or timing objection, new decision maker, champion silent) has no later message from the seller addressing it | The risk's quote | 30 |
| `buyer_silent` | The deal is stalled because the seller's last message has had no reply for 7+ days | The seller's unanswered message | 25 |
| `no_next_step` | No future meeting with the account and no open commitment in either direction | The last activity | 20 |
| `single_contact` | The deal is at Evaluation or later and only one person at the account has exchanged email or met with the seller about it | The latest item with that person | 18 |
| `missing_decision_maker` | The deal is at Proposal or Negotiation and no contact has the decision maker role | The proposal or contract item | 15 |
| `meeting_prep` | A meeting with the account is in the next 3 days | The calendar event | 10 |

A contract seen in both DocuSign and Ironclad gives one action, not two.
`buyer_silent` and `no_next_step` do not both fire for one deal: use
`buyer_silent` when the seller is the one waiting for a reply.
`single_contact` and `missing_decision_maker` do not both fire for one deal
either: with one contact who is not the decision maker, use `single_contact`
and word the action as asking that person who else decides.

A deal that rests on one person stops when that person goes quiet, changes
jobs or loses the internal argument, which is why `single_contact` exists.
People only copied on mail ("also seen") do not count as a second contact.

The points reflect how directly the action removes what is holding the deal up.
A buyer waiting on the seller is the top item because the deal cannot move
until the seller acts, and the fix is entirely in the seller's hands. An
unsigned contract is one step from a win. Further down, the seller can only
prompt the buyer, or the action is good practice and not a blocker.

Write the action as one imperative sentence that names the person ("Reply to
Lee Park's MSA redlines"), and the reason as what happened and when.

## Priority score (0 to 100)

The score is the sum of four parts. The dashboard template calculates it from
the action's type and the opportunity's fields, so do not put a score in the
data. Use the same sums when ordering actions in chat.

| Part | Points |
|---|---|
| What is holding the deal up | The type's points from the table above (10 to 40). An unknown type scores 15. |
| How close the deal is to a win | Negotiation 25, Proposal 20, Evaluation 14, Discovery 8, Conversation 4 |
| Deal value | 20 × the deal's amount ÷ the largest amount among the seller's open deals, rounded, and never under 5. A deal with only a range uses the low end (`amountLow`). A deal with no amount from any source scores 8; never estimate one. |
| Close date the buyer stated | Within 14 days, or already passed: 15. Within 30 days: 10. Within 60 days: 5. No date stated, or further out: 0. |

Labels: 70 and over is **High**, 45 to 69 **Medium**, under 45 **Low**.

Ties go to the larger deal, then the nearer close date, then the action that
has waited longest (earliest `since`).

Deal value is measured against the seller's own largest open deal, so the
ranking works for any deal size without a setting.

The score is a ranking aid built only from facts the sources state. It is not a
win probability or a forecast, and must never be described as one.

## Data shape

Each entry in the dashboard's `actions` array:

```json
{"opportunity": "o2", "type": "reply_owed",
 "action": "Reply to Lee Park's MSA redlines",
 "reason": "Legal returned the MSA on Nov 12 and you have not replied for 18 days",
 "since": "2026-11-12",
 "evidence": {"source": "Outlook email", "item": "MSA redlines", "date": "2026-11-12", "quote": "Legal has returned the MSA with comments.", "confidence": "high"}}
```

`opportunity` must be the id of an open opportunity in the same data. When an
opportunity's amount is a range, set `amountLow` on the opportunity to the low
end as a number, alongside `amountText`.

## Changing the rule

The points live in two places that must match: the tables above and the `TYPES`
and `STAGE_PTS` values in `assets/dashboard-template.md`.
