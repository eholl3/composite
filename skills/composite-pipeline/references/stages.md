# Opportunities, stages, amounts and dates

## Detecting an opportunity

An opportunity exists when activity with an account shows a buying signal:
pricing or a quote is discussed, a proposal or contract is sent, a demo, trial
or evaluation is scheduled, or procurement or legal joins the thread.

Later threads, meetings, proposals, envelopes and Ironclad contracts join the same opportunity when
they share participants and subject matter. Start a separate opportunity when
the product, scope or buying group is clearly different (a new deal, an
expansion, a renewal). An account with contact but no buying signal has no
opportunity; it stays on the accounts list only.

Name: the account name plus what is being bought, taken from proposal titles,
envelope subjects, Ironclad agreement names or thread subjects ("Acme: Analytics platform pilot").

## Stages (fixed for every customer)

The stage is the furthest evidence reached. Later evidence can move it forward
or close it; it never moves backward unless a newer source says so plainly.

| Stage | Evidence that puts a deal here |
|---|---|
| Conversation | Two-way contact about a possible need, no meeting yet |
| Discovery | A first external meeting held or scheduled |
| Evaluation | A demo, trial, technical questions, or a security review |
| Proposal | A SharePoint proposal shared with the buyer, or a quote or pricing sent |
| Negotiation | Redlines, a discount discussion, procurement or legal involved, a DocuSign envelope sent or delivered, or an Ironclad workflow for a customer agreement in review, awaiting approval or out for signature |
| Closed won | A DocuSign envelope completed, an Ironclad contract fully signed (signed, executed, completed or active), or a purchase order received |
| Closed lost | A DocuSign envelope declined or voided, an explicit no, or no two-way activity for 90 days. A cancelled Ironclad workflow is a risk, not a loss, unless email confirms the deal is off: workflows are often cancelled to be relaunched |

Only sales-side agreements count: an order form, MSA, SOW, quote or renewal
with the account as customer. An NDA by itself does not make an opportunity or
move a stage; it is timeline evidence. Ironclad wording varies by company, so
map the status or step the search returns to the nearest row above and quote
it as the evidence.

Confidence: DocuSign status = high. An Ironclad status returned by the search =
high; an Ironclad status worked out from the wording of an answer rather than a
status field = medium. A proposal shared or a meeting held = high.
A stage read from email or meeting language = medium. A stage leaning on Teams or
on a single ambiguous sentence = low.

## Amount

Use the first of these that exists, and cite it:

1. The value on the signed or pending contract: the DocuSign envelope (a custom
   field, or the price in its document) or the contract value Ironclad returns.
   If both exist and differ, use the one from the later-dated item and note the
   other in the evidence.
2. The most recent price in a SharePoint proposal or quote.
3. The most recent price stated in an email or Fellow note.

Show a range when only a range was discussed. If none exists, leave the amount
off; never estimate. State currency as written.

Record what the price covers when the source says so ("per year", "year 1",
"3-year total", "one-off") as the amount's basis, quoted from the same item.
Do not turn a multi-year total into a yearly figure or the reverse.

## Renewal date (accounts that are customers)

Give an account a renewal date only when a source states when the current
term ends: the term clause or end date of a completed DocuSign envelope or a
signed Ironclad contract, the term in a signed order form or SOW, or the
customer's own statement in email. A start date plus a stated term length
("12 months from January 15") may be worked out, at medium confidence. With
no stated term, leave it off; never assume a one-year term. A renewal inside
120 days with no open opportunity is worth a line in the chat brief and gets
a `renewal_unstarted` suggested action (see `actions.md`), and the
dashboard lists it under the board as having no renewal deal open.

## Expected close date

A date the buyer stated ("we need this live by March", "aiming to sign before
quarter end") or the DocuSign completion date or Ironclad signed date for won deals. Otherwise leave it
off.

Use the buyer's most recent statement. When that date has passed and the deal
is still open, keep the date as stated: do not move it forward or drop it. The
dashboard shows it as passed, which tells the seller to ask the buyer for a
new date. Turn a loose statement into the last day of the period it names
("by March" is March 31, "before quarter end" is the last day of the buyer's
quarter if stated, otherwise the calendar quarter) and mark it medium
confidence.

## Next step

The next scheduled meeting with the account that has not been cancelled; otherwise the most recent open
Fellow action item or email commitment in either direction ("I'll send the SOW
Friday") with no later message fulfilling it.

## Days in stage and stalled

- Days in stage: days since the dated evidence that moved it to its stage.
- Stalled: no two-way activity for longer than normal for the stage
  (Conversation 14 days, Discovery 21, Evaluation 21, Proposal 14,
  Negotiation 10), or the seller's last message has had no reply for 7+ days.
  These thresholds are defaults; mention them if a user asks why a deal is
  flagged.

## Key people gone quiet

The dashboard flags an open deal when a contact whose role is decision maker
or champion has not written or attended a meeting for 21 days or more, even
if the deal is otherwise active with other people. It works this out from
each person's last contact date, so give that date for everyone on a deal. A
person a bounce or auto-reply says has left is flagged whatever their role.
The 21 days is a default; mention it if a user asks why a deal is flagged.

## Why a deal was lost

Record a reason only when the buyer gave one, in a few words close to
theirs, with the message as evidence. Do not infer a reason from a
competitor being mentioned earlier, and give none for a deal closed after 90
days of silence.

## Risks

Objections, competitors named, budget or timing concerns, new decision makers,
or champion silence, found in email, Fellow notes and Teams. Each with its quote.
