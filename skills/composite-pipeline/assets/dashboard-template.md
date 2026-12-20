# Dashboard template

This file holds the Composite dashboard page. The HTML between the two code
fence lines below is the template: use it exactly as written, from
`<!doctype html>` to `</html>`, leaving out this heading, these notes and the
fence lines themselves. Replace only the `COMPOSITE_DATA` JSON block with the
assembled data, as `SKILL.md` step 5 describes.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Composite pipeline</title>
<style>
:root{
  --bg:#f6f5f2; --surface:#ffffff; --surface-2:#f0eee9; --text:#1d1c1a; --muted:#6b6862;
  --line:#e2dfd8; --accent:#2f5bd3; --accent-soft:#e6ecfb;
  --ok:#1f7a4d; --ok-soft:#e3f3ea; --warn:#a15c07; --warn-soft:#fbefdc; --bad:#b3261e; --bad-soft:#fbe5e3;
  --radius:10px; --shadow:0 1px 2px rgba(0,0,0,.05);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#151513; --surface:#1e1e1b; --surface-2:#262622; --text:#ecebe7; --muted:#a19e97;
    --line:#34332f; --accent:#7c9cf5; --accent-soft:#232d47;
    --ok:#5cc28d; --ok-soft:#1b2e24; --warn:#e3a54e; --warn-soft:#33281a; --bad:#f07a72; --bad-soft:#3a1f1d;
    --shadow:none;
  }
}
:root[data-theme="dark"]{
  --bg:#151513; --surface:#1e1e1b; --surface-2:#262622; --text:#ecebe7; --muted:#a19e97;
  --line:#34332f; --accent:#7c9cf5; --accent-soft:#232d47;
  --ok:#5cc28d; --ok-soft:#1b2e24; --warn:#e3a54e; --warn-soft:#33281a; --bad:#f07a72; --bad-soft:#3a1f1d;
  --shadow:none;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:14px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.wrap{max-width:1280px;margin:0 auto;padding:20px 16px 48px}
header{display:flex;flex-wrap:wrap;gap:12px;align-items:baseline;justify-content:space-between;margin-bottom:16px}
h1{font-size:20px;margin:0}
h2{font-size:15px;margin:0 0 10px}
a{color:var(--accent)}
.muted{color:var(--muted)}
.small{font-size:12px}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chip{display:inline-flex;align-items:center;gap:6px;padding:3px 9px;border-radius:999px;font-size:12px;background:var(--surface-2);border:1px solid var(--line)}
.dot{width:7px;height:7px;border-radius:50%}
.dot.ok{background:var(--ok)} .dot.missing{background:var(--muted)} .dot.error{background:var(--bad)}
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px;margin:14px 0 18px}
.kpi{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:12px 14px;box-shadow:var(--shadow)}
.kpi .v{font-size:24px;font-weight:650;font-variant-numeric:tabular-nums}
.kpi .l{font-size:12px;font-weight:600}
.kpi .s{color:var(--muted);font-size:12px;margin-top:2px}
.tabs{display:flex;gap:4px;border-bottom:1px solid var(--line);margin-bottom:14px;overflow-x:auto}
.tab{background:none;border:0;padding:8px 12px;font:inherit;color:var(--muted);cursor:pointer;border-bottom:2px solid transparent;white-space:nowrap}
.tab[aria-selected="true"]{color:var(--text);border-color:var(--accent);font-weight:600}
.board{display:grid;grid-auto-flow:column;grid-auto-columns:minmax(220px,1fr);gap:10px;overflow-x:auto;padding-bottom:6px}
.col{background:var(--surface-2);border-radius:var(--radius);padding:8px;min-height:120px}
.col h3{font-size:12px;margin:2px 4px 8px;display:flex;justify-content:space-between;color:var(--muted);text-transform:uppercase;letter-spacing:.03em}
.card{background:var(--surface);border:1px solid var(--line);border-radius:8px;padding:10px;margin-bottom:8px;cursor:pointer;box-shadow:var(--shadow)}
.card:hover,.card:focus-visible{border-color:var(--accent);outline:none}
.card .t{font-weight:600;margin-bottom:2px}
.card .a{font-variant-numeric:tabular-nums}
.row{display:flex;justify-content:space-between;gap:8px;align-items:center}
.badge{font-size:11px;padding:1px 7px;border-radius:999px;white-space:nowrap}
.badge.stalled{background:var(--warn-soft);color:var(--warn)}
.badge.low{background:var(--bad-soft);color:var(--bad)}
.badge.medium{background:var(--warn-soft);color:var(--warn)}
.badge.high{background:var(--ok-soft);color:var(--ok)}
.badge.overdue{background:var(--bad-soft);color:var(--bad)}
.badge.soon{background:var(--accent-soft);color:var(--accent)}
.badge.risk{background:var(--warn-soft);color:var(--warn)}
.card .line{margin-top:6px}
.card .todo{margin-top:6px;padding-top:6px;border-top:1px dashed var(--line)}
.badges{display:flex;flex-wrap:wrap;gap:4px;margin-top:6px}
.toolbar{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:10px}
.toolbar input{font:inherit;padding:6px 10px;border:1px solid var(--line);border-radius:8px;background:var(--surface);color:var(--text);width:420px;max-width:100%}
.nw{white-space:nowrap}
th[data-sort]{cursor:pointer;white-space:nowrap;user-select:none}
th[data-sort]:hover{color:var(--text)}
th[aria-sort="ascending"]::after{content:" \2191"} th[aria-sort="descending"]::after{content:" \2193"}
.people{list-style:none;padding:0;margin:0 0 14px}
.people li{padding:6px 0;border-bottom:1px dashed var(--line)}
.badge.won{background:var(--ok-soft);color:var(--ok)} .badge.lost{background:var(--surface-2);color:var(--muted)}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:14px;box-shadow:var(--shadow)}
table{width:100%;border-collapse:collapse}
th,td{text-align:left;padding:8px 6px;border-bottom:1px solid var(--line);vertical-align:top}
th{font-size:12px;color:var(--muted);font-weight:600}
tbody tr{cursor:pointer} tbody tr:hover{background:var(--surface-2)}
.num{text-align:right;font-variant-numeric:tabular-nums}
.table-scroll{overflow-x:auto}
.actions{margin-bottom:18px}
.actions-h{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:baseline;gap:4px 12px;margin-bottom:6px}
.actions-h h2{margin:0}
.act{list-style:none;margin:0;padding:0}
.act li{display:grid;grid-template-columns:28px 1fr auto;gap:4px 10px;padding:10px 0;border-top:1px solid var(--line);align-items:start}
.act li:first-child{border-top:0}
.act .n{font-weight:650;font-variant-numeric:tabular-nums;color:var(--muted);text-align:right}
.act .do{font-weight:600}
.act .why{color:var(--muted);font-size:12px;margin-top:2px}
.badge.p-high{background:var(--accent);color:var(--surface)}
.badge.p-medium{background:var(--accent-soft);color:var(--accent)}
.badge.p-low{background:var(--surface-2);color:var(--muted)}
.linkbtn{background:none;border:0;padding:0;font:inherit;font-size:12px;color:var(--accent);cursor:pointer;text-decoration:underline}
details.how{margin-top:8px} details.how summary{cursor:pointer;color:var(--accent)}
details.how table{margin-top:6px} details.how td,details.how th{padding:4px 6px}
.notes{margin-top:18px}
dialog{border:1px solid var(--line);border-radius:12px;padding:0;max-width:720px;width:calc(100% - 32px);background:var(--surface);color:var(--text)}
dialog::backdrop{background:rgba(0,0,0,.35)}
.dlg-h{display:flex;justify-content:space-between;align-items:start;padding:16px 18px;border-bottom:1px solid var(--line);gap:12px}
.dlg-b{padding:14px 18px 20px;max-height:70vh;overflow:auto}
.close{background:none;border:1px solid var(--line);border-radius:6px;padding:4px 10px;color:var(--text);cursor:pointer;font:inherit}
.fields{display:grid;grid-template-columns:150px 1fr;gap:6px 12px;margin:0 0 14px}
.fields dt{color:var(--muted)}
.fields dd{margin:0}
.ev{font-size:12px;color:var(--muted);margin-top:2px}
.ev q{font-style:italic}
.tl{list-style:none;padding:0;margin:0}
.tl li{padding:6px 0;border-bottom:1px dashed var(--line);display:grid;grid-template-columns:90px 80px 1fr;gap:8px}
button.kpi{font:inherit;color:inherit;text-align:left;cursor:pointer;width:100%}
button.kpi:hover,button.kpi:focus-visible{border-color:var(--accent);outline:none}
.fchip{font:inherit;font-size:12px;padding:4px 10px;border-radius:999px;border:1px solid var(--line);background:var(--surface);color:var(--muted);cursor:pointer;white-space:nowrap}
.fchip[aria-pressed="true"]{background:var(--accent-soft);color:var(--accent);border-color:var(--accent);font-weight:600}
.badge.thin{background:var(--surface-2);color:var(--muted);border:1px solid var(--line)}
.copybox{width:100%;min-height:300px;font:12px/1.5 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;padding:10px;border:1px solid var(--line);border-radius:8px;background:var(--surface-2);color:var(--text);resize:vertical}
.btn{font:inherit;font-size:12px;padding:5px 12px;border-radius:8px;border:1px solid var(--line);background:var(--surface);color:var(--text);cursor:pointer}
.btn:hover{border-color:var(--accent)}
.strip{margin-top:12px} .strip ul{list-style:none;margin:0;padding:0} .strip li{padding:6px 0;border-top:1px dashed var(--line);cursor:pointer} .strip li:first-child{border-top:0}
.grp td{background:var(--surface-2);font-size:12px;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.03em;cursor:default}
.basis{color:var(--muted);font-size:11px;white-space:nowrap}
.fail{background:var(--bad-soft);color:var(--bad);border-radius:var(--radius);padding:12px 14px;margin:0 0 14px}
@media (max-width:600px){.fields{grid-template-columns:1fr}.tl li{grid-template-columns:1fr}.act li{grid-template-columns:22px 1fr}.act .p{grid-column:2}
  .kpis{grid-template-columns:1fr 1fr;gap:8px}.kpi{padding:10px}.kpi .v{font-size:19px}}
</style>
</head>
<body>
<!--
  COMPOSITE DASHBOARD TEMPLATE
  Claude: copy this file unchanged except for the JSON inside #COMPOSITE_DATA.
  The sample data below is fictional and shows the expected shape.
