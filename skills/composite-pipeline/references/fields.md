# Fields on each record

Kind: S = structured (copied from a source), C = computed, I = inferred (needs
evidence and a confidence). Leave any field off when no source supplies it.

## Account

| Field | Derived from | Kind |
|---|---|---|
| Name | Company name in signatures from the domain; else the domain stem | S |
| Domain | The shared email domain | S |
| Contacts | External addresses on the domain with two-way contact or a shared meeting, listed on the dashboard as the account's people with title, phone and last contact; people only copied are marked "also seen" | S |
| First contact | Earliest email or meeting with anyone on the domain in the window read | S |
| Last activity | Most recent email either way, or meeting held | S |
| Next meeting | Earliest future calendar event with an attendee from the domain | S |
| Relationship | strong / steady / cooling / cold, from recency, frequency, two-way reply rate and number of contacts | C |
| Status | prospect, customer, former, partner or vendor, from thread language, completed DocuSign envelopes and signed Ironclad contracts | I |
| Open opportunities | Count and total of known amounts | I |
| Summary | Two or three sentences on where things stand, from the last 30 days | I |
| Open commitments | Fellow action items and unfulfilled email promises either way, each with who owes it, a due date only when one was said, and the deal it belongs to | I |
| Renewal date | The term end stated in a signed contract or by the customer (`stages.md`) | I |

## Contact

| Field | Derived from | Kind |
|---|---|---|
| Name, email, account | Display name or signature; address; domain | S |
| Title, phone | Most recent signature block that has one | S |
| Last contact, next meeting | Email and calendar. Last contact is the last time the person wrote or attended a meeting, not the seller's last message to them | S |
| Relationship | How often and how recently you exchanged email and met | C |
| Responsiveness | Median reply time, and share of your emails answered | C |
| Role in deals | decision maker, champion, evaluator, procurement, legal; from title, who is copied on pricing and contract threads, and how they are described | I |
| Still there? | Flag on bounces, "has left" auto-replies, or a new domain | I |

## Opportunity

| Field | Derived from | Kind |
|---|---|---|
| Name | Account plus what is being bought | I |
| Account, contacts involved | Domain of external participants; their roles | S / I |
| Stage | `stages.md` | I |
| Amount | `stages.md` | I |
| Amount basis | What the price covers, as the source framed it (per year, 3-year total, one-off) | S |
| Buyer-stated close | Buyer-stated date, or DocuSign completion or Ironclad signed date. Kept as stated when it has passed | I |
| Next step | Next meeting, or open commitment | I |
| Last activity, days in stage, stalled | Dates of the evidence | C |
| Risks | Objections, competitors, budget or timing concerns | I |
| Key person quiet | A decision maker or champion on an open deal not heard from for 21 days or more (`stages.md`) | C |
| Reason lost | Why the buyer said no, in their words, on a Closed lost deal. Left off when they gave none | I |
| Summary | Where the deal stands and what happens next | I |
| Timeline | The threads, meetings, proposals, envelopes and Ironclad contracts in the cluster | S |

## Upcoming meeting

| Field | Derived from | Kind |
|---|---|---|
| Date, time, title | The Outlook calendar event, from today to 30 days ahead, not cancelled | S |
| Account, opportunity | Domain of the external attendees; the open opportunity the meeting belongs to | S / I |
| Attendees from the buyer | The invite's external attendees, with titles from signatures | S |
| New to you | No earlier meeting or two-way email with that person | C |

## Links

An evidence or timeline entry may carry `url`: the web link the source itself
returned for that email, event, file, envelope or contract. Never constructed.

## Suggested action

| Field | Derived from | Kind |
|---|---|---|
| Opportunity | The open opportunity the action would move. A renewal with no deal open names the account instead | S |
| Type | The trigger that fired, from the table in `actions.md` | I |
| Action | What to do, in one imperative sentence naming the person | I |
| Reason, since | What happened and the date it has been waiting from | I |
| Evidence | The email, meeting, envelope or note behind the trigger | S |
| Priority score and rank | Computed by the dashboard from `actions.md` | C |
