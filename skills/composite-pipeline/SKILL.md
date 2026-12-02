---
name: composite-pipeline
description: Build a seller's CRM view (accounts, contacts, opportunities and pipeline) on demand from their connected Outlook, Teams, SharePoint, Fellow, and DocuSign or Ironclad, without any CRM. Use when the user asks about their pipeline, deals, accounts, contacts, what is stalling, who to follow up with, or runs /pipeline, /account, /deal or /contact.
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
  opportunity toward a win, found and ranked by `references/actions.md`.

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
Fill `actions` with the suggested actions from `references/actions.md`, each
with its `type`, the open opportunity it belongs to, and its evidence. List them
in any order and do not add a score: the page ranks them itself from the type
and the deal's stage, amount and close date, so the order is the same every run.
Where the host supports artifacts, publish it as an artifact; otherwise save the
HTML file only if the user asks, and otherwise summarize in chat.

Then reply in chat with a short brief, no more than about eight lines:
- open pipeline: number of deals and total of the amounts known, noting how many
  have no amount;
- the top three suggested actions, in the dashboard's order (work the score out
  from `references/actions.md`), each with its deal and the reason;
- sources not connected or not readable, in one line.

For a narrow question ("what's happening with Acme?", "who haven't I replied
to?"), answer in chat from the same rules without the full dashboard, unless
the user asks for it.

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
- No billing, renewal or revenue-to-date yet; no company size or industry.
- Contract tools other than DocuSign and Ironclad are not read; closed won then
  falls back to email evidence.
- Ironclad is read only through its search, as the signed-in seller. Contracts
  that seller cannot see in Ironclad, or details the search does not return,
  are not on the dashboard.
- Pipeline stages are fixed for everyone.
