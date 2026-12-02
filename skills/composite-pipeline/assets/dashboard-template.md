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
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin:14px 0 18px}
.kpi{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:12px 14px;box-shadow:var(--shadow)}
.kpi .v{font-size:24px;font-weight:650;font-variant-numeric:tabular-nums}
.kpi .l{color:var(--muted);font-size:12px}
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
@media (max-width:600px){.fields{grid-template-columns:1fr}.tl li{grid-template-columns:1fr}.act li{grid-template-columns:22px 1fr}.act .p{grid-column:2}}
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
      "stage": "Proposal", "amount": 48000, "amountText": null,
      "amountEvidence": {"source": "SharePoint", "item": "Northwind_Proposal_v3.docx", "date": "2026-11-18", "quote": "Annual subscription: $48,000", "confidence": "medium"},
      "stageEvidence": {"source": "Outlook email", "item": "RE: Proposal for pilot", "date": "2026-11-18", "quote": "Attached is the updated proposal we discussed.", "confidence": "high"},
      "closeDate": "2027-01-31", "closeEvidence": {"source": "Outlook email", "item": "RE: Timeline", "date": "2026-11-10", "quote": "we'd like to be live by end of January", "confidence": "medium"},
      "nextStep": "Pricing review call, Dec 3", "lastActivity": "2026-11-26", "daysInStage": 12, "stalled": false,
      "contacts": [{"name": "Dana Ruiz", "email": "dana@northwind.example", "role": "Champion"}, {"name": "Sam Ito", "email": "sam@northwind.example", "role": "Decision maker"}],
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
      "id": "o3", "name": "Fabrikam: Team licenses", "account": "fabrikam.example",
      "stage": "Discovery", "amount": null,
      "stageEvidence": {"source": "Outlook calendar", "item": "Intro call", "date": "2026-11-21", "quote": "Intro call: Fabrikam x YourCo", "confidence": "high"},
      "nextStep": "Follow-up demo not yet scheduled", "lastActivity": "2026-11-21", "daysInStage": 9, "stalled": false,
      "contacts": [{"name": "Ari Cole", "email": "ari@fabrikam.example", "role": "Evaluator"}], "risks": [], "summary": "First call held; demo requested.", "timeline": []
    }
  ],
  "accounts": [
    {"domain": "northwind.example", "name": "Northwind", "status": "prospect", "relationship": "strong", "lastActivity": "2026-11-26", "nextMeeting": "2026-12-03", "contacts": 4, "openDeals": 1, "openAmount": 48000, "summary": "Active pilot proposal; responsive champion."},
    {"domain": "contoso.example", "name": "Contoso", "status": "customer", "relationship": "cooling", "lastActivity": "2026-11-12", "nextMeeting": null, "contacts": 3, "openDeals": 1, "openAmount": null, "summary": "Expansion stuck on redlines."},
    {"domain": "fabrikam.example", "name": "Fabrikam", "status": "prospect", "relationship": "steady", "lastActivity": "2026-11-21", "nextMeeting": null, "contacts": 1, "openDeals": 1, "openAmount": null, "summary": "New conversation after an intro call."}
  ],
  "actions": [
    {"opportunity": "o3", "type": "no_next_step", "action": "Propose demo times to Ari Cole", "reason": "Demo requested on the Nov 21 intro call, nothing scheduled", "since": "2026-11-21",
     "evidence": {"source": "Outlook calendar", "item": "Intro call", "date": "2026-11-21", "quote": "Intro call: Fabrikam x YourCo", "confidence": "medium"}},
    {"opportunity": "o2", "type": "reply_owed", "action": "Reply to Lee Park's MSA redlines", "reason": "Legal returned the MSA on Nov 12 and you have not replied for 18 days", "since": "2026-11-12",
     "evidence": {"source": "Outlook email", "item": "MSA redlines", "date": "2026-11-12", "quote": "Legal has returned the MSA with comments.", "confidence": "high"}},
    {"opportunity": "o1", "type": "risk", "action": "Ask Dana Ruiz what the other vendor's trial is being judged on", "reason": "A competitor's trial was mentioned on Nov 20", "since": "2026-11-20",
     "evidence": {"source": "Teams", "item": "Northwind deal chat", "date": "2026-11-20", "quote": "We're also looking at another vendor's trial.", "confidence": "low"}},
    {"opportunity": "o1", "type": "meeting_prep", "action": "Prepare for the Dec 3 pricing review with Sam Ito", "reason": "Pricing review with the decision maker is in 3 days", "since": "2026-11-26",
     "evidence": {"source": "Outlook calendar", "item": "Pricing review", "date": "2026-12-03", "confidence": "high"}}
  ],
  "notes": ["Accounts shown: 3 of 3 with two-way contact in the window.", "Corrections you give in chat apply to this conversation only; Composite stores nothing."]
}
</script>

