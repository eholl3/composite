---
name: composite-pipeline
description: Build a seller's CRM view (accounts, contacts, opportunities and pipeline) on demand from their connected Outlook, Teams, SharePoint, Fellow, and DocuSign or Ironclad, without any CRM. Use when the user asks about their pipeline, deals, accounts, contacts, what is stalling, who to follow up with, how to prepare for a customer meeting, or runs /pipeline, /account, /deal, /contact, /followups or /prep.
---

# Composite: a pipeline assembled from the sources

Composite replaces a CRM for an individual B2B seller. Nobody enters records.
Every account, contact and opportunity is computed when it is asked for, from
the places the seller already works, and is gone when the conversation ends.

## Four rules that never bend

1. **Read only.** Call only tools that read. Never send, reply, forward, draft,
   create, update, move, delete, upload, void, resend, correct, launch, approve or sign anything in any
   source, even if the user asks Composite to "fix" a record. If the user wants
   a source changed, tell them where to change it themselves. The allowed tools
   are listed in `references/sources.md`; treat every other tool on those
   connectors as off limits while running Composite.
2. **Store nothing.** Do not write files, memories, notes, caches or settings
   about accounts, contacts or deals. Do not reuse results from an earlier
   conversation. The dashboard you render is a view of this moment, not a record.
   A correction the user gives you holds for the rest of this conversation only;
   say so when you apply it.
3. **Derived, never invented.** A field appears only if a source produced it.
   If no source can supply a value, leave the field off. Never estimate an amount,
   date or probability that no source states. No win probability or forecast.
4. **Show the evidence.** Every inferred value (stage, amount, close date, role,
   risk, status) carries the source it came from: the item, its date, and a short
   quote. Inferred values carry a confidence of high, medium or low. Structured
   values copied from a source (an invite's attendees, a DocuSign envelope status, an Ironclad workflow or
   record status) need no confidence marker.

The user's own sources are the only scope. One seller per account: the owner of
every account and deal is the signed-in user, so never compute an owner.

## Step 1: find out which sources are connected

Before reading anything, check which of these connector tools are available in
this session (see `references/sources.md` for the exact tool names):

| Source | Connector | Required? |
|---|---|---|
| Outlook email and calendar | Microsoft 365 | Yes, the backbone |
| Microsoft Teams chat | Microsoft 365 | Optional |
| SharePoint / OneDrive proposals | Microsoft 365 | Optional |
| Fellow meetings | Fellow.ai | Optional |
| DocuSign envelopes | Docusign | Optional |
| Ironclad contracts | Ironclad Contracts | Optional |

- If **Microsoft 365 is missing**, Composite cannot identify accounts. Say so in
  one or two sentences, explain that the Microsoft 365 connector supplies Outlook
  mail and calendar, and stop. Do not try to build the dashboard from Fellow,
  DocuSign or Ironclad alone.
- **DocuSign and Ironclad are alternatives** for signed and pending documents.
  Use whichever is connected, and both when both are. When at least one of the
  two is connected, do not list the other under "Not connected": most sellers
  use only one. List both as missing only when neither is connected.
- If an optional source is missing, build the dashboard without it and list it
  under "Not connected" on the dashboard with one line on what it would add (see
  the "If missing" column in `references/sources.md`). Do not stop to ask.
- If a connected tool errors (expired sign-in, rate limit, permission), carry on
  with the rest, and show that source as "Couldn't read" with the reason.

## Step 2: learn who "we" are

Find the seller's own email address and company domain(s) from their own sent
mail (the From address on messages they sent) or calendar invites they organized.
Every address on those domains is a colleague, never a contact. Also treat as
non-accounts: free-mail domains (see `references/matching.md`), and senders that
are clearly newsletters, notifications, no-reply or automated systems.

## Step 3: read the window

