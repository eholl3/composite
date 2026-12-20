# Suggested actions and how they are ranked

A suggested action is one thing the seller can do now to move an **open**
opportunity toward a win, or to start the renewal of a customer whose term is
about to end. The dashboard lists them with the action most likely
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
closed deal. One type, `renewal_unstarted`, belongs to an account and not to
a deal (see "Renewals" below).

| Type | Fires when | Evidence | Points |
|---|---|---|---|
| `reply_owed` | The buyer's most recent message in a deal thread asks for or expects something and the seller has not answered for 2+ days | That message | 40 |
| `commitment_due` | The seller made a commitment ("I'll send the SOW Friday", a Fellow action item assigned to the seller) with no later message or file fulfilling it, and it is due or has no date and is 3+ days old | The email or action item | 36 |
| `signature_pending` | A DocuSign envelope or an Ironclad contract for the deal has been out for signature for 3+ days and is not completed | The envelope or contract and its status | 34 |
| `risk` | A risk on the deal (competitor named, budget or timing objection, new decision maker) has no later message from the seller addressing it | The risk's quote | 30 |
| `renewal_unstarted` | A customer's stated term ends within 120 days, or has passed, and no open opportunity is for that renewal | The contract or message that states the term end | 30 |
| `key_person_quiet` | The deal's decision maker or champion has not written or attended a meeting for 21+ days, or a bounce or auto-reply says a contact on the deal has left | That person's last message or meeting, or the bounce | 28 |
| `buyer_silent` | The deal is stalled because the seller's last message has had no reply for 7+ days | The seller's unanswered message | 25 |
| `no_next_step` | No future meeting with the account and no open commitment in either direction | The last activity | 20 |
| `single_contact` | The deal is at Evaluation or later and only one person at the account has exchanged email or met with the seller about it | The latest item with that person | 18 |
| `missing_decision_maker` | The deal is at Proposal or Negotiation and no contact has the decision maker role | The proposal or contract item | 15 |
| `meeting_prep` | A meeting with the account is in the next 3 days | The calendar event | 10 |

A contract seen in both DocuSign and Ironclad gives one action, not two.
`buyer_silent` and `no_next_step` do not both fire for one deal: use
`buyer_silent` when the seller is the one waiting for a reply.
`key_person_quiet` and `buyer_silent` do not both fire for one deal when
the same silence explains both: use `buyer_silent` when the seller's own
message is the one waiting, and `key_person_quiet` when the deal is still
moving with other people while the person it turns on has dropped out. A
contact who has left always gets `key_person_quiet`, worded as finding who
has taken over.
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

## Renewals

A `renewal_unstarted` action has an `account` (the domain) and no
`opportunity`, because the point is that no deal exists yet. It fires only
from a renewal date that meets the rule in `stages.md` (a term end a
contract or the customer states), and stops as soon as an open opportunity
for the renewal exists. Its score swaps two parts:

| Part | Points |
|---|---|
| In place of the stage | 14 for an existing customer, the same as a deal in Evaluation |
| Value | 20 × the largest amount signed with that account in the window ÷ the largest amount among the seller's open deals, between 5 and 20. 8 when no signed amount is in the data. |
| In place of the close date | Term ends within 30 days or has passed: 15. Within 60 days: 10. Within 120 days: 5. |

## Actions the page adds

The dashboard checks the list against what it flags itself, so a flag on a
card always has an action behind it. Where the list has no action of that
kind for the deal, the page adds one and marks it "Added by the page":

- a promise of the seller's that is past its due date, or has no date and is
  3+ days old (`commitment_due`), unless an action already on the deal
  shares a key word with the promise and so seems to cover it;
- a decision maker or champion quiet for 21+ days, when the deal has no
  `buyer_silent` action, or a contact who may have left
  (`key_person_quiet`);
- a deal at Evaluation or later with one contact (`single_contact`), when
  it has no `missing_decision_maker` action;
- a deal with no next step, no meeting, no open commitment and no action of
  any kind (`no_next_step`);
- a renewal inside 120 days with no renewal deal (`renewal_unstarted`).

This is a safety net, not a division of labour. Supply all of these yourself:
your wording names the person and what to ask, and you can attach the item
as evidence, where the page can only say "Get back in touch with Dana Ruiz".
The page works from `commitments`, `people`, `lastContact`, `left`,
`renewalDate` and `meetings`, so the fuller those are, the better the
check. Count these actions when you give the top three in chat.

## Data shape

Each entry in the dashboard's `actions` array:

```json
{"opportunity": "o2", "type": "reply_owed",
 "action": "Reply to Lee Park's MSA redlines",
 "reason": "Legal returned the MSA on Nov 12 and you have not replied for 18 days",
 "since": "2026-11-12",
 "evidence": {"source": "Outlook email", "item": "MSA redlines", "date": "2026-11-12", "quote": "Legal has returned the MSA with comments.", "confidence": "high"}}
```

A renewal action names the account instead:

```json
{"account": "contoso.example", "type": "renewal_unstarted",
 "action": "Ask Contoso about renewing before the term ends on Feb 28",
 "reason": "The current term ends in 90 days and no renewal deal is open",
 "evidence": {"source": "Ironclad", "item": "Contoso MSA 2025", "date": "2025-03-01", "quote": "Initial term ends February 28, 2027.", "confidence": "high"}}
```

`opportunity` must be the id of an open opportunity in the same data, and
`account` a domain in `accounts`. Do not set `auto`: that marks an
action the page added. When an
opportunity's amount is a range, set `amountLow` on the opportunity to the low
end as a number, alongside `amountText`.

## Changing the rule

The points live in two places that must match: the tables above and the `TYPES`,
`STAGE_PTS` and `CUSTOMER_PTS` values in `assets/dashboard-template.md`.
