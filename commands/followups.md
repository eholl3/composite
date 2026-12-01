---
description: List who is waiting on you and which deals have gone quiet
argument-hint: "[optional window]"
---

Use the composite-pipeline skill, but answer in chat without the full dashboard:

1. Customer emails the seller has not replied to (newest first), with account
   and deal.
2. Commitments the seller made ("I'll send…") with no later message fulfilling
   them, from email and Fellow action items.
3. Opportunities flagged as stalled, each with a suggested next step.

Within each list, where an item belongs to an open opportunity, order by the
priority rule in the skill's `references/actions.md`, highest first.

Window: $ARGUMENTS (default the last 30 days). Read only: never draft or send a
reply, even if asked; offer the wording in chat instead.
