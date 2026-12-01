# Sources and the tools Composite may call

Tool names come from Claude's connector directory (checked 2026-11-30;
Ironclad Contracts checked 2026-12-01). A host
may prefix them (for example `mcp__Microsoft_365__outlook_email_search`); match
on the final part of the name.

## Allowed read tools

| Connector | Tool | Used for |
|---|---|---|
| Microsoft 365 | `outlook_email_search` | Threads by domain, person, subject, date |
| Microsoft 365 | `outlook_calendar_search` | Past and upcoming meetings, attendees |
| Microsoft 365 | `chat_message_search` | Teams chats and channel messages |
| Microsoft 365 | `sharepoint_search` | Proposals, quotes, SOWs by name or content |
| Microsoft 365 | `sharepoint_folder_search` | Proposal folders |
| Microsoft 365 | `read_resource` | Open one email, event or file found by a search |
| Fellow.ai | `search_meetings` | Meetings in the window |
| Fellow.ai | `get_meeting_participants` | Attendee emails, to join meetings to accounts |
| Fellow.ai | `get_meeting_summary` | Notes, decisions, budget and timeline mentions |
| Fellow.ai | `get_action_items` | Commitments and next steps |
| Fellow.ai | `get_meeting_transcript` | Deal detail only, for evidence quotes |
| Docusign | `getEnvelopes` | Envelopes and their status in the window |
| Docusign | `getEnvelope` | One envelope's recipients, dates, documents |
| Docusign | `getUserInfo`, `getAccount` | Which DocuSign account is connected |
| Ironclad Contracts | `conversational_search` | Contracts and workflows by counterparty, status and date, in plain language |

Any read-only "get", "list" or "search" tool on these connectors that is not in
the table may also be used when it clearly only reads (for example reading an
envelope's documents or custom fields to find a contract value). On Ironclad
that covers `get_obligation`, `list_obligations` and `list_obligation_types`,
which Composite does not need for the dashboard and should call only when the
user asks about obligations on a signed contract.

## Notes on Ironclad

- The search returns only what the signed-in seller may see in Ironclad, so
  each seller connects their own Ironclad account, as with DocuSign.
- The connector does not publish a fixed list of returned fields. Ask for the
  fields needed (status or workflow step, counterparty, signers, dates, value)
  and use only those that come back. A contract whose status is not returned
  is timeline evidence only and never sets a stage.
- DocuSign and Ironclad are alternatives. Many companies run signature for
  Ironclad contracts through DocuSign, so with both connected the same contract
  can appear twice; see "The same contract in DocuSign and Ironclad" in
  `matching.md`.

## Never call while running Composite

Anything that sends, creates, updates or deletes, on any connector. On
Microsoft 365 that includes `find_meeting_availability` (not needed). On
DocuSign it includes creating, sending, resending, correcting or voiding
envelopes and creating templates. On Ironclad it includes `create_obligation`
and `update_obligation`, and any tool that launches, edits, approves, signs,
cancels or archives a workflow or record. If unsure whether a tool writes, do not call it.

## If a source is missing

| Missing | Effect on the dashboard | Line to show under "Not connected" |
|---|---|---|
| Microsoft 365 | Cannot build. Stop and explain. | — |
| Teams (tools absent or erroring) | Summaries and risks rely on email and meetings only | "Teams: internal deal discussion isn't included." |
| SharePoint | No proposal evidence; Proposal stage only from emailed quotes; amounts from email | "SharePoint: proposals and their prices aren't read." |
| Fellow.ai | Next steps and commitments from email and calendar only; fewer risks | "Fellow: meeting notes and action items aren't included." |
| Docusign, with Ironclad connected | None shown; Ironclad supplies contract status | Do not list |
| Ironclad Contracts, with Docusign connected | None shown; DocuSign supplies contract status | Do not list |
| Both Docusign and Ironclad Contracts | Negotiation and closed won fall back to email evidence; no contract values | "DocuSign or Ironclad: contract status and signed values aren't read. Connect whichever your company uses." |
