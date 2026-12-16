---
description: Get a short brief before a customer meeting, from your connected sources
argument-hint: "<company, person or meeting, or empty for your next customer meeting>"
---

Use the composite-pipeline skill, and answer in chat without the dashboard:
$ARGUMENTS

Find the meeting in Outlook calendar. With no argument, use the seller's next
meeting that has an external attendee. If several meetings fit, pick the
soonest and name the others in one line.

Read up to 12 months for that account only, then give a brief the seller can
read in two minutes:

1. **The meeting**: time, title, and who is attending from the buyer, each
   with title, role in the deal, and when the seller last spoke with them.
   Mark anyone the seller has not met before.
2. **Where the deal stands**: stage, amount, buyer-stated close date and next
   step, each with its evidence, in the same form as /deal.
3. **What changed since the last meeting**: emails, proposals, contract
   activity and Teams mentions since then, newest first.
4. **Open commitments**: what the seller promised and has not delivered, then
   what the buyer promised, from email and Fellow action items.
5. **Risks and open questions**: each with its quote.
6. **Suggested goals for this meeting**: up to three, taken from the deal's
   suggested actions in `references/actions.md`, highest priority first.

Leave out any part no source supplies and do not fill gaps with guesses. Read
only; store nothing. Do not send, draft or change anything, including the
calendar event.