-->
<script type="application/json" id="COMPOSITE_DATA">
{
  "seller": {"name": "Sample Seller", "email": "seller@yourco.example"},
  "generatedAt": "2026-11-30T09:00:00",
  "window": "Last 90 days (Sep 1 to Nov 30, 2026)",
  "currency": "USD",
  "sources": [
    {"name": "Outlook email", "status": "ok"},
    {"name": "Outlook calendar", "status": "ok"},
    {"name": "Teams", "status": "ok"},
    {"name": "SharePoint", "status": "ok"},
    {"name": "Fellow", "status": "missing", "note": "Meeting notes and action items aren't included."},
    {"name": "DocuSign", "status": "error", "note": "Sign-in expired; contract status not read."},
    {"name": "Ironclad", "status": "ok"}
  ],
  "opportunities": [
    {
      "id": "o1", "name": "Northwind: Analytics pilot", "account": "northwind.example",
      "stage": "Proposal", "amount": 48000, "amountText": null, "amountBasis": "per year",
      "amountEvidence": {"source": "SharePoint", "item": "Northwind_Proposal_v3.docx", "date": "2026-11-18", "quote": "Annual subscription: $48,000", "confidence": "medium"},
      "stageEvidence": {"source": "Outlook email", "item": "RE: Proposal for pilot", "date": "2026-11-18", "quote": "Attached is the updated proposal we discussed.", "confidence": "high", "url": "https://outlook.office.com/mail/id/EXAMPLE"},
      "closeDate": "2027-01-31", "closeEvidence": {"source": "Outlook email", "item": "RE: Timeline", "date": "2026-11-10", "quote": "we'd like to be live by end of January", "confidence": "medium"},
      "nextStep": "Pricing review call, Dec 3", "lastActivity": "2026-11-26", "daysInStage": 12, "stalled": false,
      "contacts": [{"name": "Dana Ruiz", "email": "dana@northwind.example", "title": "Head of Analytics", "role": "Champion"}, {"name": "Sam Ito", "email": "sam@northwind.example", "title": "CFO", "role": "Decision maker"}],
      "risks": [{"text": "Competitor named", "quote": "We're also looking at another vendor's trial.", "source": "Teams", "date": "2026-11-20", "confidence": "low"}],
      "summary": "Proposal v3 sent after two discovery calls; buyer wants to go live by end of January. Pricing review booked for Dec 3.",
      "timeline": [
        {"date": "2026-11-26", "source": "Calendar", "text": "Pricing review scheduled for Dec 3"},
        {"date": "2026-11-18", "source": "SharePoint", "text": "Northwind_Proposal_v3.docx updated and shared"},
        {"date": "2026-10-29", "source": "Calendar", "text": "Discovery call with Dana Ruiz, Sam Ito"}
      ]
    },
    {
      "id": "o2", "name": "Contoso: Platform expansion", "account": "contoso.example",
      "stage": "Negotiation", "amount": null, "amountText": "$90k to $120k", "amountLow": 90000,
      "amountEvidence": {"source": "Outlook email", "item": "Budget", "date": "2026-11-05", "quote": "budget is somewhere between 90 and 120", "confidence": "medium"},
      "stageEvidence": {"source": "Outlook email", "item": "MSA redlines", "date": "2026-11-12", "quote": "Legal has returned the MSA with comments.", "confidence": "medium"},
      "nextStep": "Reply to legal's redlines (you owe a response)", "lastActivity": "2026-11-12", "daysInStage": 18, "stalled": true, "stalledReason": "Your reply on redlines is 18 days overdue",
      "contacts": [{"name": "Lee Park", "email": "lee@contoso.example", "role": "Legal"}],
      "risks": [], "summary": "Contract in legal review; their redlines await your reply.",
      "timeline": [{"date": "2026-11-12", "source": "Email", "text": "Legal returned MSA with comments"}]
    },
    {
      "id": "o4", "name": "Northwind: Onboarding workshop", "account": "northwind.example",
      "stage": "Closed won", "amount": 6000, "closeDate": "2026-10-02",
      "stageEvidence": {"source": "DocuSign", "item": "Northwind workshop order form", "date": "2026-10-02", "quote": "Status: completed", "confidence": "high"},
      "lastActivity": "2026-10-02", "contacts": [], "risks": [], "summary": "Workshop order signed Oct 2.", "timeline": []
    },
    {
      "id": "o3", "name": "Fabrikam: Team licenses", "account": "fabrikam.example",
      "stage": "Discovery", "amount": null,
      "stageEvidence": {"source": "Outlook calendar", "item": "Intro call", "date": "2026-11-21", "quote": "Intro call: Fabrikam x YourCo", "confidence": "high"},
      "nextStep": "Follow-up demo not yet scheduled", "lastActivity": "2026-11-21", "daysInStage": 9, "stalled": false,
      "contacts": [{"name": "Ari Cole", "email": "ari@fabrikam.example", "role": "Evaluator"}], "risks": [], "summary": "First call held; demo requested.", "timeline": []
    }
  ],
  "accounts": [
    {"domain": "northwind.example", "name": "Northwind", "status": "prospect", "relationship": "strong", "lastActivity": "2026-11-26", "nextMeeting": "2026-12-03", "contacts": 4, "openDeals": 1, "openAmount": 48000, "summary": "Active pilot proposal; responsive champion.",
     "people": [
       {"name": "Dana Ruiz", "email": "dana@northwind.example", "title": "Head of Analytics", "phone": "+1 555 0100", "lastContact": "2026-11-26"},
       {"name": "Sam Ito", "email": "sam@northwind.example", "title": "CFO", "lastContact": "2026-11-18"},
       {"name": "Kim Osei", "email": "kim@northwind.example", "lastContact": "2026-10-29", "alsoSeen": true}
     ]},
    {"domain": "contoso.example", "name": "Contoso", "status": "customer", "relationship": "cooling", "lastActivity": "2026-11-12", "nextMeeting": null, "renewalDate": "2027-02-28", "renewalEvidence": {"source": "Ironclad", "item": "Contoso MSA 2025", "date": "2025-03-01", "quote": "Initial term ends February 28, 2027.", "confidence": "high"}, "contacts": 3, "openDeals": 1, "openAmount": null, "summary": "Expansion stuck on redlines.",
     "people": [{"name": "Lee Park", "email": "lee@contoso.example", "title": "Counsel", "lastContact": "2026-11-12"}],
     "commitments": [
       {"text": "Send back the MSA with your comments", "owner": "you", "due": "2026-11-19", "opportunity": "o2", "evidence": {"source": "Outlook email", "item": "MSA redlines", "date": "2026-11-12", "quote": "Can you turn these around by the 19th?", "confidence": "medium"}},
       {"text": "Confirm the budget range with finance", "owner": "Lee Park", "evidence": {"source": "Fellow", "item": "Contoso expansion call", "date": "2026-11-05", "quote": "Lee to confirm budget with finance.", "confidence": "high"}}
     ]},
    {"domain": "fabrikam.example", "name": "Fabrikam", "status": "prospect", "relationship": "steady", "lastActivity": "2026-11-21", "nextMeeting": null, "contacts": 1, "openDeals": 1, "openAmount": null, "summary": "New conversation after an intro call."}
  ],
  "meetings": [
    {"date": "2026-12-03", "time": "10:00", "title": "Pricing review", "account": "northwind.example", "opportunity": "o1",
     "attendees": [{"name": "Dana Ruiz", "title": "Head of Analytics"}, {"name": "Sam Ito", "title": "CFO"}, {"name": "Noor Haddad", "title": "Procurement Manager", "firstMeeting": true}]}
  ],
  "actions": [
    {"opportunity": "o3", "type": "no_next_step", "action": "Propose demo times to Ari Cole", "reason": "Demo requested on the Nov 21 intro call, nothing scheduled", "since": "2026-11-21",
     "evidence": {"source": "Outlook calendar", "item": "Intro call", "date": "2026-11-21", "quote": "Intro call: Fabrikam x YourCo", "confidence": "medium"}},
    {"opportunity": "o2", "type": "reply_owed", "action": "Reply to Lee Park's MSA redlines", "reason": "Legal returned the MSA on Nov 12 and you have not replied for 18 days", "since": "2026-11-12",
     "evidence": {"source": "Outlook email", "item": "MSA redlines", "date": "2026-11-12", "quote": "Legal has returned the MSA with comments.", "confidence": "high"}},
    {"opportunity": "o2", "type": "single_contact", "action": "Ask Lee Park who on the business side is sponsoring the expansion", "reason": "Lee is the only person at Contoso in any thread or meeting on this deal", "since": "2026-11-12",
     "evidence": {"source": "Outlook email", "item": "MSA redlines", "date": "2026-11-12", "quote": "Legal has returned the MSA with comments.", "confidence": "high"}},
    {"account": "contoso.example", "type": "renewal_unstarted", "action": "Ask Contoso about renewing before the term ends on Feb 28", "reason": "The current term ends in 90 days and no renewal deal is open", "since": "2025-03-01",
     "evidence": {"source": "Ironclad", "item": "Contoso MSA 2025", "date": "2025-03-01", "quote": "Initial term ends February 28, 2027.", "confidence": "high"}},
    {"opportunity": "o1", "type": "risk", "action": "Ask Dana Ruiz what the other vendor's trial is being judged on", "reason": "A competitor's trial was mentioned on Nov 20", "since": "2026-11-20",
     "evidence": {"source": "Teams", "item": "Northwind deal chat", "date": "2026-11-20", "quote": "We're also looking at another vendor's trial.", "confidence": "low"}},
    {"opportunity": "o1", "type": "meeting_prep", "action": "Prepare for the Dec 3 pricing review with Sam Ito", "reason": "Pricing review with the decision maker is in 3 days", "since": "2026-11-26",
     "evidence": {"source": "Outlook calendar", "item": "Pricing review", "date": "2026-12-03", "confidence": "high"}}
  ],
  "notes": ["Accounts shown: 3 of 3 with two-way contact in the window.", "Corrections you give in chat apply to this conversation only; Composite stores nothing."]
}
</script>

<div class="wrap">
  <div class="fail" id="fail" hidden></div>
  <header>
    <div>
      <h1>Pipeline</h1>
      <div class="muted small" id="meta"></div>
      <div style="margin-top:6px"><button type="button" class="btn" id="update-btn" title="A plain-text summary you can paste into an email or chat yourself">Pipeline update as text</button></div>
    </div>
    <div class="chips" id="sources" aria-label="Sources"></div>
  </header>

  <section class="kpis" id="kpis" aria-label="Summary"></section>

  <section class="panel actions" aria-labelledby="actions-title">
    <div class="actions-h"><h2 id="actions-title">Suggested actions</h2><span class="muted small">Highest likely impact on winning a deal first</span></div>
    <ol class="act" id="actions"></ol>
    <div id="actions-more"></div>
    <details class="how small muted"><summary>How this is ranked</summary><div id="actions-how"></div></details>
  </section>

  <nav class="tabs" role="tablist">
    <button class="tab" role="tab" aria-selected="true" data-view="board">Pipeline</button>
    <button class="tab" role="tab" aria-selected="false" data-view="deals">Deal list</button>
    <button class="tab" role="tab" aria-selected="false" data-view="meetings" id="tab-meetings">Meetings</button>
    <button class="tab" role="tab" aria-selected="false" data-view="promises" id="tab-promises">Commitments</button>
    <button class="tab" role="tab" aria-selected="false" data-view="accounts">Accounts</button>
    <button class="tab" role="tab" aria-selected="false" data-view="closed">Closed</button>
  </nav>

  <section id="view-board"><div class="board" id="board"></div><div id="renewals"></div></section>
  <section id="view-deals" hidden><div class="toolbar"><input type="search" id="deal-filter" placeholder="Filter deals by name, account, stage or person" aria-label="Filter deals"><span class="chips" id="deal-quick" aria-label="Quick filters"></span></div><div class="panel table-scroll"><table id="deals"></table></div></section>
  <section id="view-meetings" hidden><div class="panel table-scroll"><table id="meet"></table></div></section>
  <section id="view-promises" hidden><div class="muted small" id="prom-sum" style="margin-bottom:8px"></div><div class="panel table-scroll"><table id="prom"></table></div></section>
  <section id="view-accounts" hidden><div class="toolbar"><input type="search" id="acct-filter" placeholder="Filter accounts by name, domain, status or person" aria-label="Filter accounts"><span class="chips" id="acct-quick" aria-label="Quick filters"></span></div><div class="panel table-scroll"><table id="acct"></table></div></section>
  <section id="view-closed" hidden><div class="muted small" id="closed-sum" style="margin-bottom:8px"></div><div class="panel table-scroll"><table id="closed"></table></div></section>

  <section class="notes muted small" id="notes"></section>
