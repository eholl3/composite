# Matching records across sources

Nothing is stored, so identity must be computed the same way on every run, or
the dashboard will show a different list each time. Apply these rules exactly.

## People

1. An email address is a person. The same address in Outlook, a calendar invite,
   a Fellow participant list, a DocuSign recipient or a Teams profile is the same
   person.
2. Two addresses merge into one person only when a signature or display name
   clearly ties them together (same full name and same company).
3. A person becomes a **contact** only after a two-way email exchange or a
   meeting both attended. Someone only copied is listed under the account as
   "also seen".
4. Name: display name on their email or invite; the signature when the display
   name is missing or is just the address. Title and phone: the signature block
   of their most recent email that has one.

## Accounts

1. A corporate email domain is an account. Everyone at acme.com rolls up to
   "acme.com".
2. Free-mail domains never form an account: gmail.com, googlemail.com, yahoo.*,
   outlook.com, hotmail.*, live.com, msn.com, icloud.com, me.com, aol.com,
   proton.me, protonmail.com, gmx.*, mail.com, zoho.com, yandex.*, qq.com, 163.com.
   Their senders are contacts with no account.
3. The seller's own domain(s) are colleagues, never accounts.
4. Show a domain as an account only with two-way contact, and not when it is a
   newsletter, notification, no-reply or automated sender, or a tool vendor
   sending system mail (for example docusign.net, microsoft.com notifications).
5. Account name: the company name in signatures from that domain; otherwise the
   domain with its suffix removed and capitalized ("acme.com" → "Acme").
6. Obvious same-company domains (acme.com and acme.co.uk with the same signature
   company name) may be shown together, marked "grouped by signature name, medium
   confidence". Otherwise keep domains apart; a user can group them for the
   current conversation.

## Linking other items to an account

| Item | Linked when | Confidence |
|---|---|---|
| Meeting (Outlook or Fellow) | An attendee is on the account's domain | High |
| DocuSign envelope | A recipient is on the account's domain | High |
| SharePoint proposal | Its file name contains the account name or domain stem, or the client name inside the document matches the account name or domain ("Acme", "Acme Corp", "acme.com" all match) | Medium; high when the same document also went out in DocuSign to someone at that domain |
| Teams message | Names the company or a contact, or sits in a chat or channel named for the account | Low; never sets stage or amount |

When a proposal or envelope matches an account with more than one open
opportunity, attach it to the opportunity with the most recent activity, and
say so in its evidence.
