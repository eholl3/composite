# Sources and the tools Composite may call

Tool names come from Claude's connector directory (checked 2026-11-30). A host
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

Any read-only "get", "list" or "search" tool on these connectors that is not in
the table may also be used when it clearly only reads (for example reading an
envelope's documents or custom fields to find a contract value).

## Never call while running Composite

Anything that sends, creates, updates or deletes, on any connector. On
Microsoft 365 that includes `find_meeting_availability` (not needed). On
DocuSign it includes creating, sending, resending, correcting or voiding
envelopes and creating templates. If unsure whether a tool writes, do not call it.

## If a source is missing

| Missing | Effect on the dashboard | Line to show under "Not connected" |
|---|---|---|
| Microsoft 365 | Cannot build. Stop and explain. | — |
| Teams (tools absent or erroring) | Summaries and risks rely on email and meetings only | "Teams: internal deal discussion isn't included." |
| SharePoint | No proposal evidence; Proposal stage only from emailed quotes; amounts from email | "SharePoint: proposals and their prices aren't read." |
| Fellow.ai | Next steps and commitments from email and calendar only; fewer risks | "Fellow: meeting notes and action items aren't included." |
| Docusign | Negotiation and closed won fall back to email evidence; no contract values | "DocuSign: contract status and signed values aren't read." |