<div class="wrap">
  <header>
    <div>
      <h1>Pipeline</h1>
      <div class="muted small" id="meta"></div>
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
    <button class="tab" role="tab" aria-selected="false" data-view="accounts">Accounts</button>
    <button class="tab" role="tab" aria-selected="false" data-view="closed">Closed</button>
  </nav>

  <section id="view-board"><div class="board" id="board"></div></section>
  <section id="view-accounts" hidden><div class="panel table-scroll"><table id="acct"></table></div></section>
  <section id="view-closed" hidden><div class="panel table-scroll"><table id="closed"></table></div></section>

  <section class="notes muted small" id="notes"></section>
</div>

<dialog id="dlg" aria-labelledby="dlg-title">
  <div class="dlg-h"><div><h2 id="dlg-title"></h2><div class="muted small" id="dlg-sub"></div></div><button class="close" id="dlg-close">Close</button></div>
  <div class="dlg-b" id="dlg-body"></div>
</dialog>

<script>
(function(){
  var D = JSON.parse(document.getElementById('COMPOSITE_DATA').textContent);
  var OPEN = ['Conversation','Discovery','Evaluation','Proposal','Negotiation'];
  var opps = D.opportunities || [], accts = D.accounts || [];
  var byId = {}; opps.forEach(function(o){ byId[o.id]=o; });
  var acctBy = {}; accts.forEach(function(a){ acctBy[a.domain]=a; });

  function esc(s){ return String(s==null?'':s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];}); }
  function money(n){ if(n==null) return ''; try{ return new Intl.NumberFormat(undefined,{style:'currency',currency:D.currency||'USD',maximumFractionDigits:0}).format(n);}catch(e){ return String(n);} }
  function amt(o){ return o.amount!=null ? money(o.amount) : (o.amountText || ''); }
  function date(d){ if(!d) return ''; var x=new Date(d+(d.length===10?'T00:00:00':'')); return isNaN(x)?esc(d):x.toLocaleDateString(undefined,{month:'short',day:'numeric'}); }
  function acctName(dom){ return (acctBy[dom]&&acctBy[dom].name) || dom || ''; }
  function conf(c){ return c ? '<span class="badge '+esc(c)+'">'+esc(c)+'</span>' : ''; }
  function ev(e){ if(!e) return ''; return '<div class="ev">'+esc(e.source)+(e.item?' · '+esc(e.item):'')+(e.date?' · '+date(e.date):'')+(e.quote?' · <q>'+esc(e.quote)+'</q>':'')+' '+conf(e.confidence)+'</div>'; }

  var gen = D.generatedAt ? new Date(D.generatedAt) : null;
  document.getElementById('meta').textContent = [D.seller&&D.seller.name, D.window, gen&&!isNaN(gen)?'Built '+gen.toLocaleString(undefined,{dateStyle:'medium',timeStyle:'short'}):''].filter(Boolean).join(' · ');
  document.getElementById('sources').innerHTML = (D.sources||[]).map(function(s){
    var label = s.status==='ok'?'':(s.status==='missing'?' (not connected)':' (couldn\'t read)');
    return '<span class="chip" title="'+esc(s.note||'')+'"><span class="dot '+esc(s.status)+'"></span>'+esc(s.name)+label+'</span>';
  }).join('');

  var open = opps.filter(function(o){ return OPEN.indexOf(o.stage)>=0; });
  var known = open.filter(function(o){ return o.amount!=null; });
  var total = known.reduce(function(s,o){ return s+o.amount; },0);
  // Suggested actions. The order is computed here, from the rule in references/actions.md,
  // so it comes out the same on every run. Keep the two in step.
  var TYPES = {
    reply_owed:             [40, 'Buyer is waiting on your reply'],
    commitment_due:         [36, 'You promised this and it is still open'],
    signature_pending:      [34, 'Contract is out and not signed'],
    risk:                   [30, 'A risk to the deal needs an answer'],
    buyer_silent:           [25, 'Buyer has gone quiet'],
    no_next_step:           [20, 'No next step is booked'],
    missing_decision_maker: [15, 'No decision maker is involved yet'],
    meeting_prep:           [10, 'A meeting is coming up']
  };
  var STAGE_PTS = {Negotiation:25, Proposal:20, Evaluation:14, Discovery:8, Conversation:4};
  function rankAmt(o){ return o.amount!=null ? o.amount : (o.amountLow!=null ? o.amountLow : null); }
  var maxAmt = open.reduce(function(m,o){ var v=rankAmt(o); return v!=null && v>m ? v : m; },0);
  var now = gen && !isNaN(gen) ? gen : new Date();
  function daysTo(d){ if(!d) return null; var x=new Date(d+(d.length===10?'T00:00:00':'')); return isNaN(x)?null:Math.ceil((x-now)/864e5); }
  function scoreAction(a){
    var o = byId[a.opportunity], t = TYPES[a.type] || [15, 'Other'];
    var v = rankAmt(o), valPts = (v!=null && maxAmt>0) ? Math.max(5, Math.round(20*v/maxAmt)) : 8;
    var d = daysTo(o.closeDate), timePts = d==null ? 0 : (d<=14 ? 15 : (d<=30 ? 10 : (d<=60 ? 5 : 0)));
    var timeTxt = d==null ? 'no close date' : (d<0 ? 'close date passed' : 'closes in '+d+' days');
    var s = t[0] + (STAGE_PTS[o.stage]||0) + valPts + timePts;
    return {a:a, o:o, score:s, label: s>=70?'High':(s>=45?'Medium':'Low'), v:v, d:d,
      parts: t[1]+' ('+t[0]+') · '+o.stage+' ('+(STAGE_PTS[o.stage]||0)+') · '+(amt(o)||'no amount')+' ('+valPts+') · '+timeTxt+' ('+timePts+')'};
  }
  var ranked = (D.actions||[]).filter(function(a){ var o=byId[a.opportunity]; return o && OPEN.indexOf(o.stage)>=0; }).map(scoreAction);
  ranked.sort(function(x,y){
    return (y.score-x.score) || ((y.v||0)-(x.v||0)) || ((x.d==null?1e9:x.d)-(y.d==null?1e9:y.d)) ||
      String(x.a.since||'9999').localeCompare(String(y.a.since||'9999'));
  });
  var byOpp = {}; ranked.forEach(function(r,i){ r.rank=i+1; (byOpp[r.a.opportunity]=byOpp[r.a.opportunity]||[]).push(r); });
  var TOP = 5, showAll = false;
  function actionLi(r){
    return '<li><span class="n">'+r.rank+'</span><div><div class="do">'+esc(r.a.action)+'</div>'+
      '<div class="small"><a href="#" data-opp="'+esc(r.o.id)+'">'+esc(r.o.name)+'</a>'+(r.a.reason?' · '+esc(r.a.reason):'')+'</div>'+
      ev(r.a.evidence)+'<div class="why">Why this rank: '+esc(r.parts)+'</div></div>'+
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
    '</tbody></table><p>70 and over is High, 45 to 69 Medium, under 45 Low. Ties go to the larger deal, then the nearer close date, then the action that has waited longest.</p>';

  var kp = [
    [open.length, 'Open deals'],
    [money(total), 'Known open value'+(open.length-known.length? ' · '+(open.length-known.length)+' without an amount':'')],
    [ranked.length, 'Suggested actions'],
    [accts.length, 'Active accounts']
  ];
  document.getElementById('kpis').innerHTML = kp.map(function(k){ return '<div class="kpi"><div class="v">'+esc(k[0])+'</div><div class="l">'+esc(k[1])+'</div></div>'; }).join('');

  document.getElementById('board').innerHTML = OPEN.map(function(st){
    var cs = open.filter(function(o){ return o.stage===st; });
    var sum = cs.reduce(function(s,o){ return s+(o.amount||0); },0);
    return '<div class="col"><h3><span>'+st+' · '+cs.length+'</span><span>'+(sum?money(sum):'')+'</span></h3>'+
      cs.map(function(o){
        return '<div class="card" tabindex="0" data-opp="'+esc(o.id)+'"><div class="t">'+esc(o.name)+'</div>'+
        '<div class="row small"><span class="muted">'+esc(acctName(o.account))+'</span><span class="a">'+esc(amt(o))+'</span></div>'+
        '<div class="row small" style="margin-top:6px"><span class="muted">'+(o.daysInStage!=null?o.daysInStage+'d in stage':'')+'</span>'+(o.stalled?'<span class="badge stalled">Stalled</span>':'')+'</div>'+
        (o.nextStep?'<div class="small" style="margin-top:6px">Next: '+esc(o.nextStep)+'</div>':'')+'</div>';
      }).join('') + (cs.length?'':'<div class="muted small" style="padding:4px">None</div>') + '</div>';
  }).join('');

  document.getElementById('acct').innerHTML = '<thead><tr><th>Account</th><th>Status</th><th>Relationship</th><th>Last activity</th><th>Next meeting</th><th class="num">Contacts</th><th class="num">Open deals</th><th class="num">Open value</th></tr></thead><tbody>'+
    accts.map(function(a){ return '<tr data-acct="'+esc(a.domain)+'"><td><strong>'+esc(a.name)+'</strong><div class="muted small">'+esc(a.domain)+'</div></td><td>'+esc(a.status||'')+'</td><td>'+esc(a.relationship||'')+'</td><td>'+date(a.lastActivity)+'</td><td>'+date(a.nextMeeting)+'</td><td class="num">'+esc(a.contacts==null?'':a.contacts)+'</td><td class="num">'+esc(a.openDeals==null?'':a.openDeals)+'</td><td class="num">'+money(a.openAmount)+'</td></tr>'; }).join('')+'</tbody>';

  var closed = opps.filter(function(o){ return OPEN.indexOf(o.stage)<0; });
  document.getElementById('closed').innerHTML = closed.length ? '<thead><tr><th>Deal</th><th>Result</th><th>Date</th><th class="num">Amount</th></tr></thead><tbody>'+
    closed.map(function(o){ var won=/won/i.test(o.stage); return '<tr data-opp="'+esc(o.id)+'"><td><strong>'+esc(o.name)+'</strong></td><td><span class="badge '+(won?'won':'lost')+'">'+esc(o.stage)+'</span></td><td>'+date(o.closeDate||o.lastActivity)+'</td><td class="num">'+esc(amt(o))+'</td></tr>'; }).join('')+'</tbody>'
    : '<tbody><tr><td class="muted">No deals closed in this window.</td></tr></tbody>';

  document.getElementById('notes').innerHTML = (D.notes||[]).map(function(n){ return '<div>'+esc(n)+'</div>'; }).join('');

  var dlg = document.getElementById('dlg');
  function field(label, val, e){ if(val==null||val==='') return ''; return '<dt>'+esc(label)+'</dt><dd>'+val+ev(e)+'</dd>'; }
  function showOpp(o){
    document.getElementById('dlg-title').textContent = o.name;
    document.getElementById('dlg-sub').textContent = acctName(o.account)+' · '+o.stage;
    var h = (o.summary?'<p>'+esc(o.summary)+'</p>':'')+'<dl class="fields">'+
      field('Stage', esc(o.stage)+(o.stalled?' <span class="badge stalled">Stalled</span>':''), o.stageEvidence)+
      (o.stalledReason?field('Why stalled', esc(o.stalledReason)):'')+
      field('Amount', esc(amt(o)), o.amountEvidence)+
      field('Expected close', o.closeDate?date(o.closeDate):'', o.closeEvidence)+
      field('Next step', esc(o.nextStep||''))+
      field('Last activity', date(o.lastActivity))+
      field('Days in stage', o.daysInStage!=null?esc(o.daysInStage):'')+'</dl>';
    if((byOpp[o.id]||[]).length) h += '<h2>Suggested actions</h2><ul>'+byOpp[o.id].map(function(r){ return '<li>'+esc(r.a.action)+' <span class="badge p-'+r.label.toLowerCase()+'">#'+r.rank+' · '+r.label+'</span>'+(r.a.reason?'<div class="muted small">'+esc(r.a.reason)+'</div>':'')+ev(r.a.evidence)+'</li>'; }).join('')+'</ul>';
    if((o.contacts||[]).length) h += '<h2>People</h2><ul>'+o.contacts.map(function(c){ return '<li>'+esc(c.name)+' <span class="muted small">'+esc(c.email)+'</span>'+(c.role?' · '+esc(c.role):'')+'</li>'; }).join('')+'</ul>';
    if((o.risks||[]).length) h += '<h2>Risks</h2><ul>'+o.risks.map(function(r){ return '<li>'+esc(r.text)+ev(r)+'</li>'; }).join('')+'</ul>';
    if((o.timeline||[]).length) h += '<h2>Timeline</h2><ul class="tl">'+o.timeline.map(function(t){ return '<li><span>'+date(t.date)+'</span><span class="muted">'+esc(t.source)+'</span><span>'+esc(t.text)+'</span></li>'; }).join('')+'</ul>';
    document.getElementById('dlg-body').innerHTML = h; dlg.showModal();
  }
  function showAcct(a){
    document.getElementById('dlg-title').textContent = a.name;
    document.getElementById('dlg-sub').textContent = a.domain;
    var mine = opps.filter(function(o){ return o.account===a.domain; });
    var h = (a.summary?'<p>'+esc(a.summary)+'</p>':'')+'<dl class="fields">'+
      field('Status', esc(a.status||''))+field('Relationship', esc(a.relationship||''))+
      field('Last activity', date(a.lastActivity))+field('Next meeting', date(a.nextMeeting))+
      field('Contacts', a.contacts!=null?esc(a.contacts):'')+'</dl>';
    if(mine.length) h += '<h2>Opportunities</h2><ul>'+mine.map(function(o){ return '<li><a href="#" data-opp="'+esc(o.id)+'">'+esc(o.name)+'</a> · '+esc(o.stage)+(amt(o)?' · '+esc(amt(o)):'')+'</li>'; }).join('')+'</ul>';
    document.getElementById('dlg-body').innerHTML = h; dlg.showModal();
  }
  document.getElementById('dlg-close').onclick = function(){ dlg.close(); };
  document.addEventListener('click', function(e){
    var t = e.target.closest('[data-opp],[data-acct]'); if(!t) return;
    e.preventDefault();
    if(t.dataset.opp && byId[t.dataset.opp]){ if(dlg.open) dlg.close(); showOpp(byId[t.dataset.opp]); }
    else if(t.dataset.acct && acctBy[t.dataset.acct]) showAcct(acctBy[t.dataset.acct]);
  });
  document.addEventListener('keydown', function(e){ if(e.key==='Enter' && e.target.classList && e.target.classList.contains('card')) e.target.click(); });

  document.querySelectorAll('.tab').forEach(function(b){
    b.onclick = function(){
      document.querySelectorAll('.tab').forEach(function(x){ x.setAttribute('aria-selected', x===b?'true':'false'); });
      ['board','accounts','closed'].forEach(function(v){ document.getElementById('view-'+v).hidden = (v!==b.dataset.view); });
    };
  });
})();
</script>
</body>
</html>
```