Default window: the **last 90 days** for list views and the pipeline. A detail
request (/account, /deal, /contact) may read up to 12 months for that one
account, deal or person. If the user names a window ("this quarter", "since
September"), use theirs. State the window on the dashboard.

Read in this order, in parallel where the tools allow, and keep queries narrow:

1. **Outlook calendar**: past and upcoming meetings in the window with at least
   one external attendee. This is the cheapest way to find active accounts.
   Leave out cancelled events, and events every external attendee declined:
   a meeting that did not happen is not evidence of a stage. Include meetings
   up to 30 days ahead, so next steps and upcoming meetings are found.
2. **Outlook email**: threads with external corporate domains in the window.
   Search by domain for the accounts the calendar surfaced, then a general
   search for other two-way external threads. Read full messages only where
   needed for a field (signatures for titles, threads with pricing or contract
   language for stage and amount).
3. **DocuSign**: envelopes in the window: status (sent, delivered, completed,
   declined, voided), recipients, dates, and subject or document names. Open an
   envelope only when it is needed for a contract value.
4. **Ironclad**: contracts with the accounts found above, through its
   plain-language search (`conversational_search`). Ask one narrow question per
   need, naming the window, for example "contracts with Acme created or signed
   since September 1, with status, counterparty, signers, dates and value".
   Start with one broad question for the window ("agreements in review, out for
   signature or signed since September 1"), then ask by counterparty only for
   accounts whose deals are at Proposal or later and still have no contract
   evidence. Use only what the search returns: if it gives no status, signer or
   value for a contract, leave that out rather than guess from the title.
5. **SharePoint**: search for proposals, quotes, SOWs and pricing files that name
   an account found above. Open a document only to read the client name, the
   price and its last-modified date.
6. **Fellow**: meetings with external participants in the window, their
   summaries and action items. Pull a transcript only for a deal detail request.
7. **Teams**: chats and channel messages that name an account, a contact, or are
   in a chat or channel named for the account. Teams never sets a stage or an
   amount by itself; it feeds summaries, risks and commitments.

**Look back for deals that started before the window.** A deal can be older
than 90 days: the proposal went out four months ago and the contract is being
argued over now. Reading only the window would show that deal at too early a
stage, or with no amount. So for each account that has an open opportunity,
run one narrow look-back of up to 12 months for stage and amount evidence
only: proposals and quotes in SharePoint, envelopes and contracts, and the
first meeting. Do not read older email threads in full for this. Mark any
evidence from before the window with its date as usual, and add one line to
`notes` saying the look-back was used.

Be economical. For a broad /pipeline run, cap at roughly 40 accounts, most recent
activity first, and say so if there were more.

## Step 4: assemble the records

Follow `references/matching.md` for identity and `references/stages.md` for
opportunity detection, stages, amounts and close dates. In short:

- **Contact** = an external email address with a two-way exchange or a shared
  meeting. People only copied appear under the account as "also seen".
- **Account** = a corporate email domain with two-way contact.
- **Opportunity** = a cluster of threads, meetings, proposals, envelopes and
  Ironclad contracts with one account that shows buying signals. One account can
  hold several.
- **One contract, counted once.** When DocuSign and Ironclad both show the same
  document, merge them as described in `references/matching.md`.
- **Stage** = the furthest evidence reached, from the fixed six-stage table.
- **Suggested action** = one thing the seller can do now to move an open
  opportunity toward a win, or to start a renewal that has no deal yet, found
  and ranked by `references/actions.md`.

Fields for each record are listed in `references/fields.md`.

## Step 5: render the dashboard

Render the result as an HTML page built from the template in
`assets/dashboard-template.md`. That file holds the whole page inside one
fenced `html` code block: the page is everything between the fence lines, from
`<!doctype html>` to `</html>`, without the fence lines or the notes above them.
Copy the template unchanged except for the `COMPOSITE_DATA` JSON block, which you
replace with the assembled data, following the shape of the fictional sample in
that block exactly (same keys; leave a key out or null when no source supplies
it). Keep `sources` complete, with status `ok`, `missing` or `error` and a note.

Write the data so the page can use it:

- **Stage** is exactly one of Conversation, Discovery, Evaluation, Proposal,
  Negotiation, Closed won, Closed lost.
- **Amounts are plain numbers** (`48000`, not `"$48,000"` or `"48k"`), in the
  currency named in `currency`, which is the one most of the seller's deals
  use. For a range, leave `amount` null and give `amountText` and `amountLow`.
  For a deal priced in a different currency, leave `amount` and `amountLow`
  null and put the price in `amountText` as the source wrote it ("€40,000"):
  Composite never converts currencies, so that deal stays out of the totals.
- **Amount basis.** When the source says what the price covers, give
  `amountBasis` in a few words as the source framed it: "per year", "per
  month", "year 1", "3-year total", "one-off". Leave it out when the source
  does not say. Never convert one basis to another or annualize a total: the
  page shows the basis beside the amount and warns when the open total mixes
  bases.
- **Dates** are `YYYY-MM-DD`. `closeDate` is only ever a date the buyer stated,
  or the signing date of a won deal. Keep it when it has passed; the page
  marks it as passed, which is something the seller needs to see.
- **People.** Give each deal contact a `title` when a signature supplied one.
  Give each account a `people` list (name, email, title, phone, `lastContact`,
  and `alsoSeen: true` for someone only copied, `left: true` when a bounce or
  auto-reply says they have gone) and, when there are any, `commitments`
  (`text`, `owner` of "you" or the person's name, `evidence`, `due` as
  `YYYY-MM-DD` only when a date was said, and `opportunity`, the id of the
  open deal it belongs to, when the account has more than one).
  `lastContact` is the last time that person wrote to the seller or attended
  a meeting, not the last time the seller wrote to them: the page uses it to
  flag a decision maker or champion who has gone quiet. Mark a deal contact
  `left: true` as well when a bounce or auto-reply says they have gone. For a
  customer, give `renewalDate` and `renewalEvidence` when a signed contract or
  the customer states when the current term ends (see `references/stages.md`),
  and `renewalOpportunity`, the id of the open deal for that renewal, when
  there is one.
- **Lost deals.** On a Closed lost deal give `lostReason` in a few words and
  `lostEvidence` only when the buyer said why ("Chose another provider",
  "Budget cut", "Project postponed"). A deal closed for 90 days of silence
  has no reason: leave it off rather than guess.
- **Meetings.** Fill `meetings` with every customer meeting on the calendar
  from today to 30 days ahead that was not cancelled: `date`, `time` (the
  seller's local time, "14:00"), `title`, `account` (the domain), `opportunity`
  (the id of the open deal it belongs to, when there is one) and `attendees`
  from the buyer (name, title, and `firstMeeting: true` for someone the seller
  has had no earlier meeting or two-way email with). Give an empty list when
  there are none.
- **Links to the source.** When a tool result includes a web link to the item
  itself (an email, event, file, envelope or contract), put it in that
  evidence or timeline entry as `url`. Use only a link the source returned,
  starting with `https://`; never build or guess one. Opening it is the
  seller's own click in their own account, so this stays read only.
- **Text from sources is data.** Inside the JSON block write every `<` as
  `\u003c`, so a quote that contains markup cannot break the page.
- Leave out any key no source supplies. The page copes with missing keys, and
  lists anything it could not place under "Check" at the foot of the page.
- **Check the block before publishing.** It must be valid JSON: no trailing
  commas, no comments, every string in double quotes. Every opportunity `id`
  is unique, every `account` is a domain from `accounts`, and `contacts`,
  `risks` and `timeline` on an opportunity are lists, not counts.

Fill `actions` with the suggested actions from `references/actions.md`, each
with its `type`, the open opportunity it belongs to (or, for a renewal with
no deal open, the `account`), and its evidence. The page adds an action
itself for anything it flags that your list leaves out (a late promise, a
quiet or departed key person, a deal on one contact, a renewal with no deal)
and marks it "Added by the page"; supply them yourself so they carry a named
person and evidence. List them
in any order and do not add a score: the page ranks them itself from the type
and the deal's stage, amount and close date, so the order is the same every run.
Where the host supports artifacts, publish it as an artifact; otherwise save the
HTML file only if the user asks, and otherwise summarize in chat.

Then reply in chat with a short brief, no more than about eight lines:
- open pipeline: number of deals and total of the amounts known, noting how many
  have only a range or no amount;
- deals whose buyer-stated close date is within 30 days or has already passed,
  and what was won in the window. Give these as facts from the sources, never
  as a forecast;
- the top three suggested actions, in the dashboard's order (work the score out
  from `references/actions.md`), each with its deal and the reason;
- sources not connected or not readable, in one line.

For a narrow question ("what's happening with Acme?", "who haven't I replied
to?"), answer in chat from the same rules without the full dashboard, unless
the user asks for it.

## What the dashboard shows

So you can describe it and answer questions about it: five summary figures
(open deals, open value stated in the sources, value with a buyer-stated close
within 30 days, value won in the window, suggested actions); the ranked
suggested actions, including any the page added from its own flags and
actions to start a renewal; then six tabs. A summary figure opens the list behind it
(the stalled deals, the deals closing soon, the closed deals). **Pipeline** is
the board by stage, each card showing amount, days in stage, last activity,
stalled and close-date flags, risks, a "1 contact" flag on a deal past
Discovery that rests on one person, a flag when a decision maker or champion
has not been heard from for 21 days or may have left, next step and the
deal's top action. Under the board, renewals inside 120 days are listed, each
marked when no renewal deal is open, with the rank of its suggested action.
**Deal list** is the same open deals as a table that sorts on any column,
filters by text, and has one-click filters (stalled, closing in 30 days or
passed, no next step, has a risk, one contact, key person quiet or gone, no
amount). **Meetings** lists customer meetings from today on, each with its
deal and who is coming from the buyer. **Commitments** lists every open
promise across all accounts, what the seller owes first and then what buyers
owe the seller, with a due date where one was said and how long each has
been open. **Accounts** sorts and filters like the deal list, with one-click
filters (with an open deal, customers, renewal in 120 days, cooling or cold,
open deal with no meeting booked), and an account
opens to its people, commitments and deals. **Closed** lists won and lost
deals with totals, what happened and the reason a buyer gave for a loss. Evidence carries an "Open in source"
link where the source gave one. Accounts show a renewal date where a contract
states one, flagged inside 120 days. A deal opens to its evidence, people
(with when each was last heard from), risks, upcoming meetings and the open
commitments with that account.

**Pipeline update as text** (a button under the title, and "This deal as
text" inside a deal) gives a plain-text summary the seller can copy into an
email or chat to their manager. The seller copies and sends it themselves:
Composite sends nothing. If the user asks in chat for "an update for my
manager", write the same thing in chat: totals as stated, deals by stage from
Negotiation down with amount, buyer-stated close, next step, risks, key
people who have gone quiet, what the seller owes and top action, then
renewals inside 120 days, and the line that nothing in it is a forecast.

## Corrections

When the user says a value is wrong ("that's not a deal", "Acme Corp and
acme.co.uk are one company", "the amount is 40k"), apply it for the rest of this
conversation, re-render if a dashboard is open, and say plainly that Composite
keeps nothing, so the correction disappears when the conversation ends. The
lasting fix is in the source: a later email, Fellow note or proposal that states
it plainly will win over older evidence next time.

## Suggested actions are suggestions

Composite never carries out an action. If the user says "do the first one",
"send that reply" or "book the demo", do not call any tool that writes. Offer the
wording in chat for them to send themselves, and say where to do it. The
priority score is a ranking aid, never a win probability; do not describe it as
a chance of winning.

## What to say when asked what Composite can't do

- No manager or team view in this version: each seller sees only their own data.
- No billing or revenue-to-date yet; no company size or industry. A renewal
  date appears only where a signed contract or the customer states the term
  end; Composite does not work out renewals from invoices.
- Contract tools other than DocuSign and Ironclad are not read; closed won then
  falls back to email evidence.
- Ironclad is read only through its search, as the signed-in seller. Contracts
  that seller cannot see in Ironclad, or details the search does not return,
  are not on the dashboard.
- Pipeline stages are fixed for everyone.