</div>

<dialog id="dlg" aria-labelledby="dlg-title">
  <div class="dlg-h"><div><h2 id="dlg-title"></h2><div class="muted small" id="dlg-sub"></div></div><button class="close" id="dlg-close">Close</button></div>
  <div class="dlg-b" id="dlg-body"></div>
</dialog>

<script>
(function(){
  // If the data block is not valid JSON, or something below breaks, say so plainly instead of leaving an empty page.
  function fail(what, e, all){ var f=document.getElementById('fail'); f.hidden=false; if(all) [].forEach.call(f.parentNode.children, function(c){ if(c!==f) c.hidden=true; }); f.textContent = what+' Ask Composite to build the dashboard again. ('+String(e&&e.message||e)+')'; }
  var D;
  try{ D = JSON.parse(document.getElementById('COMPOSITE_DATA').textContent); }
  catch(e){ fail('The data for this dashboard could not be read, so nothing is shown.', e, true); return; }
  if(!D || typeof D!=='object' || Array.isArray(D)) D = {};
  try{
  var OPEN = ['Conversation','Discovery','Evaluation','Proposal','Negotiation'];
  function arr(v){ return Array.isArray(v) ? v.filter(function(x){ return x!=null; }) : []; }
  function objs(v){ return arr(v).filter(function(x){ return typeof x==='object'; }); }
  function yes(v){ return v===true || /^(true|yes)$/i.test(String(v)); }
  var opps = objs(D.opportunities), accts = objs(D.accounts).filter(function(a){ return a.domain; });
  D.actions = objs(D.actions); D.sources = objs(D.sources);
  D.notes = typeof D.notes==='string' ? [D.notes] : arr(D.notes);
  D.meetings = D.meetings==null ? null : objs(D.meetings);
  // The data is written by hand on every run, so tidy it before use: a stage in the wrong case
  // or an amount typed as text must not drop a deal from the board or break a total.
  var problems = [];
  // Dates must be written YYYY-MM-DD (a time may follow). Anything else is shown as written and never counted,
  // because a browser will happily read "Dec 18" as a day in 2001.
  function pd(d){ var m=/^(\d{4})-(\d{2})-(\d{2})(T|$)/.exec(String(d==null?'':d).trim()); if(!m) return null; var x=new Date(+m[1],+m[2]-1,+m[3]); return isNaN(x)||x.getMonth()!==+m[2]-1 ? null : x; }
  var gen = D.generatedAt ? new Date(D.generatedAt) : null;
  var now = gen && !isNaN(gen) ? gen : new Date();
  var today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
  var CANON = {}; OPEN.concat(['Closed won','Closed lost']).forEach(function(s){ CANON[s.toLowerCase()]=s; });
  CANON.won='Closed won'; CANON.lost='Closed lost';
  function num(v){
    if(v==null || v==='') return null;
    if(typeof v==='number') return isFinite(v) ? v : null;
    var t = String(v).trim();
    return /^[^\d\-]{0,4}-?[\d,]+(\.\d+)?$/.test(t) ? Number(t.replace(/[^\d.\-]/g,'')) : null;
  }
  var acctByName = {}; accts.forEach(function(a){ if(a.name) acctByName[String(a.name).toLowerCase()] = a.domain; a.people = arr(a.people).map(function(p){ return typeof p==='string' ? {name:p} : p; }); a.commitments = objs(a.commitments); });
  var seenId = {};
  opps.forEach(function(o,i){
    if(o.id==null) o.id = 'opp'+i;
    o.id = String(o.id);
    if(seenId[o.id]){ problems.push('Two deals share the id "'+o.id+'" ("'+(seenId[o.id].name||'')+'" and "'+(o.name||'')+'"). Both are shown, but suggested actions for that id go to the first.'); o.id = o.id+'-'+i; }
    seenId[o.id] = o;
    if(o.name==null) o.name = 'Unnamed deal';
    // A deal that names its account instead of giving the domain still belongs to that account.
    if(o.account && !accts.some(function(a){ return a.domain===o.account; }) && acctByName[String(o.account).toLowerCase()]) o.account = acctByName[String(o.account).toLowerCase()];
    o.contacts = arr(o.contacts).map(function(c){ return typeof c==='string' ? {name:c} : c; });
    o.risks = arr(o.risks).map(function(r){ return typeof r==='string' ? {text:r} : r; });
    o.timeline = objs(o.timeline);
    o.stalled = yes(o.stalled);
    if(o.closeDate && !pd(o.closeDate)) problems.push('"'+o.name+'" has a close date this page cannot read ("'+o.closeDate+'"). It is shown as written and left out of the close-date figures.');
    var key = String(o.stage||'').trim().toLowerCase().replace(/[\s_\-]+/g,' ');
    if(CANON[key]) o.stage = CANON[key];
    else { problems.push('"'+(o.name||o.id)+'" has a stage this page does not know ("'+(o.stage||'none')+'"), so it is on the deal list but not on the board.'); o.stage = String(o.stage||'Unknown'); o.badStage = true; }
    var raw = o.amount; o.amount = num(raw);
    if(o.amount==null && raw!=null && raw!=='' && !o.amountText) o.amountText = String(raw);
    o.amountLow = num(o.amountLow); o.daysInStage = num(o.daysInStage);
  });
  accts.forEach(function(a){ a.openAmount = num(a.openAmount); });
  var byId = {}; opps.forEach(function(o){ byId[o.id]=o; });
  var acctBy = {}; accts.forEach(function(a){ acctBy[a.domain]=a; });

  function esc(s){ return String(s==null?'':s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];}); }
  function money(n){ if(n==null) return ''; try{ return new Intl.NumberFormat(undefined,{style:'currency',currency:D.currency||'USD',maximumFractionDigits:0}).format(n);}catch(e){ return String(n);} }
  function amt(o){ return o.amount!=null ? money(o.amount) : (o.amountText || ''); }
  // How the source framed the price ("per year", "3-year total"). Shown beside the amount, never used to convert it.
  function basis(o){ return amt(o) && o.amountBasis ? String(o.amountBasis) : ''; }
  function amtB(o){ return esc(amt(o))+(basis(o)?' <span class="basis">'+esc(basis(o))+'</span>':''); }
  function date(d){ if(!d) return ''; var x=pd(d); return x ? x.toLocaleDateString(undefined, x.getFullYear()===today.getFullYear() ? {month:'short',day:'numeric'} : {month:'short',day:'numeric',year:'numeric'}) : esc(d); }
  function acctName(dom){ return (acctBy[dom]&&acctBy[dom].name) || dom || ''; }
  function conf(c){ return c ? '<span class="badge '+esc(c)+'">'+esc(c)+'</span>' : ''; }
  // A link back to the item in its source, when the source gave one. Only https links are made clickable.
  function link(u){ return (typeof u==='string' && /^https:\/\/[^\s"'<>]+$/i.test(u)) ? ' · <a class="src" href="'+esc(u)+'" target="_blank" rel="noopener noreferrer">Open in source</a>' : ''; }
  function ev(e){ if(!e || typeof e!=='object') return ''; return '<div class="ev">'+esc(e.source)+(e.item?' · '+esc(e.item):'')+(e.date?' · '+date(e.date):'')+(e.quote?' · <q>'+esc(e.quote)+'</q>':'')+' '+conf(e.confidence)+link(e.url)+'</div>'; }

  document.getElementById('meta').textContent = [D.seller&&D.seller.name, D.window, gen&&!isNaN(gen)?'Built '+gen.toLocaleString(undefined,{dateStyle:'medium',timeStyle:'short'}):''].filter(Boolean).join(' · ');
  document.getElementById('sources').innerHTML = D.sources.map(function(s){
    var label = s.status==='ok'?'':(s.status==='missing'?' (not connected)':' (couldn\'t read)');
    return '<span class="chip" title="'+esc(s.note||'')+'"><span class="dot '+esc(s.status)+'"></span>'+esc(s.name)+label+'</span>';
  }).join('');

  var open = opps.filter(function(o){ return OPEN.indexOf(o.stage)>=0; });
  var known = open.filter(function(o){ return o.amount!=null; });
  var total = known.reduce(function(s,o){ return s+o.amount; },0);
  var ranged = open.filter(function(o){ return o.amount==null && o.amountText; });
  var noAmt = open.length - known.length - ranged.length;
  // Suggested actions. The order is computed here, from the rule in references/actions.md,
  // so it comes out the same on every run. Keep the two in step.
  var TYPES = {
    reply_owed:             [40, 'Buyer is waiting on your reply'],
    commitment_due:         [36, 'You promised this and it is still open'],
    signature_pending:      [34, 'Contract is out and not signed'],
    risk:                   [30, 'A risk to the deal needs an answer'],
    renewal_unstarted:      [30, 'A renewal is coming and no deal is open for it'],
    key_person_quiet:       [28, 'A key person has gone quiet or left'],
    buyer_silent:           [25, 'Buyer has gone quiet'],
    no_next_step:           [20, 'No next step is booked'],
    single_contact:         [18, 'Only one person at the buyer is involved'],
    missing_decision_maker: [15, 'No decision maker is involved yet'],
    meeting_prep:           [10, 'A meeting is coming up']
  };
  var STAGE_PTS = {Negotiation:25, Proposal:20, Evaluation:14, Discovery:8, Conversation:4};
  // An action on a renewal belongs to an account, not a deal. An existing customer counts like a deal in Evaluation.
  var CUSTOMER_PTS = 14;
  function acctKey(v){ return acctBy[v] ? v : (acctByName[String(v||'').toLowerCase()] || v); }
  function forAcct(a){ return !a.opportunity && a.type==='renewal_unstarted' && acctBy[acctKey(a.account)]; }
  function rankAmt(o){ return o.amount!=null ? o.amount : (o.amountLow!=null ? o.amountLow : null); }
  var maxAmt = open.reduce(function(m,o){ var v=rankAmt(o); return v!=null && v>m ? v : m; },0);
  function daysTo(d){ var x=pd(d); return x ? Math.round((x-today)/864e5) : null; }
  function ago(d){ var n=daysTo(d); if(n==null) return ''; n=-n; return n<=0 ? 'today' : (n===1 ? 'yesterday' : n+'d ago'); }
  // A close date is only ever one the buyer stated. Say how near it is, or that it has passed.
  function closeBadge(o){
    var d = daysTo(o.closeDate); if(d==null) return '';
    if(d<0) return '<span class="badge overdue">Close date passed '+(-d)+'d ago</span>';
    if(d<=30) return '<span class="badge soon">Closes '+(d===0?'today':'in '+d+'d')+'</span>';
    return '';
  }
  function scoreAcctAction(a){
    var ac = acctBy[acctKey(a.account)], t = TYPES[a.type];
    var v = opps.reduce(function(m,o){ return o.account===ac.domain && o.stage==='Closed won' && o.amount!=null && (m==null || o.amount>m) ? o.amount : m; }, null);
    var valPts = (v!=null && maxAmt>0) ? Math.min(20, Math.max(5, Math.round(20*v/maxAmt))) : 8;
    var d = daysTo(ac.renewalDate), timePts = d==null ? 0 : (d<=30 ? 15 : (d<=60 ? 10 : (d<=120 ? 5 : 0)));
    var timeTxt = d==null ? 'no term end stated' : (d<0 ? 'term end passed' : 'term ends in '+plural(d,'day'));
    var sc = t[0] + CUSTOMER_PTS + valPts + timePts;
    return {a:a, o:null, acct:ac, score:sc, label: sc>=70?'High':(sc>=45?'Medium':'Low'), v:v, d:d,
      parts: t[1]+' ('+t[0]+') · Existing customer ('+CUSTOMER_PTS+') · '+(v!=null?'signed for '+money(v):'no signed amount in the window')+' ('+valPts+') · '+timeTxt+' ('+timePts+')'};
  }
  function scoreAction(a){
    if(!a.opportunity) return scoreAcctAction(a);
    var o = byId[a.opportunity], t = TYPES[a.type] || [15, 'Other'];
    var v = rankAmt(o), valPts = (v!=null && maxAmt>0) ? Math.max(5, Math.round(20*v/maxAmt)) : 8;
    var d = daysTo(o.closeDate), timePts = d==null ? 0 : (d<=14 ? 15 : (d<=30 ? 10 : (d<=60 ? 5 : 0)));
    var timeTxt = d==null ? 'no close date' : (d<0 ? 'close date passed' : (d===0 ? 'closes today' : 'closes in '+d+(d===1?' day':' days')));
    var s = t[0] + (STAGE_PTS[o.stage]||0) + valPts + timePts;
    return {a:a, o:o, score:s, label: s>=70?'High':(s>=45?'Medium':'Low'), v:v, d:d,
      parts: t[1]+' ('+t[0]+') · '+o.stage+' ('+(STAGE_PTS[o.stage]||0)+') · '+(amt(o)||'no amount')+' ('+valPts+') · '+timeTxt+' ('+timePts+')'};
  }
  // Worked out before the actions are ranked, because the page adds actions from them.
  var QUIET = 21;
  var renewing = accts.filter(renewSoon).sort(function(a,b){ return daysTo(a.renewalDate)-daysTo(b.renewalDate); });
  var sellerName = String(D.seller&&D.seller.name||'').toLowerCase();
  var proms = [];
  accts.forEach(function(a){ a.commitments.forEach(function(c){
    var own = String(c.owner||'').trim(), mine = /^(you|me|seller|i)$/i.test(own) || (!!sellerName && own.toLowerCase()===sellerName);
    var o = byId[c.opportunity]; if(o && OPEN.indexOf(o.stage)<0) o = null;
    if(!o){ var os = openAt(a).sort(bySize); o = os.length===1 ? os[0] : null; }
    var since = c.since || (c.evidence&&c.evidence.date) || null;
    proms.push({c:c, a:a, o:o, mine:mine, due:daysTo(c.due), age: daysTo(since)==null ? null : -daysTo(since)});
  }); });
  proms.sort(function(x,y){ return (y.mine-x.mine) || ((x.due==null?1e6:x.due)-(y.due==null?1e6:y.due)) || ((y.age||0)-(x.age||0)); });
  var meets = (D.meetings || accts.filter(function(a){ return a.nextMeeting; }).map(function(a){ return {date:a.nextMeeting, account:a.domain}; }))
    .map(function(m){ var a=acctBy[m.account] ? m.account : (acctByName[String(m.account||'').toLowerCase()]||m.account); return {m:m, d:daysTo(m.date), account:a, o: byId[m.opportunity] || open.filter(function(o){ return o.account===a; }).sort(bySize)[0] || null}; })
    .filter(function(x){ return x.d!=null && x.d>=0; })
    .sort(function(x,y){ return (x.d-y.d) || String(x.m.time||'').localeCompare(String(y.m.time||'')); });
  // Actions the page adds itself, so the ranked list never misses something the page flags on a card.
  // Each is worked out from data already shown (a late promise, a quiet or departed key person, a deal on one
  // contact, no next step, a renewal with no deal), and only when the supplied list has none of that kind for
  // the deal. The rule is in references/actions.md under "Actions the page adds".
  function hasAct(o, types){ return D.actions.some(function(a){ return a.opportunity===o.id && types.indexOf(a.type)>=0; }); }
  function who(c){ return c.name||c.email||'your contact'; }
  var STOP = /^(the|and|for|with|your|you|our|their|his|her|them|that|this|from|back|send|sent|reply|share|give|get|ask|over|about|what|who|will|has|have|not|new|its)$/;
  function words(t){ return String(t||'').toLowerCase().split(/[^a-z0-9]+/).filter(function(w){ return w.length>=3 && !STOP.test(w); }); }
  function covered(o, text){ var w = words(text); return D.actions.some(function(a){ if(a.opportunity!==o.id) return false; var v = words(a.action); return w.some(function(x){ return v.indexOf(x)>=0; }); }); }
  var added = [];
  function add(x){ x.auto = true; added.push(x); }
  open.forEach(function(o){
    var an = acctName(o.account) || 'the buyer';
    if(!hasAct(o,['commitment_due'])){
      var late = proms.filter(function(x){ return x.mine && x.o===o && x.c.text && !covered(o, x.c.text) && (x.due!=null ? x.due<0 : (!x.c.due && x.age!=null && x.age>=3)); })
        .sort(function(x,y){ return (y.age||0)-(x.age||0); })[0];
      if(late) add({opportunity:o.id, type:'commitment_due', action:'Deliver what you promised: '+late.c.text,
        reason: late.due!=null ? 'Due '+plainDate(late.c.due)+' and '+plural(-late.due,'day')+' overdue' : 'Promised '+plural(late.age,'day')+' ago and nothing later fulfils it',
        since: late.c.since||(late.c.evidence&&late.c.evidence.date)||late.c.due, evidence: late.c.evidence});
    }
    var g = goneKey(o)[0];
    if(!hasAct(o,['key_person_quiet'])){
      var q = quietKey(o).sort(function(a,b){ return daysTo(personOf(o,a).last)-daysTo(personOf(o,b).last); })[0];
      if(g) add({opportunity:o.id, type:'key_person_quiet', action:'Find out who has taken over from '+who(g)+' at '+an,
        reason: who(g)+(g.role?' ('+g.role+')':'')+' may have left: a bounce or auto-reply says so', since:o.lastActivity});
      else if(q && !hasAct(o,['buyer_silent'])) add({opportunity:o.id, type:'key_person_quiet', action:'Get back in touch with '+who(q),
        reason: who(q)+' ('+q.role+') was last heard from on '+plainDate(personOf(o,q).last)+', '+plural(-daysTo(personOf(o,q).last),'day')+' ago', since:personOf(o,q).last});
    }
    if(thin(o) && !g && !hasAct(o,['single_contact','missing_decision_maker']))
      add({opportunity:o.id, type:'single_contact', action:'Ask '+who(o.contacts[0])+' who else is involved in the decision',
        reason: who(o.contacts[0])+' is the only person at '+an+' on this deal', since:o.lastActivity});
    if(!o.nextStep && !D.actions.some(function(a){ return a.opportunity===o.id; }) && !meets.some(function(x){ return x.account===o.account; }) &&
       !proms.some(function(x){ return x.a.domain===o.account && (!x.o || x.o===o); }))
      add({opportunity:o.id, type:'no_next_step', action:'Agree a next step with '+an,
        reason:'No meeting is booked and nobody has an open commitment', since:o.lastActivity});
  });
  renewing.forEach(function(a){
    if(renewDeal(a) || D.actions.some(function(x){ return forAcct(x) && acctKey(x.account)===a.domain; })) return;
    var d = daysTo(a.renewalDate);
    add({account:a.domain, type:'renewal_unstarted', action:'Start the renewal conversation with '+(a.name||a.domain),
      reason:'The term '+(d<0?'ended '+plainDate(a.renewalDate):'ends '+plainDate(a.renewalDate)+', in '+plural(d,'day')+',')+' and no renewal deal is open',
      since:(a.renewalEvidence&&a.renewalEvidence.date)||null, evidence:a.renewalEvidence});
  });
  D.actions = D.actions.concat(added);
  var orphan = D.actions.filter(function(a){ return !byId[a.opportunity] && !forAcct(a); }).length;
  if(orphan) problems.push(orphan+' suggested action'+(orphan===1?'':'s')+' pointed at a deal or account that is not in the data and '+(orphan===1?'is':'are')+' not shown.');
  var ranked = D.actions.filter(function(a){ var o=byId[a.opportunity]; return (o && OPEN.indexOf(o.stage)>=0) || forAcct(a); }).map(scoreAction);
  ranked.sort(function(x,y){
    return (y.score-x.score) || ((y.v||0)-(x.v||0)) || ((x.d==null?1e9:x.d)-(y.d==null?1e9:y.d)) ||
      String(x.a.since||'9999').localeCompare(String(y.a.since||'9999'));
  });
  var byOpp = {}, byAcct = {}; ranked.forEach(function(r,i){ r.rank=i+1; if(r.o) (byOpp[r.o.id]=byOpp[r.o.id]||[]).push(r); else (byAcct[r.acct.domain]=byAcct[r.acct.domain]||[]).push(r); });
  var AUTO_TIP = 'Claude\'s list had no action of this kind here, so the page added it from what it flags: a late promise, a quiet or departed key person, a deal on one contact, no next step, or a renewal with no deal.';
  function autoNote(r){ return r.a.auto ? ' <span class="badge p-low" title="'+esc(AUTO_TIP)+'">Added by the page</span>' : ''; }
  var TOP = 5, showAll = false;
  function actionLi(r){
    return '<li><span class="n">'+r.rank+'</span><div><div class="do">'+esc(r.a.action)+'</div>'+
      '<div class="small">'+(r.o ? '<a href="#" data-opp="'+esc(r.o.id)+'">'+esc(r.o.name)+'</a>' : '<a href="#" data-acct="'+esc(r.acct.domain)+'">'+esc(r.acct.name||r.acct.domain)+'</a>')+(r.a.reason?' · '+esc(r.a.reason):'')+'</div>'+
      ev(r.a.evidence)+'<div class="why">Why this rank: '+esc(r.parts)+autoNote(r)+'</div></div>'+
      '<span class="p"><span class="badge p-'+r.label.toLowerCase()+'" title="Priority score '+r.score+' of 100">'+r.label+' · '+r.score+'</span></span></li>';
  }
  function renderActions(){
    var list = showAll ? ranked : ranked.slice(0,TOP);
    document.getElementById('actions').innerHTML = ranked.length ? list.map(actionLi).join('') : '<li class="muted" style="display:block">No suggested actions right now.</li>';
    document.getElementById('actions-more').innerHTML = ranked.length>TOP ? '<button class="linkbtn" id="actions-toggle">'+(showAll?'Show top '+TOP:'Show all '+ranked.length)+'</button>' : '';
    var b = document.getElementById('actions-toggle'); if(b) b.onclick = function(){ showAll=!showAll; renderActions(); };
  }
  renderActions();
  document.getElementById('actions-how').innerHTML =
    '<p>Each action gets a priority score out of 100. It is a ranking aid built from the facts below, not a win probability or a forecast. Composite only suggests: you take the action yourself in Outlook, Teams or your contract tool.</p>'+
    '<table><thead><tr><th>Part</th><th>Points</th></tr></thead><tbody>'+
    '<tr><td>What is holding the deal up (up to 40)</td><td>'+Object.keys(TYPES).map(function(k){ return esc(TYPES[k][1])+' '+TYPES[k][0]; }).join('; ')+'</td></tr>'+
    '<tr><td>How close the deal is to a win (up to 25)</td><td>'+OPEN.slice().reverse().map(function(s){ return s+' '+STAGE_PTS[s]; }).join('; ')+'</td></tr>'+
    '<tr><td>Deal value (up to 20)</td><td>In proportion to your largest open deal, 5 at least; 8 when no source states an amount; the low end of a range</td></tr>'+
    '<tr><td>Close date the buyer stated (up to 15)</td><td>Within 14 days or already passed 15; within 30 days 10; within 60 days 5; none stated 0</td></tr>'+
    '<tr><td>A renewal with no deal open</td><td>The customer counts '+CUSTOMER_PTS+' in place of a stage; value is the largest amount signed with them in the window; term end within 30 days or passed 15, within 60 days 10, within 120 days 5</td></tr>'+
    '</tbody></table><p>Where Claude\'s list has no action for something this page flags on a deal or renewal, the page adds one and marks it "Added by the page".</p><p>70 and over is High, 45 to 69 Medium, under 45 Low. Ties go to the larger deal, then the nearer close date, then the action that has waited longest.</p>';

  var closed = opps.filter(function(o){ return /^Closed (won|lost)$/.test(o.stage); });
  var won = closed.filter(function(o){ return o.stage==='Closed won'; });
  var wonKnown = won.filter(function(o){ return o.amount!=null; });
  var wonTotal = wonKnown.reduce(function(s,o){ return s+o.amount; },0);
  var closing = open.filter(function(o){ var d=daysTo(o.closeDate); return d!=null && d<=30; });
  var closingKnown = closing.filter(function(o){ return o.amount!=null; });
  var closingTotal = closingKnown.reduce(function(s,o){ return s+o.amount; },0);
  var passed = closing.filter(function(o){ return daysTo(o.closeDate)<0; }).length;
  var stalledN = open.filter(function(o){ return o.stalled; }).length;
  function plural(n,w){ return n+' '+w+(n===1?'':'s'); }
  function gaps(k,r,n){ var b=[]; if(r) b.push(r+' more as a range'); if(n) b.push(n+' with no amount'); return b.length ? ' · '+b.join(', ') : ''; }
  var bases = {}; known.forEach(function(o){ bases[String(o.amountBasis||'').toLowerCase().trim()] = 1; });
  var mixed = Object.keys(bases).length>1 && Object.keys(bases).some(Boolean);
  var mixedTxt = mixed ? ' · Not all on the same basis; see each deal' : '';
  var kp = [
    [open.length, 'Open deals', stalledN ? stalledN+' stalled' : 'None stalled'],
    [money(total), 'Open value stated in your sources', 'From '+known.length+' of '+plural(open.length,'deal')+gaps(known.length, ranged.length, noAmt)+mixedTxt],
    [closing.length ? (closingKnown.length ? money(closingTotal) : plural(closing.length,'deal')) : 'None', 'Buyer-stated close within 30 days', closing.length ? plural(closing.length,'deal')+(closing.length-closingKnown.length ? ', '+(closing.length-closingKnown.length)+' without a single amount' : '')+(passed ? ' · '+passed+' past the date' : '') : 'No open deal has a close date this near'],
    [won.length ? money(wonTotal) : 'None', 'Won in this window', won.length ? plural(won.length,'deal')+(won.length-wonKnown.length ? ', '+(won.length-wonKnown.length)+' with no amount' : '') : 'No signed contract or order in the window'],
    [ranked.length, 'Suggested actions', ranked.length ? ranked.filter(function(r){ return r.label==='High'; }).length+' high priority' : 'Nothing is waiting on you']
  ];
  var GO = [stalledN?'deals:stalled':'deals:all', 'deals:all', closing.length?'deals:closing':'', won.length?'closed':'', ranked.length>TOP?'actions':''];
  var GO_TIP = {'deals:stalled':'Show the stalled deals','deals:all':'Show the deal list','deals:closing':'Show these deals','closed':'Show closed deals','actions':'Show every suggested action'};
  document.getElementById('kpis').innerHTML = kp.map(function(k,i){ var g=GO[i], tag=g?'button':'div'; return '<'+tag+' class="kpi"'+(g?' type="button" data-go="'+g+'" title="'+GO_TIP[g]+'"':'')+'><div class="v">'+esc(k[0])+'</div><div class="l">'+esc(k[1])+'</div><div class="s">'+esc(k[2])+'</div></'+tag+'>'; }).join('');

  // A deal past Discovery that rests on one person at the buyer.
  function thin(o){ return OPEN.indexOf(o.stage)>=2 && o.contacts.length===1; }
  // Who on a deal was last heard from when. A contact's own lastContact wins; otherwise the account's people list supplies it.
  function personOf(o,c){
    var a=acctBy[o.account], k=String(c.email||c.name||'').toLowerCase(), m=null;
    if(a && k) a.people.forEach(function(p){ if(String(p.email||p.name||'').toLowerCase()===k) m=p; });
    return {last: c.lastContact||(m&&m.lastContact)||null, left: yes(c.left)||!!(m&&yes(m.left))};
  }
  // The people a deal turns on. Quiet = not heard from for QUIET days or more while the deal is open (a default, see stages.md).
  function isKey(c){ return /decision|champion|sponsor|economic/i.test(String(c.role||'')); }
  function quietKey(o){ return OPEN.indexOf(o.stage)<0 ? [] : o.contacts.filter(function(c){ var p=personOf(o,c), d=daysTo(p.last); return isKey(c) && !p.left && d!=null && -d>=QUIET; }); }
  function goneKey(o){ return OPEN.indexOf(o.stage)<0 ? [] : o.contacts.filter(function(c){ return personOf(o,c).left; }); }
  function peopleBadges(o){
    return goneKey(o).map(function(c){ return '<span class="badge overdue" title="A bounce or auto-reply says '+esc(c.name||c.email)+' has gone">'+esc(c.role||c.name||'Contact')+' may have left</span>'; }).join('')+
      quietKey(o).map(function(c){ return '<span class="badge stalled" title="'+esc(c.name||c.email)+' was last heard from '+esc(ago(personOf(o,c).last))+'">'+esc(c.role)+' quiet '+(-daysTo(personOf(o,c).last))+'d</span>'; }).join('');
  }
  function bySize(a,b){ return ((rankAmt(b)||0)-(rankAmt(a)||0)) || String(a.name).localeCompare(String(b.name)); }
  document.getElementById('board').innerHTML = OPEN.map(function(st){
    var cs = open.filter(function(o){ return o.stage===st; }).sort(bySize);
    var sum = cs.reduce(function(s,o){ return s+(o.amount||0); },0);
    var unk = cs.filter(function(o){ return o.amount==null; }).length;
    return '<div class="col"><h3><span>'+st+' · '+cs.length+'</span><span title="'+(unk?'Total of the amounts your sources state; '+unk+' more without a single amount':'')+'">'+(sum?money(sum)+(unk?' + '+unk+' more':''):'')+'</span></h3>'+
      cs.map(function(o){
        var top = (byOpp[o.id]||[])[0], nr = o.risks.length, sc = o.stageEvidence && o.stageEvidence.confidence;
        var badges = (o.stalled?'<span class="badge stalled" title="'+esc(o.stalledReason||'')+'">Stalled</span>':'')+closeBadge(o)+
          (nr?'<span class="badge risk">'+plural(nr,'risk')+'</span>':'')+
          (thin(o)?'<span class="badge thin" title="Only one person at the buyer is on this deal. If they go quiet or leave, the deal stops.">1 contact</span>':'')+
          peopleBadges(o)+
          (sc==='low'?'<span class="badge low" title="The stage rests on weak evidence. Open the deal to see it.">Stage unsure</span>':'');
        return '<div class="card" tabindex="0" data-opp="'+esc(o.id)+'"><div class="t">'+esc(o.name)+'</div>'+
        '<div class="row small"><span class="muted">'+esc(acctName(o.account))+'</span><span class="a">'+amtB(o)+'</span></div>'+
        '<div class="small muted line">'+[o.daysInStage!=null?o.daysInStage+'d in stage':'', ago(o.lastActivity)?'last activity '+ago(o.lastActivity):''].filter(Boolean).join(' · ')+'</div>'+
        (badges?'<div class="badges">'+badges+'</div>':'')+
        (o.nextStep?'<div class="small line">Next: '+esc(o.nextStep)+'</div>':'<div class="small line muted">No next step booked</div>')+
        (top?'<div class="small todo"><span class="badge p-'+top.label.toLowerCase()+'">#'+top.rank+'</span> '+esc(top.a.action)+'</div>':'')+'</div>';
      }).join('') + (cs.length?'':'<div class="muted small" style="padding:4px">None</div>') + '</div>';
  }).join('');

  // Sortable, filterable tables. cols: [label, value used for sorting, cell html, numeric?]
  function table(id, rows, cols, attr, keyOf, textOf, filterId, start, pred){
    var el = document.getElementById(id), sortBy = start[0], dir = start[1], q = '';
    function draw(){
      var list = rows.filter(function(r){ return (!q || textOf(r).toLowerCase().indexOf(q)>=0) && (!pred || pred(r)); });
      list.sort(function(a,b){
        var x=cols[sortBy][1](a), y=cols[sortBy][1](b);
        if(x==null && y==null) return 0; if(x==null) return 1; if(y==null) return -1;
        return (typeof x==='number' && typeof y==='number' ? x-y : String(x).localeCompare(String(y)))*dir;
      });
      el.innerHTML = '<thead><tr>'+cols.map(function(c,i){ return '<th data-sort="'+i+'"'+(c[3]?' class="num"':'')+(i===sortBy?' aria-sort="'+(dir>0?'ascending':'descending')+'"':'')+'>'+esc(c[0])+'</th>'; }).join('')+'</tr></thead><tbody>'+
        (list.length ? list.map(function(r){ return '<tr '+attr+'="'+esc(keyOf(r))+'">'+cols.map(function(c){ return '<td'+(c[3]?' class="num"':'')+'>'+c[2](r)+'</td>'; }).join('')+'</tr>'; }).join('')
          : '<tr><td class="muted" colspan="'+cols.length+'">'+(rows.length?'Nothing matches that filter.':'Nothing to show in this window.')+'</td></tr>')+'</tbody>';
    }
    el.addEventListener('click', function(e){ var th=e.target.closest('th[data-sort]'); if(!th) return; var i=+th.dataset.sort; if(i===sortBy) dir=-dir; else { sortBy=i; dir=1; } draw(); });
    var f = document.getElementById(filterId); if(f) f.addEventListener('input', function(){ q=f.value.trim().toLowerCase(); draw(); });
    draw();
    return draw;
  }
  function stageIdx(o){ var i=OPEN.indexOf(o.stage); return i<0?-1:i; }
  var listed = opps.filter(function(o){ return OPEN.indexOf(o.stage)>=0 || o.badStage; });
  var QUICK = [
    ['all', 'All', function(){ return true; }],
    ['stalled', 'Stalled', function(o){ return o.stalled; }],
    ['closing', 'Closing in 30 days or passed', function(o){ var d=daysTo(o.closeDate); return d!=null && d<=30; }],
    ['moved', 'New stage in 7 days', function(o){ return o.daysInStage!=null && o.daysInStage<=7 && !o.badStage; }],
    ['nonext', 'No next step', function(o){ return !o.nextStep; }],
    ['risk', 'Has a risk', function(o){ return o.risks.length>0; }],
    ['thin', 'One contact', thin],
    ['quiet', 'Key person quiet or gone', function(o){ return quietKey(o).length>0 || goneKey(o).length>0; }],
    ['noamt', 'No amount', function(o){ return rankAmt(o)==null; }]
  ];
  var quick = 'all';
  function quickPred(o){ for(var i=0;i<QUICK.length;i++) if(QUICK[i][0]===quick) return QUICK[i][2](o); return true; }
  function drawQuick(){
    document.getElementById('deal-quick').innerHTML = QUICK.map(function(f){ var n=listed.filter(f[2]).length; return (f[0]==='all'||n) ? '<button type="button" class="fchip" data-quick="'+f[0]+'" aria-pressed="'+(f[0]===quick)+'">'+esc(f[1])+(f[0]==='all'?'':' · '+n)+'</button>' : ''; }).join('');
  }
  var drawDeals = table('deals', listed, [
    ['Deal', function(o){ return o.name; }, function(o){ return '<strong>'+esc(o.name)+'</strong><div class="muted small">'+esc(acctName(o.account))+'</div>'; }],
    ['Stage', stageIdx, function(o){ return esc(o.stage)+(o.stalled?' <span class="badge stalled">Stalled</span>':''); }],
    ['Amount', rankAmt, function(o){ return amtB(o).replace(' <span class="basis">','<br><span class="basis">'); }, true],
    ['Buyer-stated close', function(o){ return daysTo(o.closeDate); }, function(o){ return date(o.closeDate)+(closeBadge(o)?' '+closeBadge(o):''); }],
    ['Last activity', function(o){ var d=daysTo(o.lastActivity); return d==null?null:-d; }, function(o){ return o.lastActivity?date(o.lastActivity)+' <span class="muted small nw">'+ago(o.lastActivity)+'</span>':''; }],
    ['People', function(o){ return o.contacts.length; }, function(o){ return o.contacts.length+(thin(o)?' <span class="badge thin">1 contact</span>':'')+(peopleBadges(o)?'<div class="badges" style="justify-content:flex-end">'+peopleBadges(o)+'</div>':''); }, true],
    ['Next step', function(o){ return o.nextStep||null; }, function(o){ return o.nextStep?esc(o.nextStep):'<span class="muted">None booked</span>'; }],
    ['Top action', function(o){ var t=(byOpp[o.id]||[])[0]; return t?t.rank:null; }, function(o){ var t=(byOpp[o.id]||[])[0]; return t?'<span class="badge p-'+t.label.toLowerCase()+'">#'+t.rank+'</span> '+esc(t.a.action):''; }]
  ], 'data-opp', function(o){ return o.id; },
  function(o){ return [o.name, acctName(o.account), o.account, o.stage, o.nextStep].concat(o.contacts.map(function(c){ return c.name+' '+c.email; })).join(' '); },
  'deal-filter', [1,-1], quickPred);
  drawQuick();
  document.getElementById('deal-quick').addEventListener('click', function(e){ var b=e.target.closest('[data-quick]'); if(!b) return; quick=b.dataset.quick; drawQuick(); drawDeals(); });

  // People at an account: the account's own list, plus anyone named on its deals.
  function peopleOf(a){
    var seen = {}, out = [];
    (a.people||[]).forEach(function(p){ var k=String(p.email||p.name).toLowerCase(); if(!seen[k]){ seen[k]=p; out.push(p); } });
    opps.filter(function(o){ return o.account===a.domain; }).forEach(function(o){
      o.contacts.forEach(function(c){
        var k=String(c.email||c.name).toLowerCase(), p=seen[k];
        if(!p){ p={name:c.name,email:c.email,title:c.title}; seen[k]=p; out.push(p); }
        if(c.role && OPEN.indexOf(o.stage)>=0 && !p.role) p.role=c.role;
        if(!p.title && c.title) p.title=c.title;
      });
    });
    return out;
  }
  // A renewal date is only ever one a signed contract or the customer stated.
  function renewBadge(a){ var d=daysTo(a.renewalDate); if(d==null) return ''; return d<0 ? '<span class="badge overdue">Renewal date passed '+(-d)+'d ago</span>' : (d<=120 ? '<span class="badge soon">Renews in '+d+'d</span>' : ''); }
  function openAt(a){ return open.filter(function(o){ return o.account===a.domain; }); }
  function renewSoon(a){ var d=daysTo(a.renewalDate); return d!=null && d<=120; }
  var AQUICK = [
    ['all', 'All', function(){ return true; }],
    ['open', 'With an open deal', function(a){ return openAt(a).length>0; }],
    ['customer', 'Customers', function(a){ return /^customer$/i.test(String(a.status||'')); }],
    ['renew', 'Renewal in 120 days or passed', renewSoon],
    ['cooling', 'Cooling or cold', function(a){ return /^(cooling|cold)$/i.test(String(a.relationship||'')); }],
    ['nomeet', 'Open deal, no meeting booked', function(a){ return openAt(a).length>0 && !(daysTo(a.nextMeeting)>=0); }]
  ];
  var aquick = 'all';
  function aquickPred(a){ for(var i=0;i<AQUICK.length;i++) if(AQUICK[i][0]===aquick) return AQUICK[i][2](a); return true; }
  function drawAQuick(){ document.getElementById('acct-quick').innerHTML = AQUICK.map(function(f){ var n=accts.filter(f[2]).length; return (f[0]==='all'||n) ? '<button type="button" class="fchip" data-aquick="'+f[0]+'" aria-pressed="'+(f[0]===aquick)+'">'+esc(f[1])+(f[0]==='all'?'':' · '+n)+'</button>' : ''; }).join(''); }
  var drawAccts = table('acct', accts, [
    ['Account', function(a){ return a.name||a.domain; }, function(a){ return '<strong>'+esc(a.name||a.domain)+'</strong><div class="muted small">'+esc(a.domain)+'</div>'; }],
    ['Status', function(a){ return a.status||null; }, function(a){ return esc(a.status||''); }],
    ['Relationship', function(a){ var i=['strong','steady','cooling','cold'].indexOf(a.relationship); return i<0?null:i; }, function(a){ return esc(a.relationship||''); }],
    ['Last activity', function(a){ var d=daysTo(a.lastActivity); return d==null?null:-d; }, function(a){ return a.lastActivity?date(a.lastActivity)+' <span class="muted small nw">'+ago(a.lastActivity)+'</span>':''; }],
    ['Next meeting', function(a){ return daysTo(a.nextMeeting); }, function(a){ return date(a.nextMeeting); }],
    ['Contacts', function(a){ return a.contacts!=null?num(a.contacts):peopleOf(a).length; }, function(a){ return esc(a.contacts!=null?a.contacts:peopleOf(a).length); }, true],
    ['Open deals', function(a){ return openAt(a).length; }, function(a){ return openAt(a).length; }, true],
    ['Open value', function(a){ var v=openAt(a).filter(function(o){ return o.amount!=null; }); return v.length?v.reduce(function(s,o){ return s+o.amount; },0):null; },
      function(a){ var os=openAt(a), v=os.filter(function(o){ return o.amount!=null; }); return (v.length?money(v.reduce(function(s,o){ return s+o.amount; },0)):'')+(os.length>v.length&&v.length?' <span class="muted small" title="'+(os.length-v.length)+' more without a single amount">+'+(os.length-v.length)+'</span>':''); }, true]
  ].concat(accts.some(function(a){ return a.renewalDate; }) ? [['Renewal', function(a){ return daysTo(a.renewalDate); }, function(a){ return date(a.renewalDate)+(renewBadge(a)?' '+renewBadge(a):''); }]] : []),
  'data-acct', function(a){ return a.domain; },
  function(a){ return [a.name, a.domain, a.status, a.relationship, a.summary].concat(peopleOf(a).map(function(p){ return p.name+' '+p.email; })).join(' '); },
  'acct-filter', [3,1], aquickPred);
  drawAQuick();
  document.getElementById('acct-quick').addEventListener('click', function(e){ var b=e.target.closest('[data-aquick]'); if(!b) return; aquick=b.dataset.aquick; drawAQuick(); drawAccts(); });

  // Renewals a contract or the customer states, inside 120 days. Shown under the board so they are not missed
  // when no deal is open for them yet.
  function renewDeal(a){ var os=openAt(a), r=byId[a.renewalOpportunity]; if(r && os.indexOf(r)>=0) return r; return os.filter(function(o){ return /renew/i.test(String(o.name)); })[0] || null; }
  document.getElementById('renewals').innerHTML = renewing.length ? '<div class="panel strip"><h2>Renewals in the next 120 days</h2><ul>'+renewing.map(function(a){ var o=renewDeal(a), n=openAt(a).length;
    return '<li data-acct="'+esc(a.domain)+'"><strong>'+esc(a.name||a.domain)+'</strong> · term ends '+date(a.renewalDate)+' '+renewBadge(a)+' '+
      (o ? '<span class="muted small">Open deal: '+esc(o.name)+' ('+esc(o.stage)+')</span>' : '<span class="badge risk">No renewal deal open</span>'+((byAcct[a.domain]||[])[0]?' <span class="badge p-'+byAcct[a.domain][0].label.toLowerCase()+'" title="'+esc(byAcct[a.domain][0].a.action)+'">Action #'+byAcct[a.domain][0].rank+'</span>':'')+(n?' <span class="muted small">'+plural(n,'other open deal')+'</span>':''))+
      (a.nextMeeting && daysTo(a.nextMeeting)>=0 ? ' <span class="muted small">· next meeting '+date(a.nextMeeting)+'</span>' : ' <span class="muted small">· no meeting booked</span>')+
      ev(a.renewalEvidence)+'</li>'; }).join('')+'</ul><div class="muted small">Only dates a signed contract or the customer states. Composite does not assume a term.</div></div>' : '';

  // Commitments in both directions, across every account. What the seller owes comes first.
  function dueBadge(x){ if(x.due==null) return x.c.due ? esc(x.c.due) : '<span class="muted">No date given</span>'; return date(x.c.due)+' '+(x.due<0 ? '<span class="badge overdue">'+(-x.due)+'d overdue</span>' : (x.due===0 ? '<span class="badge soon">Due today</span>' : (x.due<=7 ? '<span class="badge soon">Due in '+x.due+'d</span>' : ''))); }
  function promText(x){ return esc(x.c.text||'')+(x.c.due||x.due!=null?' <span class="small">· '+(x.due==null?'due '+esc(x.c.due):'due '+dueBadge(x))+'</span>':'')+(x.age!=null?' <span class="muted small">· open '+x.age+'d</span>':''); }
  var promMine = proms.filter(function(x){ return x.mine; }), promTheirs = proms.filter(function(x){ return !x.mine; });
  var promLate = promMine.filter(function(x){ return x.due!=null && x.due<0; }).length;
  document.getElementById('tab-promises').textContent = 'Commitments'+(proms.length?' · '+proms.length:'');
  document.getElementById('prom-sum').textContent = proms.length ? 'You owe '+promMine.length+(promLate?' ('+promLate+' overdue)':'')+'   |   Owed to you '+promTheirs.length+'   |   Promises found in email and meeting notes with nothing later that fulfils them. A due date appears only where one was said.' : '';
  function promRows(list){ return list.map(function(x){ var c=x.c;
    return '<tr '+(x.o?'data-opp="'+esc(x.o.id)+'"':'data-acct="'+esc(x.a.domain)+'"')+'><td>'+esc(c.text||'')+ev(c.evidence)+'</td>'+
      '<td>'+(x.mine?'You':esc(c.owner||''))+'</td><td class="nw">'+dueBadge(x)+'</td><td class="num">'+(x.age!=null?x.age+'d':'')+'</td>'+
      '<td>'+esc(x.a.name||x.a.domain)+(x.o?'<div class="muted small">'+esc(x.o.name)+' · '+esc(x.o.stage)+'</div>':'')+'</td></tr>'; }).join(''); }
  document.getElementById('prom').innerHTML = proms.length ? '<thead><tr><th>Commitment</th><th>Who owes it</th><th>Due</th><th class="num">Open for</th><th>Account and deal</th></tr></thead><tbody>'+
    (promMine.length?'<tr class="grp"><td colspan="5">You owe · '+promMine.length+'</td></tr>'+promRows(promMine):'')+
    (promTheirs.length?'<tr class="grp"><td colspan="5">Owed to you · '+promTheirs.length+'</td></tr>'+promRows(promTheirs):'')+'</tbody>'
    : '<tbody><tr><td class="muted">No open commitments were found in either direction.</td></tr></tbody>';

  // Customer meetings from today on. Without a meetings list, fall back to each account's next meeting.
  document.getElementById('tab-meetings').textContent = 'Meetings'+(meets.length?' · '+meets.length:'');
  document.getElementById('meet').innerHTML = meets.length ? '<thead><tr><th>When</th><th>Meeting</th><th>Deal</th><th>From the buyer</th></tr></thead><tbody>'+
    meets.map(function(x){ var m=x.m, o=x.o, who=arr(m.attendees).map(function(p){ return typeof p==='string' ? {name:p} : p; });
      return '<tr '+(o?'data-opp="'+esc(o.id)+'"':'data-acct="'+esc(x.account)+'"')+'><td class="nw"><strong>'+(x.d===0?'Today':(x.d===1?'Tomorrow':date(m.date)))+'</strong>'+(m.time?' '+esc(m.time):'')+(x.d>1?'<div class="muted small">in '+x.d+'d</div>':'')+'</td>'+
        '<td>'+(m.title?esc(m.title):'<span class="muted">Meeting</span>')+'<div class="muted small">'+esc(acctName(x.account))+'</div></td>'+
        '<td>'+(o?esc(o.name)+'<div class="muted small">'+esc(o.stage)+(amt(o)?' · '+esc(amt(o)):'')+'</div>':'<span class="muted">No open deal</span>')+'</td>'+
        '<td>'+(who.length?who.map(function(p){ return esc(p.name||p.email)+(p.title?', '+esc(p.title):'')+(p.firstMeeting?' <span class="badge soon" title="No earlier meeting or two-way email with this person">New to you</span>':''); }).join('<br>'):'')+'</td></tr>'; }).join('')+'</tbody>'
    : '<tbody><tr><td class="muted">No customer meetings are on your calendar from today on.</td></tr></tbody>';

  var lost = closed.filter(function(o){ return o.stage==='Closed lost'; }), lostKnown = lost.filter(function(o){ return o.amount!=null; });
  document.getElementById('closed-sum').textContent = closed.length ? [
    'Won: '+plural(won.length,'deal')+(wonKnown.length?' · '+money(wonTotal):''),
    'Lost: '+plural(lost.length,'deal')+(lostKnown.length?' · '+money(lostKnown.reduce(function(s,o){ return s+o.amount; },0)):'')].join('   |   ')+'   |   Amounts are those your sources state.'+(function(){ var r={}, ks; lost.forEach(function(o){ if(o.lostReason){ var k=String(o.lostReason); r[k]=(r[k]||0)+1; } }); ks=Object.keys(r); return ks.length ? '   |   Reasons buyers gave: '+ks.map(function(k){ return k+(r[k]>1?' ×'+r[k]:''); }).join('; ') : ''; })() : '';
  document.getElementById('closed').innerHTML = closed.length ? '<thead><tr><th>Deal</th><th>Result</th><th>Date</th><th class="num">Amount</th><th>What happened</th></tr></thead><tbody>'+
    closed.slice().sort(function(a,b){ return String(b.closeDate||b.lastActivity||'').localeCompare(String(a.closeDate||a.lastActivity||'')); }).map(function(o){ var won=o.stage==='Closed won'; return '<tr data-opp="'+esc(o.id)+'"><td><strong>'+esc(o.name)+'</strong><div class="muted small">'+esc(acctName(o.account))+'</div></td><td><span class="badge '+(won?'won':'lost')+'">'+esc(o.stage)+'</span></td><td>'+date(o.closeDate||o.lastActivity)+'</td><td class="num">'+esc(amt(o))+'</td><td class="small">'+(!won&&o.lostReason?'<div><strong>Reason given:</strong> '+esc(o.lostReason)+'</div>'+ev(o.lostEvidence):'')+esc(o.summary||'')+((o.stageEvidence&&o.stageEvidence.quote&&!(!won&&o.lostEvidence))?'<div class="ev"><q>'+esc(o.stageEvidence.quote)+'</q></div>':'')+'</td></tr>'; }).join('')+'</tbody>'
    : '<tbody><tr><td class="muted">No deals closed in this window.</td></tr></tbody>';

  document.getElementById('notes').innerHTML = problems.map(function(n){ return '<div><strong>Check:</strong> '+esc(n)+'</div>'; }).join('')+D.notes.map(function(n){ return '<div>'+esc(n)+'</div>'; }).join('');

  var dlg = document.getElementById('dlg');
  function field(label, val, e){ if(val==null||val==='') return ''; return '<dt>'+esc(label)+'</dt><dd>'+val+ev(e)+'</dd>'; }
  function showOpp(o){
    document.getElementById('dlg-title').textContent = o.name;
    document.getElementById('dlg-sub').innerHTML = (acctBy[o.account] ? '<a href="#" data-acct="'+esc(o.account)+'">'+esc(acctName(o.account))+'</a>' : esc(acctName(o.account)))+' · '+esc(o.stage);
    var h = (o.summary?'<p>'+esc(o.summary)+'</p>':'')+'<dl class="fields">'+
      field('Stage', esc(o.stage)+(o.stalled?' <span class="badge stalled">Stalled</span>':''), o.stageEvidence)+
      (o.stalledReason?field('Why stalled', esc(o.stalledReason)):'')+
      (o.stage==='Closed lost'?field('Reason given', esc(o.lostReason||''), o.lostEvidence):'')+
      field('Amount', amtB(o), o.amountEvidence)+
      field('Buyer-stated close', o.closeDate?date(o.closeDate)+(closeBadge(o)?' '+closeBadge(o):''):'', o.closeEvidence)+
      field('Next step', esc(o.nextStep||''))+
      field('Last activity', o.lastActivity?date(o.lastActivity)+' <span class="muted small nw">'+ago(o.lastActivity)+'</span>':'')+
      field('Days in stage', o.daysInStage!=null?esc(o.daysInStage):'')+'</dl>';
    if((byOpp[o.id]||[]).length) h += '<h2>Suggested actions</h2><ul>'+byOpp[o.id].map(function(r){ return '<li>'+esc(r.a.action)+' <span class="badge p-'+r.label.toLowerCase()+'">#'+r.rank+' · '+r.label+'</span>'+autoNote(r)+(r.a.reason?'<div class="muted small">'+esc(r.a.reason)+'</div>':'')+ev(r.a.evidence)+'</li>'; }).join('')+'</ul>';
    if(o.contacts.length) h += '<h2>People</h2><ul>'+o.contacts.map(function(c){ var p=personOf(o,c), d=daysTo(p.last), isOpen=OPEN.indexOf(o.stage)>=0;
      return '<li>'+esc(c.name||c.email)+(c.title?', '+esc(c.title):'')+' <span class="muted small">'+esc(c.name?c.email:'')+'</span>'+(c.role?' · '+esc(c.role):'')+
        (p.left?' <span class="badge overdue">may have left</span>':'')+
        (p.last?'<div class="muted small">Last heard from '+date(p.last)+' ('+esc(ago(p.last))+')'+(isOpen&&!p.left&&isKey(c)&&d!=null&&-d>=QUIET?' <span class="badge stalled">quiet '+(-d)+'d</span>':'')+'</div>':'')+'</li>'; }).join('')+'</ul>'+
      (thin(o)?'<p class="muted small">Only one person at the buyer is on this deal.</p>':'')+
      (OPEN.indexOf(o.stage)>=3 && !o.contacts.some(function(c){ return /decision|economic/i.test(String(c.role||'')); })?'<p class="muted small">No decision maker has been identified on this deal.</p>':'');
    else if(OPEN.indexOf(o.stage)>=0) h += '<h2>People</h2><p class="muted">No contact is tied to this deal yet.</p>';
    var om = meets.filter(function(x){ return x.o===o; });
    if(om.length) h += '<h2>Meetings coming up</h2><ul>'+om.map(function(x){ return '<li>'+(x.d===0?'Today':(x.d===1?'Tomorrow':date(x.m.date)))+(x.m.time?' '+esc(x.m.time):'')+(x.m.title?' · '+esc(x.m.title):'')+'</li>'; }).join('')+'</ul>';
    var oc = OPEN.indexOf(o.stage)>=0 ? proms.filter(function(x){ return x.a.domain===o.account && (!x.o || x.o===o); }) : [];
    if(oc.length) h += '<h2>Open commitments with '+esc(acctName(o.account))+'</h2><ul>'+oc.map(function(x){ return '<li>'+promText(x)+(x.c.owner?' <span class="muted small">('+esc(x.mine?'you':x.c.owner)+')</span>':'')+ev(x.c.evidence)+'</li>'; }).join('')+'</ul>';
    if(o.risks.length) h += '<h2>Risks</h2><ul>'+o.risks.map(function(r){ return '<li>'+esc(r.text||r.quote)+(r.source||r.quote?ev(r):'')+'</li>'; }).join('')+'</ul>';
    if(o.timeline.length) h += '<h2>Timeline</h2><ul class="tl">'+o.timeline.map(function(t){ return '<li><span>'+date(t.date)+'</span><span class="muted">'+esc(t.source)+'</span><span>'+esc(t.text)+link(t.url).replace(' · ',' ')+'</span></li>'; }).join('')+'</ul>';
    h += '<p><button type="button" class="btn" data-text-opp="'+esc(o.id)+'">This deal as text</button></p>';
    document.getElementById('dlg-body').innerHTML = h; dlg.showModal();
  }
  // Plain-text updates. Composite sends nothing: the seller copies the text and pastes it where they want.
  function plainDate(d){ var x=pd(d); return x ? x.toLocaleDateString(undefined,{month:'short',day:'numeric',year:'numeric'}) : String(d||''); }
  function dealText(o, full){
    var d = daysTo(o.closeDate), bits = [amt(o) ? amt(o)+(basis(o)?' '+basis(o):'') : 'no amount stated'];
    if(o.closeDate) bits.push('buyer-stated close '+plainDate(o.closeDate)+(d!=null&&d<0&&OPEN.indexOf(o.stage)>=0?' (passed)':''));
    if(o.stalled) bits.push('stalled'+(o.stalledReason?': '+o.stalledReason:''));
    var L = ['- '+o.name+(full?' ('+o.stage+')':'')+': '+bits.join('; ')];
    if(full && o.summary) L.push('  '+o.summary);
    if(OPEN.indexOf(o.stage)>=0) L.push('  Next: '+(o.nextStep||'none booked'));
    o.risks.forEach(function(r){ L.push('  Risk: '+(r.text||r.quote)); });
    goneKey(o).forEach(function(c){ L.push('  People: '+(c.name||c.email)+(c.role?' ('+c.role+')':'')+' may have left'); });
    quietKey(o).forEach(function(c){ L.push('  People: '+(c.name||c.email)+' ('+c.role+') not heard from for '+(-daysTo(personOf(o,c).last))+' days'); });
    proms.filter(function(x){ return x.mine && x.o===o; }).forEach(function(x){ L.push('  I owe: '+x.c.text+(x.due!=null?' (due '+plainDate(x.c.due)+(x.due<0?', overdue':'')+')':'')); });
    var t = (byOpp[o.id]||[])[0]; if(t) L.push('  To do: '+t.a.action);
    if(full && o.contacts.length) L.push('  People: '+o.contacts.map(function(c){ return (c.name||c.email)+(c.role?' ('+c.role+')':''); }).join(', '));
    return L.join('\n');
  }
  function pipelineText(){
    var L = ['Pipeline update'+(D.seller&&D.seller.name?' from '+D.seller.name:'')+', '+plainDate(today.getFullYear()+'-'+('0'+(today.getMonth()+1)).slice(-2)+'-'+('0'+today.getDate()).slice(-2)), ''];
    L.push('Open: '+plural(open.length,'deal')+', '+money(total)+' stated in '+known.length+' of them'+(ranged.length?', '+ranged.length+' more as a range':'')+(noAmt?', '+noAmt+' with no amount':'')+(mixed?' (amounts are not all on the same basis)':'')+'.');
    if(closing.length) L.push('Buyer-stated close within 30 days: '+plural(closing.length,'deal')+(closingKnown.length?', '+money(closingTotal):'')+(passed?', '+passed+' past the date':'')+'.');
    if(won.length) L.push('Won in the window: '+plural(won.length,'deal')+(wonKnown.length?', '+money(wonTotal):'')+'.');
    OPEN.slice().reverse().forEach(function(st){ var cs=open.filter(function(o){ return o.stage===st; }).sort(bySize); if(!cs.length) return; L.push('', st.toUpperCase()); cs.forEach(function(o){ L.push(dealText(o)); }); });
    if(renewing.length){ L.push('', 'RENEWALS IN THE NEXT 120 DAYS'); renewing.forEach(function(a){ var o=renewDeal(a); L.push('- '+(a.name||a.domain)+': term ends '+plainDate(a.renewalDate)+(daysTo(a.renewalDate)<0?' (passed)':'')+'; '+(o?'open deal: '+o.name+' ('+o.stage+')':'no renewal deal open')); }); }
    L.push('', 'Amounts and close dates are the ones stated in email, proposals and contracts. Nothing here is a forecast.');
    return L.join('\n');
  }
  function showText(title, text){
    document.getElementById('dlg-title').textContent = title;
    document.getElementById('dlg-sub').textContent = 'Copy this and paste it where you need it. Composite does not send anything.';
    document.getElementById('dlg-body').innerHTML = '<textarea class="copybox" id="copybox" readonly></textarea><p><button type="button" class="btn" id="copy-btn">Copy</button> <span class="muted small" id="copy-msg"></span></p>';
    var box = document.getElementById('copybox'); box.value = text;
    document.getElementById('copy-btn').onclick = function(){
      var msg = document.getElementById('copy-msg'); box.focus(); box.select();
      function done(okay){ msg.textContent = okay ? 'Copied.' : 'The text is selected. Press Ctrl+C or Cmd+C to copy it.'; }
      try{ if(navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(text).then(function(){ done(true); }, function(){ done(false); }); else done(document.execCommand && document.execCommand('copy')); }catch(e){ done(false); }
    };
    if(!dlg.open) dlg.showModal();
  }
  document.getElementById('update-btn').onclick = function(){ showText('Pipeline update', pipelineText()); };
  function showAcct(a){
    document.getElementById('dlg-title').textContent = a.name||a.domain;
    document.getElementById('dlg-sub').textContent = a.domain;
    var mine = opps.filter(function(o){ return o.account===a.domain; });
    var h = (a.summary?'<p>'+esc(a.summary)+'</p>':'')+'<dl class="fields">'+
      field('Status', esc(a.status||''))+field('Relationship', esc(a.relationship||''))+
      field('Last activity', date(a.lastActivity))+field('Next meeting', date(a.nextMeeting))+
      field('First contact', date(a.firstContact))+
      field('Renewal', a.renewalDate?date(a.renewalDate)+(renewBadge(a)?' '+renewBadge(a):''):'', a.renewalEvidence)+'</dl>';
    if((byAcct[a.domain]||[]).length) h += '<h2>Suggested actions</h2><ul>'+byAcct[a.domain].map(function(r){ return '<li>'+esc(r.a.action)+' <span class="badge p-'+r.label.toLowerCase()+'">#'+r.rank+' · '+r.label+'</span>'+autoNote(r)+(r.a.reason?'<div class="muted small">'+esc(r.a.reason)+'</div>':'')+ev(r.a.evidence)+'</li>'; }).join('')+'</ul>';
    var ppl = peopleOf(a);
    if(ppl.length) h += '<h2>People</h2><ul class="people">'+ppl.map(function(p){
      return '<li><strong>'+esc(p.name||p.email)+'</strong>'+(p.title?', '+esc(p.title):'')+(p.role?' <span class="badge p-medium">'+esc(p.role)+'</span>':'')+(p.alsoSeen?' <span class="badge p-low" title="Copied on mail or invites, no two-way contact yet">also seen</span>':'')+(p.left?' <span class="badge overdue">may have left</span>':'')+
        '<div class="muted small">'+[p.email, p.phone, p.lastContact?'last contact '+date(p.lastContact)+' ('+ago(p.lastContact)+')':''].filter(Boolean).map(esc).join(' · ')+'</div></li>'; }).join('')+'</ul>';
    var ac = proms.filter(function(x){ return x.a===a; });
    if(ac.length) h += '<h2>Open commitments</h2><ul>'+ac.map(function(x){ return '<li>'+promText(x)+(x.c.owner?' <span class="muted small">('+esc(x.mine?'you':x.c.owner)+')</span>':'')+ev(x.c.evidence)+'</li>'; }).join('')+'</ul>';
    if(mine.length) h += '<h2>Opportunities</h2><ul>'+mine.map(function(o){ return '<li><a href="#" data-opp="'+esc(o.id)+'">'+esc(o.name)+'</a> · '+esc(o.stage)+(amt(o)?' · '+esc(amt(o)):'')+'</li>'; }).join('')+'</ul>';
    document.getElementById('dlg-body').innerHTML = h; dlg.showModal();
  }
  document.getElementById('dlg-close').onclick = function(){ dlg.close(); };
  document.addEventListener('click', function(e){
    if(e.target.closest('a.src')) return;
    var g = e.target.closest('[data-go]'); if(g){ go(g.dataset.go); return; }
    var tx = e.target.closest('[data-text-opp]'); if(tx && byId[tx.dataset.textOpp]){ showText(byId[tx.dataset.textOpp].name, dealText(byId[tx.dataset.textOpp], true)); return; }
    var t = e.target.closest('[data-opp],[data-acct]'); if(!t) return;
    e.preventDefault();
    if(t.dataset.opp && byId[t.dataset.opp]){ if(dlg.open) dlg.close(); showOpp(byId[t.dataset.opp]); }
    else if(t.dataset.acct && acctBy[t.dataset.acct]){ if(dlg.open) dlg.close(); showAcct(acctBy[t.dataset.acct]); }
  });
  document.addEventListener('keydown', function(e){ if(e.key==='Enter' && e.target.classList && e.target.classList.contains('card')) e.target.click(); });

  function setView(view){
    document.querySelectorAll('.tab').forEach(function(x){ x.setAttribute('aria-selected', x.dataset.view===view?'true':'false'); });
    ['board','deals','meetings','promises','accounts','closed'].forEach(function(v){ document.getElementById('view-'+v).hidden = (v!==view); });
  }
  // A summary tile opens the list behind its number.
  function go(where){
    if(where==='actions'){ showAll=true; renderActions(); document.getElementById('actions-title').scrollIntoView({block:'start'}); return; }
    var p = where.split(':'); setView(p[0]);
    if(p[0]==='deals'){ quick=p[1]||'all'; var f=document.getElementById('deal-filter'); f.value=''; f.dispatchEvent(new Event('input')); drawQuick(); drawDeals(); }
    document.querySelector('.tabs').scrollIntoView({block:'start'});
  }
  document.querySelectorAll('.tab').forEach(function(b){ b.onclick = function(){ setView(b.dataset.view); }; });
  }catch(e){ fail('Part of this dashboard could not be drawn.', e); }
})();
</script>
</body>
</html>
```
