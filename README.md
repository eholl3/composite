# Composite

A CRM you never fill in. Composite builds a seller's accounts, contacts and
pipeline on demand from the tools they already use, and keeps nothing.

## What it reads

| Source | Connector | Needed? |
|---|---|---|
| Outlook email and calendar | Microsoft 365 | Required |
| Teams chat | Microsoft 365 | Optional |
| SharePoint / OneDrive proposals | Microsoft 365 | Optional |
| Meeting notes and action items | Fellow.ai | Optional |
| Contracts out for signature and signed | Docusign | Optional |
| Contracts in review, out for signature and signed | Ironclad Contracts | Optional |

Each seller connects their own accounts in Claude (Settings > Connectors).
Composite works with whatever is connected and shows on the dashboard which
sources are missing and what they would add.

DocuSign and Ironclad are alternatives for contract status. A seller can
connect either one or both; when both are connected, a contract that appears in
both is counted once.

## Commands

- `/pipeline [window]`: the full dashboard (summary figures, suggested actions in priority order that cover every flag on the page and renewals with no deal open, pipeline board, sortable deal list with one-click filters, upcoming customer meetings, open commitments in both directions, accounts with their people and stated renewal dates, renewals coming up, closed deals with the reason a buyer gave, and a plain-text pipeline update to copy)
- `/account <company or domain>`: one account in depth
- `/deal <company or deal>`: one opportunity, with the evidence for each field
- `/contact <name or email>`: one person and their role in your deals
- `/followups [window]`: who is waiting on you and which deals went quiet
- `/prep <company, person or meeting>`: a one-page brief before a customer meeting

Plain questions work too: "what's going on with Northwind?", "which deals are stalling?"

## Promises

- **Read only.** Composite never sends, edits or deletes anything in any source.
- **Stores nothing.** No records, corrections, settings or cache. Each view is
  computed when asked for. A correction you give lasts for that conversation.
- **Derived, never invented.** No field without a source; no forecast or win probability.
- **Evidence on every inferred value**, with a confidence marker.

## Privacy, terms and support

- [Privacy Policy](PRIVACY.md)
- [Terms of Service](TERMS.md)
- [Support](SUPPORT.md)

## Version 0.7 limits

Sellers only (no manager view). Fixed six-stage pipeline. No billing, revenue
or company enrichment yet. Renewal dates appear only where a contract or the
customer states the term end. Contract status comes from DocuSign and Ironclad
only. Ironclad is read through its plain-language search, so what Composite
sees depends on what that search returns for the signed-in seller.

## Layout

```
.claude-plugin/plugin.json      manifest
PRIVACY.md, TERMS.md, SUPPORT.md  the pages the store listing links to
commands/                       the six slash commands
skills/composite-pipeline/
  SKILL.md                      the method: rules, read order, assembly, output
  references/sources.md         allowed read tools, and what each missing source costs
  references/matching.md        identity rules for people and accounts
  references/stages.md          opportunity detection, stages, amount, close date, stalled
  references/fields.md          every field on each record and where it comes from
  references/actions.md         suggested actions: what triggers each, and how they are ranked
  assets/dashboard-template.md  the dashboard page Claude fills with data
```
