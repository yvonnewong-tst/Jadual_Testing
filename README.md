<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Jadual Kaunter</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;600;700&display=swap">
<style>
:root{--bg:#f3f5f4;--sf:#fff;--ink:#17262b;--mu:#5c6c71;--ln:#d6dcdb;--ac:#0f6b74;--wn:#b3261e;--wb:#fde8e6;color-scheme:light;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121b1d;--sf:#1b282b;--ink:#e6eeee;--mu:#9fb1b4;--ln:#2e3f43;--ac:#52c1cc;--wn:#ff8a80;--wb:#3b1f1d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121b1d;--sf:#1b282b;--ink:#e6eeee;--mu:#9fb1b4;--ln:#2e3f43;--ac:#52c1cc;--wn:#ff8a80;--wb:#3b1f1d;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 14px/1.4 Figtree,system-ui,-apple-system,"Segoe UI",sans-serif;padding:16px 20px 32px}
h1{font-size:22px;margin:0 0 12px}
h2{font-size:16px;margin:0 0 8px}
.c{background:var(--sf);border:1px solid var(--ln);border-radius:10px;padding:14px;margin-bottom:14px}
button,input,select{font:inherit;color:var(--ink)}
button{background:var(--sf);border:1px solid var(--ln);border-radius:8px;padding:6px 11px;cursor:pointer;font-weight:600}
button:hover{border-color:var(--ac)}
button.p{background:var(--ac);border-color:var(--ac);color:var(--bg)}
button.x{padding:1px 7px;color:var(--mu);font-weight:400}
input,select{background:var(--sf);border:1px solid var(--ln);border-radius:7px;padding:5px 7px;min-width:0}
:focus-visible{outline:2px solid var(--ac);outline-offset:2px}
.f{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.f label{display:flex;gap:6px;align-items:center}
.mu{color:var(--mu);font-size:13px}
[hidden]{display:none!important}
.gt{font-weight:700;text-align:center;font-size:15px;margin:0 0 8px;text-transform:uppercase}
#g{background:#fff;color:#000;font-size:calc(12px*var(--z,1))}
#g th,#g td{font-size:inherit}
#g th,#g td{border:1px solid #222;padding:3px 4px;text-align:center;vertical-align:middle}
#g th{background:var(--hd,#d9d9d9);color:var(--hdt,#000);text-transform:uppercase;font-weight:700}
#g td.dy{font-weight:700}
.sh{max-height:78vh;overflow:auto}
#g th{position:sticky;top:0;z-index:2}
#g .c1,#g .c2,#g .c3{position:sticky;z-index:1}
#g th.c1,#g th.c2,#g th.c3{z-index:4}
#g .c1{left:0;min-width:5.3em;width:5.3em}
#g .c2{left:5.3em;min-width:4.3em;width:4.3em}
#g .c3{left:9.6em;min-width:10.6em}
#g tr.da td{background:var(--za,#fff)}
#g tr.db td{background:var(--zb,#eeeeee)}
#g tr.dstart td{border-top:3px solid #111}
#g td.hl{font-weight:700;font-size:15px;letter-spacing:.06em}
#g td.lv{color:#000;font-weight:400;min-width:110px}
#g td.tm{white-space:nowrap}
#g .nm{display:flex;justify-content:center;align-items:center;gap:3px;text-transform:uppercase;font-weight:600}
#g .nm:not(:last-child)::after{content:"/"}
#g select{border:0;background:transparent;color:#000;-webkit-appearance:none;appearance:none;text-align:center;text-align-last:center;padding:1px;margin:0;min-width:0;width:auto;max-width:100%;font:inherit;font-weight:600;display:inline-block;text-transform:uppercase;field-sizing:content;opacity:1}
#g select.emp,#g select.dup{background:#fde8e6;outline:1px solid #b3261e}
#g select{min-width:2.2em;cursor:pointer}
#g select:hover:not(:disabled){outline:1px dashed #888}
.pl{display:none;padding:0 6px;margin-left:2px}
#g td:hover .pl{display:inline-block}
@media (hover:none){.pl{display:inline-block}}
.full{position:fixed;inset:0;z-index:100;margin:0;border-radius:0;overflow:auto;background:var(--bg);padding:10px 12px;padding-top:calc(10px + env(safe-area-inset-top,0px))}
.full .sh{max-height:calc(100vh - 150px)}
body.fso{overflow:hidden}
#mv .md{border:2px solid #222;border-radius:8px;margin-bottom:10px;overflow:hidden;color:#000;font-size:calc(14px*var(--z,1))}
#mv .md.da{background:var(--za,#fff)}
#mv .md.db{background:var(--zb,#eeeeee)}
#mv .mh{background:#d9d9d9;font-weight:700;padding:6px 10px;text-transform:uppercase}
#mv .ms{padding:6px 10px;border-top:1px solid #999}
#mv .ms.hl{font-weight:700;text-align:center;letter-spacing:.06em}
#mv .mt{font-weight:700;margin-bottom:3px}
#mv .mr{display:flex;gap:8px;padding:1px 0}
#mv .mr b{flex:0 0 40%;font-weight:600;color:#444;text-transform:uppercase;font-size:.85em}
#mv .mr span{flex:1;font-weight:600;text-transform:uppercase}
.gn{display:grid;grid-template-columns:200px 1fr;gap:12px;margin-top:12px;font-size:12px}
@media (max-width:700px){.gn{grid-template-columns:1fr}body{padding:12px 10px 24px}}
.sg{display:flex;justify-content:space-around;margin-top:28px;text-align:center;font-size:12px}
.ln{border-bottom:1px dotted currentColor;width:240px;height:36px;margin:0 auto 4px}
.lk .ed{display:none!important}
.sc{overflow-x:auto}
table{border-collapse:collapse;width:100%}
th,td{border:1px solid var(--ln);padding:4px 5px;vertical-align:top;font-size:12px;text-align:left}
th{background:var(--hd,var(--bg));color:var(--hdt,var(--ink));font-weight:600;position:sticky;top:0}
td.t{white-space:nowrap;color:var(--mu)}
tr.dh td{background:var(--dh,var(--ac));color:var(--dht,var(--bg));font-weight:700;font-size:13px}
td select{width:100%;min-width:92px;display:block;margin-bottom:3px;padding:3px 4px}
td select.emp{border-color:var(--wn);background:var(--wb)}
td select.dup{background:var(--wb);border-color:var(--wn)}
td.lv{color:var(--wn);font-weight:600;min-width:100px}
td small{display:block;color:var(--mu)}
td.m{color:var(--mu);text-align:center}
.bn{background:var(--wb);color:var(--wn);border-radius:8px;padding:8px 12px;margin-bottom:12px;font-weight:600}
.r{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:6px}
.r input[type=number]{width:56px}
#cal{display:flex;flex-wrap:wrap;gap:18px}
.cal{display:grid;grid-template-columns:repeat(7,44px);gap:4px}
.cal b{text-align:center;font-size:12px;color:var(--mu)}
.cal span{text-align:center;padding:6px 0;color:var(--mu);opacity:.5}
.cal button{padding:6px 0}
.cal button.hd{background:var(--wn);border-color:var(--wn);color:var(--bg)}
.tag{display:inline-flex;gap:6px;align-items:center;border:1px solid var(--ln);border-radius:20px;padding:2px 4px 2px 10px;margin:0 6px 6px 0}
@media print{.sh{max-height:none;overflow:visible}#g th,#g .c1,#g .c2,#g .c3{position:static}.np{display:none}@page{size:landscape;margin:8mm}body{background:#fff;color:#000;padding:0}td select{appearance:none;border:0;background:none;padding:0}}
</style>
</head>
<body>
<h1>Jadual Kaunter Generator</h1>

<div class="c np f">
  <label>Month <select id="mo"></select></label>
  <label>Year <input type="number" id="yr" min="2000" max="2100" style="width:84px"></label>
  <label>Start date <input type="date" id="ps"></label>
  <label>End date <input type="date" id="pe"></label>
  <label>Title <input id="ti" size="40"></label>
  <button id="regen" class="p" type="button">Regenerate month</button>
  <button id="pub" class="p" type="button">Publish this jadual</button>
  <button id="vf" type="button">Download updated page</button>
  <label id="ssl" title="Untick to show colleagues the jadual only"><input type="checkbox" id="ss" checked>View Role Rotation Summary</label>
  <label>Published jadual <select id="pb"></select></label>
  <button id="unp" type="button" hidden>Unpublish to edit</button>
  <button id="dpb" type="button" hidden>Delete published jadual</button>
  <button id="xl" type="button">Excel / Google Sheets</button>
  <button id="pdf" type="button">PDF</button>
  <button id="csv" type="button">CSV</button>
  <button id="pr" type="button">Print</button>
  <button id="th" type="button">Switch theme</button>
  <button id="lock" type="button">Set password</button>
  <button id="usm" type="button" hidden>Unlock summary</button>
  <button id="pwc" type="button" hidden>Change password</button>
  <button id="pwr" type="button" hidden>Remove password</button>
  <span id="lkn" class="mu" hidden>Editing is locked. You can view and export only.</span>
  <span id="pwb" class="f" hidden><input type="password" id="pw1" autocomplete="off" aria-label="Password"><input type="password" id="pw2" autocomplete="off" placeholder="Confirm password" aria-label="Confirm password"><button id="pwok" class="p" type="button">Save password</button><button id="pwx" type="button">Cancel</button></span>
  <span id="msg" class="mu" role="status"></span>
</div>

<div class="c np">
  <h2>Public holidays</h2>
  <p class="mu">Saturdays and Sundays are already left out. Select the dates that are public holidays and nobody will be scheduled on them. Select a date again to undo.</p>
  <div id="cal"></div>
</div>

<div class="c np">
  <h2>Staff on leave</h2>
  <div class="f">
    <label>Name <select id="ln"></select></label>
    <label>From <input type="date" id="lf"></label>
    <label>To <input type="date" id="lt"></label>
    <label>Reason <select id="lr"><option>CR</option><option>KURSUS</option><option>MESYUARAT</option><option>PELEPASAN</option></select></label>
    <label>or own reason <input id="lx" size="12" placeholder="e.g. CTRK"></label>
    <label>Duration <select id="ly"><option value="full">Full day</option><option value="am">AM off</option><option value="pm">PM off</option><option value="hr">Hours (set time)</option></select></label>
    <label>Time from <input type="time" id="lh1"></label>
    <label>to <input type="time" id="lh2"></label>
    <label><input type="checkbox" id="lhx">Remove from that session</label>
    <button id="la" class="p" type="button">Add leave</button>
  </div>
  <p class="mu">Leave “To” empty for one day. Staff on leave are removed from the schedule on those days, and only those days are redone. For a short absence (for example 8:00 to 8:30), choose “Hours”: the person stays scheduled and the time shows in the OFF/PELEPASAN column. Tick “Remove from that session” if they should be taken off the roles during those sessions.</p>
  <div id="ll"></div>
</div>

<div class="c np">
  <h2>Fixed duties (DMTAC, Methadone)</h2>
  <div class="f">
    <label>Duty <select id="dr"></select></label>
    <label>Person <select id="dn"></select></label>
    <label>From <input type="date" id="df"></label>
    <label>To <input type="date" id="dt"></label>
    <button id="da" class="p" type="button">Set duty</button>
    <button id="dc" type="button">Clear duty</button>
  </div>
  <p class="mu">Set these first, then select Regenerate month. The other roles are filled around them. Leave “To” empty for one day. Only weekdays in the month shown, and not public holidays, are changed.</p>
</div>

<div class="c" id="sc1">
  <div class="f np" style="justify-content:space-between;margin-bottom:6px"><div id="st" class="mu"></div><span class="f"><label>Show date <input type="date" id="vd1"></label><label>to <input type="date" id="vd2"></label><button id="vdt" type="button">Today</button><button id="vdx" type="button">Show all</button><label>View <select id="vm"><option value="web">Website view</option><option value="mobile">Mobile view</option></select></label><button id="zo" type="button" aria-label="Smaller text">A−</button><button id="zi" type="button" aria-label="Larger text">A+</button><button id="fs" type="button">Open bigger</button></span></div>
  <div id="dirty" class="bn np" hidden>Settings changed. Select “Regenerate month” to apply them.</div>
  <div id="gt" class="gt"></div>
  <div class="sc sh" id="gw"><table id="g"></table></div>
  <div id="mv" hidden></div>
  <div id="gn"></div>
  <p class="mu np">Change any name with the dropdown. Red boxes mean an empty slot or the same person twice in one session.</p>
</div>

<div class="c" id="stc">
  <h2>Role rotation summary (% per staff)</h2>
  <label class="f np">Summary for <select id="sw"></select></label>
  <div class="sc"><table id="sx"></table></div>
  <p class="mu">The generator gives each role to the person who has done it least this month, so these shares even out over time. Duties you set yourself (DMTAC and Methadone) are not counted here.</p>
</div>

<div class="c np">
  <h2>Staff and the roles they can do</h2>
  <div class="sc"><table id="sm"></table></div>
  <div class="f" style="margin-top:8px"><input id="ns" placeholder="New staff name"><button id="as" type="button">Add staff</button></div>
</div>

<div class="c np">
  <h2>Notes, signatures and holiday names</h2>
  <label>Notes (one per line, numbered automatically)<textarea id="nt" rows="9" style="width:100%"></textarea></label>
  <div class="f" style="margin-top:8px"><label>Disediakan oleh<textarea id="sp" rows="3" cols="32"></textarea></label><label>Disemak &amp; Disahkan oleh<textarea id="sc" rows="3" cols="32"></textarea></label></div>
  <p class="mu">Press Enter for a new line under each signature. The first line is shown in brackets.</p>
  <div id="hn" class="f" style="margin-top:8px"></div>
</div>

<div class="c np">
  <h2>Timetable colours</h2>
  <div class="f">
    <label>Day colour 1 <input type="color" id="cd"></label>
    <label>Day colour 2 <input type="color" id="cz"></label>
    <label>Column headings <input type="color" id="ch"></label>
    <label>LC1 colour <input type="color" id="l1"></label>
    <label>LC2 colour <input type="color" id="l2"></label>
    <button id="cr" type="button">Reset colours</button>
  </div>
  <p class="mu">Each role can also have its own column colour under “Roles and slots”. Colours show on screen and in the PDF. Excel keeps plain cells.</p>
</div>

<div class="c np">
  <h2>Roles and slots</h2>
  <p class="f"><label>Extra people allowed per session (roles ticked “Extra pool”, such as Filling or Runner) <input type="number" id="exm" min="0" max="9" style="width:56px"></label></p>
  <div id="rl"></div>
  <button id="ar" type="button">Add role</button>
  <p class="mu">Priority 1 is filled first. Min = people that must be filled (empty slots show in red). Max = the most allowed. Roles in the extra pool only get people left over. “Afternoon: once a week” spreads the 2:00 PM slots so nobody does it twice in the same week, except one person when staff are short, and it avoids anyone who was doubled in recent weeks. Roles with the same Area letter share a working area, and nobody is placed in the same area twice in a row. “On top of another role” (used for Lunch Call) picks someone who is already working in that session, and avoids anyone who is the only person in their role. “I choose the person” leaves the role empty for you to pick (used for DMTAC); the tool then keeps that person out of the other roles that day. S1 = 8:00–10:30, S2 = 10:30–1:00 (Friday 12:15), S3 = afternoon. “Same person all day” keeps one person on the role in every ticked session, like DMTAC. “Fixed text” is always shown in the cell (for example PPF). Set Max to 0 when nobody needs to be assigned.</p>
</div>

<script defer src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script defer src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.31/jspdf.plugin.autotable.min.js"></script>
<script defer src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script type="text/plain" id="jktpl"><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Jadual Kaunter</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;600;700&display=swap">
<style>
:root{--bg:#f3f5f4;--sf:#fff;--ink:#17262b;--mu:#5c6c71;--ln:#d6dcdb;--ac:#0f6b74;--wn:#b3261e;--wb:#fde8e6;color-scheme:light;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121b1d;--sf:#1b282b;--ink:#e6eeee;--mu:#9fb1b4;--ln:#2e3f43;--ac:#52c1cc;--wn:#ff8a80;--wb:#3b1f1d;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121b1d;--sf:#1b282b;--ink:#e6eeee;--mu:#9fb1b4;--ln:#2e3f43;--ac:#52c1cc;--wn:#ff8a80;--wb:#3b1f1d;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 14px/1.4 Figtree,system-ui,-apple-system,"Segoe UI",sans-serif;padding:16px 20px 32px}
h1{font-size:22px;margin:0 0 12px}
h2{font-size:16px;margin:0 0 8px}
.c{background:var(--sf);border:1px solid var(--ln);border-radius:10px;padding:14px;margin-bottom:14px}
button,input,select{font:inherit;color:var(--ink)}
button{background:var(--sf);border:1px solid var(--ln);border-radius:8px;padding:6px 11px;cursor:pointer;font-weight:600}
button:hover{border-color:var(--ac)}
button.p{background:var(--ac);border-color:var(--ac);color:var(--bg)}
button.x{padding:1px 7px;color:var(--mu);font-weight:400}
input,select{background:var(--sf);border:1px solid var(--ln);border-radius:7px;padding:5px 7px;min-width:0}
:focus-visible{outline:2px solid var(--ac);outline-offset:2px}
.f{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.f label{display:flex;gap:6px;align-items:center}
.mu{color:var(--mu);font-size:13px}
[hidden]{display:none!important}
.gt{font-weight:700;text-align:center;font-size:15px;margin:0 0 8px;text-transform:uppercase}
#g{background:#fff;color:#000;font-size:calc(12px*var(--z,1))}
#g th,#g td{font-size:inherit}
#g th,#g td{border:1px solid #222;padding:3px 4px;text-align:center;vertical-align:middle}
#g th{background:var(--hd,#d9d9d9);color:var(--hdt,#000);text-transform:uppercase;font-weight:700}
#g td.dy{font-weight:700}
.sh{max-height:78vh;overflow:auto}
#g th{position:sticky;top:0;z-index:2}
#g .c1,#g .c2,#g .c3{position:sticky;z-index:1}
#g th.c1,#g th.c2,#g th.c3{z-index:4}
#g .c1{left:0;min-width:5.3em;width:5.3em}
#g .c2{left:5.3em;min-width:4.3em;width:4.3em}
#g .c3{left:9.6em;min-width:10.6em}
#g tr.da td{background:var(--za,#fff)}
#g tr.db td{background:var(--zb,#eeeeee)}
#g tr.dstart td{border-top:3px solid #111}
#g td.hl{font-weight:700;font-size:15px;letter-spacing:.06em}
#g td.lv{color:#000;font-weight:400;min-width:110px}
#g td.tm{white-space:nowrap}
#g .nm{display:flex;justify-content:center;align-items:center;gap:3px;text-transform:uppercase;font-weight:600}
#g .nm:not(:last-child)::after{content:"/"}
#g select{border:0;background:transparent;color:#000;-webkit-appearance:none;appearance:none;text-align:center;text-align-last:center;padding:1px;margin:0;min-width:0;width:auto;max-width:100%;font:inherit;font-weight:600;display:inline-block;text-transform:uppercase;field-sizing:content;opacity:1}
#g select.emp,#g select.dup{background:#fde8e6;outline:1px solid #b3261e}
#g select{min-width:2.2em;cursor:pointer}
#g select:hover:not(:disabled){outline:1px dashed #888}
.pl{display:none;padding:0 6px;margin-left:2px}
#g td:hover .pl{display:inline-block}
@media (hover:none){.pl{display:inline-block}}
.full{position:fixed;inset:0;z-index:100;margin:0;border-radius:0;overflow:auto;background:var(--bg);padding:10px 12px;padding-top:calc(10px + env(safe-area-inset-top,0px))}
.full .sh{max-height:calc(100vh - 150px)}
body.fso{overflow:hidden}
#mv .md{border:2px solid #222;border-radius:8px;margin-bottom:10px;overflow:hidden;color:#000;font-size:calc(14px*var(--z,1))}
#mv .md.da{background:var(--za,#fff)}
#mv .md.db{background:var(--zb,#eeeeee)}
#mv .mh{background:#d9d9d9;font-weight:700;padding:6px 10px;text-transform:uppercase}
#mv .ms{padding:6px 10px;border-top:1px solid #999}
#mv .ms.hl{font-weight:700;text-align:center;letter-spacing:.06em}
#mv .mt{font-weight:700;margin-bottom:3px}
#mv .mr{display:flex;gap:8px;padding:1px 0}
#mv .mr b{flex:0 0 40%;font-weight:600;color:#444;text-transform:uppercase;font-size:.85em}
#mv .mr span{flex:1;font-weight:600;text-transform:uppercase}
.gn{display:grid;grid-template-columns:200px 1fr;gap:12px;margin-top:12px;font-size:12px}
@media (max-width:700px){.gn{grid-template-columns:1fr}body{padding:12px 10px 24px}}
.sg{display:flex;justify-content:space-around;margin-top:28px;text-align:center;font-size:12px}
.ln{border-bottom:1px dotted currentColor;width:240px;height:36px;margin:0 auto 4px}
.lk .ed{display:none!important}
.sc{overflow-x:auto}
table{border-collapse:collapse;width:100%}
th,td{border:1px solid var(--ln);padding:4px 5px;vertical-align:top;font-size:12px;text-align:left}
th{background:var(--hd,var(--bg));color:var(--hdt,var(--ink));font-weight:600;position:sticky;top:0}
td.t{white-space:nowrap;color:var(--mu)}
tr.dh td{background:var(--dh,var(--ac));color:var(--dht,var(--bg));font-weight:700;font-size:13px}
td select{width:100%;min-width:92px;display:block;margin-bottom:3px;padding:3px 4px}
td select.emp{border-color:var(--wn);background:var(--wb)}
td select.dup{background:var(--wb);border-color:var(--wn)}
td.lv{color:var(--wn);font-weight:600;min-width:100px}
td small{display:block;color:var(--mu)}
td.m{color:var(--mu);text-align:center}
.bn{background:var(--wb);color:var(--wn);border-radius:8px;padding:8px 12px;margin-bottom:12px;font-weight:600}
.r{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:6px}
.r input[type=number]{width:56px}
#cal{display:flex;flex-wrap:wrap;gap:18px}
.cal{display:grid;grid-template-columns:repeat(7,44px);gap:4px}
.cal b{text-align:center;font-size:12px;color:var(--mu)}
.cal span{text-align:center;padding:6px 0;color:var(--mu);opacity:.5}
.cal button{padding:6px 0}
.cal button.hd{background:var(--wn);border-color:var(--wn);color:var(--bg)}
.tag{display:inline-flex;gap:6px;align-items:center;border:1px solid var(--ln);border-radius:20px;padding:2px 4px 2px 10px;margin:0 6px 6px 0}
@media print{.sh{max-height:none;overflow:visible}#g th,#g .c1,#g .c2,#g .c3{position:static}.np{display:none}@page{size:landscape;margin:8mm}body{background:#fff;color:#000;padding:0}td select{appearance:none;border:0;background:none;padding:0}}
</style>
</head>
<body>
<h1>Jadual Kaunter Generator</h1>

<div class="c np f">
  <label>Month <select id="mo"></select></label>
  <label>Year <input type="number" id="yr" min="2000" max="2100" style="width:84px"></label>
  <label>Start date <input type="date" id="ps"></label>
  <label>End date <input type="date" id="pe"></label>
  <label>Title <input id="ti" size="40"></label>
  <button id="regen" class="p" type="button">Regenerate month</button>
  <button id="pub" class="p" type="button">Publish this jadual</button>
  <button id="vf" type="button">Download updated page</button>
  <label id="ssl" title="Untick to show colleagues the jadual only"><input type="checkbox" id="ss" checked>View Role Rotation Summary</label>
  <label>Published jadual <select id="pb"></select></label>
  <button id="unp" type="button" hidden>Unpublish to edit</button>
  <button id="dpb" type="button" hidden>Delete published jadual</button>
  <button id="xl" type="button">Excel / Google Sheets</button>
  <button id="pdf" type="button">PDF</button>
  <button id="csv" type="button">CSV</button>
  <button id="pr" type="button">Print</button>
  <button id="th" type="button">Switch theme</button>
  <button id="lock" type="button">Set password</button>
  <button id="usm" type="button" hidden>Unlock summary</button>
  <button id="pwc" type="button" hidden>Change password</button>
  <button id="pwr" type="button" hidden>Remove password</button>
  <span id="lkn" class="mu" hidden>Editing is locked. You can view and export only.</span>
  <span id="pwb" class="f" hidden><input type="password" id="pw1" autocomplete="off" aria-label="Password"><input type="password" id="pw2" autocomplete="off" placeholder="Confirm password" aria-label="Confirm password"><button id="pwok" class="p" type="button">Save password</button><button id="pwx" type="button">Cancel</button></span>
  <span id="msg" class="mu" role="status"></span>
</div>

<div class="c np">
  <h2>Public holidays</h2>
  <p class="mu">Saturdays and Sundays are already left out. Select the dates that are public holidays and nobody will be scheduled on them. Select a date again to undo.</p>
  <div id="cal"></div>
</div>

<div class="c np">
  <h2>Staff on leave</h2>
  <div class="f">
    <label>Name <select id="ln"></select></label>
    <label>From <input type="date" id="lf"></label>
    <label>To <input type="date" id="lt"></label>
    <label>Reason <select id="lr"><option>CR</option><option>KURSUS</option><option>MESYUARAT</option><option>PELEPASAN</option></select></label>
    <label>or own reason <input id="lx" size="12" placeholder="e.g. CTRK"></label>
    <label>Duration <select id="ly"><option value="full">Full day</option><option value="am">AM off</option><option value="pm">PM off</option><option value="hr">Hours (set time)</option></select></label>
    <label>Time from <input type="time" id="lh1"></label>
    <label>to <input type="time" id="lh2"></label>
    <label><input type="checkbox" id="lhx">Remove from that session</label>
    <button id="la" class="p" type="button">Add leave</button>
  </div>
  <p class="mu">Leave “To” empty for one day. Staff on leave are removed from the schedule on those days, and only those days are redone. For a short absence (for example 8:00 to 8:30), choose “Hours”: the person stays scheduled and the time shows in the OFF/PELEPASAN column. Tick “Remove from that session” if they should be taken off the roles during those sessions.</p>
  <div id="ll"></div>
</div>

<div class="c np">
  <h2>Fixed duties (DMTAC, Methadone)</h2>
  <div class="f">
    <label>Duty <select id="dr"></select></label>
    <label>Person <select id="dn"></select></label>
    <label>From <input type="date" id="df"></label>
    <label>To <input type="date" id="dt"></label>
    <button id="da" class="p" type="button">Set duty</button>
    <button id="dc" type="button">Clear duty</button>
  </div>
  <p class="mu">Set these first, then select Regenerate month. The other roles are filled around them. Leave “To” empty for one day. Only weekdays in the month shown, and not public holidays, are changed.</p>
</div>

<div class="c" id="sc1">
  <div class="f np" style="justify-content:space-between;margin-bottom:6px"><div id="st" class="mu"></div><span class="f"><label>Show date <input type="date" id="vd1"></label><label>to <input type="date" id="vd2"></label><button id="vdt" type="button">Today</button><button id="vdx" type="button">Show all</button><label>View <select id="vm"><option value="web">Website view</option><option value="mobile">Mobile view</option></select></label><button id="zo" type="button" aria-label="Smaller text">A−</button><button id="zi" type="button" aria-label="Larger text">A+</button><button id="fs" type="button">Open bigger</button></span></div>
  <div id="dirty" class="bn np" hidden>Settings changed. Select “Regenerate month” to apply them.</div>
  <div id="gt" class="gt"></div>
  <div class="sc sh" id="gw"><table id="g"></table></div>
  <div id="mv" hidden></div>
  <div id="gn"></div>
  <p class="mu np">Change any name with the dropdown. Red boxes mean an empty slot or the same person twice in one session.</p>
</div>

<div class="c" id="stc">
  <h2>Role rotation summary (% per staff)</h2>
  <label class="f np">Summary for <select id="sw"></select></label>
  <div class="sc"><table id="sx"></table></div>
  <p class="mu">The generator gives each role to the person who has done it least this month, so these shares even out over time. Duties you set yourself (DMTAC and Methadone) are not counted here.</p>
</div>

<div class="c np">
  <h2>Staff and the roles they can do</h2>
  <div class="sc"><table id="sm"></table></div>
  <div class="f" style="margin-top:8px"><input id="ns" placeholder="New staff name"><button id="as" type="button">Add staff</button></div>
</div>

<div class="c np">
  <h2>Notes, signatures and holiday names</h2>
  <label>Notes (one per line, numbered automatically)<textarea id="nt" rows="9" style="width:100%"></textarea></label>
  <div class="f" style="margin-top:8px"><label>Disediakan oleh<textarea id="sp" rows="3" cols="32"></textarea></label><label>Disemak &amp; Disahkan oleh<textarea id="sc" rows="3" cols="32"></textarea></label></div>
  <p class="mu">Press Enter for a new line under each signature. The first line is shown in brackets.</p>
  <div id="hn" class="f" style="margin-top:8px"></div>
</div>

<div class="c np">
  <h2>Timetable colours</h2>
  <div class="f">
    <label>Day colour 1 <input type="color" id="cd"></label>
    <label>Day colour 2 <input type="color" id="cz"></label>
    <label>Column headings <input type="color" id="ch"></label>
    <label>LC1 colour <input type="color" id="l1"></label>
    <label>LC2 colour <input type="color" id="l2"></label>
    <button id="cr" type="button">Reset colours</button>
  </div>
  <p class="mu">Each role can also have its own column colour under “Roles and slots”. Colours show on screen and in the PDF. Excel keeps plain cells.</p>
</div>

<div class="c np">
  <h2>Roles and slots</h2>
  <p class="f"><label>Extra people allowed per session (roles ticked “Extra pool”, such as Filling or Runner) <input type="number" id="exm" min="0" max="9" style="width:56px"></label></p>
  <div id="rl"></div>
  <button id="ar" type="button">Add role</button>
  <p class="mu">Priority 1 is filled first. Min = people that must be filled (empty slots show in red). Max = the most allowed. Roles in the extra pool only get people left over. “Afternoon: once a week” spreads the 2:00 PM slots so nobody does it twice in the same week, except one person when staff are short, and it avoids anyone who was doubled in recent weeks. Roles with the same Area letter share a working area, and nobody is placed in the same area twice in a row. “On top of another role” (used for Lunch Call) picks someone who is already working in that session, and avoids anyone who is the only person in their role. “I choose the person” leaves the role empty for you to pick (used for DMTAC); the tool then keeps that person out of the other roles that day. S1 = 8:00–10:30, S2 = 10:30–1:00 (Friday 12:15), S3 = afternoon. “Same person all day” keeps one person on the role in every ticked session, like DMTAC. “Fixed text” is always shown in the cell (for example PPF). Set Max to 0 when nobody needs to be assigned.</p>
</div>

<script defer src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"><\/script>
<script defer src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.31/jspdf.plugin.autotable.min.js"><\/script>
<script defer src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"><\/script>
<div id="jk-slot" hidden></div>
<script>
(function(){
const EDSEED=__JK_ED__;
const KEY="jadualKaunterV1",$=i=>document.getElementById(i),DN=["AHAD","ISNIN","SELASA","RABU","KHAMIS","JUMAAT","SABTU"];
const TN=["8:00 AM - 10:30 AM","10:30 AM - 1:00 PM","2:00 PM - 5:00 PM"],TF=["8:00 AM - 10:30 AM","10:30 AM - 12:15 PM","2.45 PM - 5.00 PM"];
let S={month:"2026-12",hol:"2026-12-25",
 staff:["Ainul","Safwanah","Farahin","Lai","Faiz","Husna","Faridah","Christine","Sim","Yvonne","Balqis"].map(n=>({n,no:{}})),
 roles:[["Register"],["Screening & Transcribe"],["Filling & Labelling"],["CQDC & Time Keeper"],["Dispensing"],["Runner"],["DMTAC (9.30 AM–4 PM)",[0,1,2],1],["Methadone (8–9.30 AM)",[0]],["Lunch Call (LC1/LC2)",[0,2]],["Suhu & Return Med",[2]]].map((r,i)=>({id:"r"+(i+1),n:r[0],c:1,s:r[1]||[0,1,2],st:r[2]||0})),
 leaves:[],plan:{}};
{let ok=false;try{const x=JSON.parse(localStorage.getItem(KEY));if(x&&x.roles&&x.staff){S=x;ok=true}}catch(e){}if(!ok){S=JSON.parse(JSON.stringify(EDSEED));S.plan=S.plan||{};S.man=S.man||{};S.wk=S.wk||{};Object.values(S.pubs||{}).forEach(p=>{Object.assign(S.plan,p.d.plan||{});Object.assign(S.man,p.d.man||{});Object.assign(S.wk,p.d.wk||{})})}}
let mig=false;S.roles.forEach(r=>{if(r.fx===undefined){const rg=r.n==="Register";r.fx=rg||r.n.startsWith("Filling")?"PPF":"";if(rg)r.c=0;if(r.fx)mig=true}});
const MG={"Dispensing":[1,2,2],"CQDC & Time Keeper":[2,1,1],"Screening & Transcribe":[3,3,2],"Filling & Labelling":[5,2,0,1],"Runner":[5,2,0,1]};
S.roles.forEach(r=>{if(r.pr===undefined){const m=MG[r.n];r.pr=m?m[0]:4;r.mn=m?m[2]:0;r.ex=m&&m[3]?1:0;if(m)r.c=m[1];mig=true}});if(S.exMax===undefined)S.exMax=2;
const AR={"Dispensing":"A","CQDC & Time Keeper":"A","Screening & Transcribe":"B","Filling & Labelling":"B","Runner":"B"};S.roles.forEach(r=>{if(r.area===undefined){r.area=AR[r.n]||"";mig=true}});
S.roles.forEach(r=>{if(r.ov===undefined){r.ov=r.n.startsWith("Lunch Call")?1:0;if(r.ov){r.s=[1,2];r.lb={1:"LC1",2:"LC2"}}mig=true}});
S.roles.forEach(r=>{if(r.mo===undefined){r.mo=r.n.startsWith("DMTAC")?1:0;if(r.mo){r.st=1;r.c=1;r.s=[0,1,2]}mig=true}});if(!S.man)S.man={};if(!S.v2){S.roles.forEach(r=>{if(r.n.startsWith("Methadone")){r.mo=1;r.c=1}});S.v2=1;mig=true}if(!S.v3){S.roles.forEach(r=>{if(r.n.startsWith("Suhu")){r.wk=1;r.c=1}});S.v3=1;mig=true}
if(S.col&&S.col.z2==="#e3edf0")S.col.z2="#eeeeee";if(!S.pubs)S.pubs={};if(mig5(S))mig=true;
if(!S.v4){S.roles.forEach(r=>{if(r.n.startsWith("DMTAC"))r.n="DMTAC (9.30AM-4PM)";else if(r.n.startsWith("Methadone"))r.n="METHADONE (8AM-9.30AM)";else if(r.n.startsWith("Lunch Call"))r.n="LUNCH CALL (1PM-2PM)"});S.v4=1;if(!S.holn)S.holn={"2026-12-25":"Hari Krismas"};
 if(S.notes===undefined)S.notes=["Staf DMTAC boleh membantu sebagai RUNNER jika tiada sesi DMTAC dijalankan","Staf Metadon boleh membantu di kaunter sebaik sahaja selesai sesi pendispensan metadon","Sekiranya ada staf yang kursus/mesyuarat/program/CR/EL/MC, tugasan staf tersebut akan digantikan dengan staf lain","Setiap kali pertukaran shift, sanitasi kaunter dan ruang kerja hendaklah dilakukan","Staf LC1 akan berehat jam 12-1petang, dan LC2 akan berehat jam 2-3petang. Tugasan akan digantikan oleh RUNNER.","RETURN MED bertanggungjawab meletakkan semula semua ubat yang ditolak pesakit ke kaunter dan memastikan tong ubat dikosongkan setiap Jumaat 5 petang","LUNCH CALL pada hari Jumaat adalah secara standby sehingga semua pesakit di klinik selesai pada sesi pagi.","PF DISPENSING sesi petang dikehendaki bertugas sehingga selesai pendispensan semua pesakit baharu. Tempoh bertugas selepas waktu kerja rasmi adalah layak untuk tuntutan Off Hours dengan kelulusan Pegawai Farmasi Y/M.",'Bagi sebarang rujukan "PPF", sila rujuk Jadual PPF.'].join("\n");
 if(S.prep===undefined){S.prep="YVONNE WONG BIK YA";S.chk="FARIDAH BINTI MOHD YUNOS"}}
let dirty=false,locked=!!S.pw,sumSel="",DOC=null,RO=false,wTimer=0,busy=false,remoteSig="",VIEW="",LIVE=null,unp=0;
const persist=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}pushRemote()};
const save=()=>{if(VIEW||locked)return;persist()};
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const key=d=>d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0");
const uid=p=>p+Math.random().toString(36).slice(2,7);
function mEnd(){const [y,m]=S.month.split("-").map(Number);return key(new Date(y,m,0))}
function P0(){return S.from||S.month+"-01"}
function P1(){return S.to||mEnd()}
function days(){const h=S.hol.split(/[\s,]+/),o=[];for(let d=new Date(P0()+"T00:00"),e=new Date(P1()+"T00:00");d<=e;d.setDate(d.getDate()+1)){const k=key(d),w=d.getDay();if(w&&w<6&&!h.includes(k))o.push(k)}return o}
function daysOld(){const [y,m]=S.month.split("-").map(Number),h=S.hol.split(/[\s,]+/),o=[];
 for(let d=1,n=new Date(y,m,0).getDate();d<=n;d++){const dt=new Date(y,m-1,d),w=dt.getDay(),k=key(dt);if(w&&w<6&&!h.includes(k))o.push(k)}return o}
const off=(n,k,s)=>S.leaves.some(l=>l.n===n&&k>=l.f&&k<=(l.t||l.f)&&(l.y==="full"||(l.y==="am"&&s<2)||(l.y==="pm"&&s===2)||(l.y==="hr"&&l.ex&&ov(k,s,l))));
function counts(skip){const c={};S.staff.forEach(p=>c[p.n]={t:0});
 for(const k in S.plan){if(k===skip||k<P0()||k>P1())continue;
  S.plan[k].forEach(ss=>{for(const r in ss)(S.roles.some(q=>q.id===r&&q.mo)?[]:ss[r]).forEach(n=>{if(c[n]){c[n][r]=(c[n][r]||0)+1;c[n].t++}})})}
 return c}
function genDay(k){if(isPub(k))return;
 const c=counts(k),day=[{},{},{}],used=[{},{},{}];
 const elig=r=>S.staff.filter(p=>!p.no[r.id]);
 const free=(p,ss)=>!ss.some(s=>used[s][p.n]||off(p.n,k,s));
 const ar=[{},{},{}],pv={},ds=days(),pi=ds.indexOf(k)-1;
 if(pi>=0&&S.plan[ds[pi]])S.roles.forEach(r=>{if(r.area)((S.plan[ds[pi]][2]||{})[r.id]||[]).forEach(n=>pv[n]=r.area)});
 const wk0=wkey(k),wd=wkDays(wk0).filter(x=>x!==k),dh={};S.roles.filter(q=>q.ow).forEach(q=>{dh[q.id]=dblHist(q.id,wk0)});
 const wc=(rid,n)=>wd.reduce((a,d)=>a+((((S.plan[d]||[])[2]||{})[rid])||[]).filter(m=>m===n).length,0);
 const owp=(r,s,n)=>{if(!r.ow||s!==2)return 0;const c1=wc(r.id,n);if(c1>=2)return 9000;if(c1===0)return 0;return (S.staff.some(p=>p.n!==n&&wc(r.id,p.n)>=2)?3000:1000)+((dh[r.id]||{})[n]||0)*60};
 const pen=(r,s,n)=>(r.area&&(s?ar[s-1][n]:pv[n])===r.area?50:0)+owp(r,s,n);
 const arr=(r,s)=>day[s][r.id]=day[s][r.id]||[];
 const take=(r,ss,n)=>{c[n][r.id]=(c[n][r.id]||0)+ss.length;c[n].t+=ss.length;ss.forEach(s=>{used[s][n]=1;if(r.area)ar[s][n]=r.area;arr(r,s).push(n)})};
 const best=(r,ss,last)=>{let b=null,bk=1e9;elig(r).forEach(p=>{if(!free(p,ss))return;const v=(c[p.n][r.id]||0)*10+c[p.n].t*.5+(last&&last.includes(p.n)?4:0)+pen(r,ss[0],p.n)+Math.random();if(v<bk){bk=v;b=p.n}});return b};
 const pad=(r,s)=>{const a=arr(r,s);while(a.length<(r.mn||0))a.push("")};
 S.roles.filter(r=>r.mo).forEach(r=>{const n=((S.man||{})[k]||{})[r.id];
  if(n&&S.staff.some(p=>p.n===n)&&free({n},r.s))take(r,r.s,n);
  r.s.forEach(s=>{const a=arr(r,s);if(!a.length)a.push("")})});
 S.roles.filter(r=>r.wk&&r.c>0).forEach(r=>{let n=wkPick(r,k);if(!(n&&free({n},r.s)))n=best(r,r.s);if(n)take(r,r.s,n);r.s.forEach(s=>arr(r,s))});
 const fixed=[{},{},{}];
 S.staff.forEach(p=>{const o=p.only&&S.roles.find(q=>q.id===p.only);if(!o||p.no[o.id])return;o.s.forEach(s=>{if(!free(p,[s]))return;take(o,[s],p.n);fixed[s][p.n]=o.id})});
 S.roles.filter(r=>!r.ex&&!r.ov&&!r.mo&&!r.wk&&r.c>0).sort((a,b)=>(a.pr||9)-(b.pr||9)).forEach(r=>{
  if(r.st){for(let i=0;i<r.c;i++){const n=best(r,r.s);if(n)take(r,r.s,n)}r.s.forEach(s=>pad(r,s))}
  else r.s.forEach(s=>{const last=s&&day[s-1][r.id];for(let i=0;i<r.c;i++){const n=best(r,[s],last);if(!n)break;take(r,[s],n)}pad(r,s)})});
 S.roles.filter(r=>r.mn>0&&r.pr<=2&&!r.mo&&!r.ex&&!r.ov&&!r.wk).sort((a,b)=>(a.pr||9)-(b.pr||9)).forEach(r=>r.s.forEach(s=>{const a=arr(r,s);
  for(let i=0;i<a.length;i++){if(a[i])continue;
   const n=Object.keys(fixed[s]).find(x=>!S.staff.find(p=>p.n===x).no[r.id]);if(!n)break;
   const o=S.roles.find(q=>q.id===fixed[s][n]),oa=day[s][o.id];oa.splice(oa.indexOf(n),1);c[n][o.id]--;
   a[i]=n;c[n][r.id]=(c[n][r.id]||0)+1;if(r.area)ar[s][n]=r.area;delete fixed[s][n]}}));
 const ex=S.roles.filter(r=>r.ex&&r.c>0);
 for(let s=0;s<3;s++){let left=(S.exMax===undefined?2:S.exMax)-Object.values(fixed[s]).filter(id=>ex.some(q=>q.id===id)).length;
  while(left>0){let b=null,br=null,bk=1e9;
   ex.filter(r=>r.s.includes(s)&&(day[s][r.id]||[]).length<r.c).forEach(r=>elig(r).forEach(p=>{if(!free(p,[s]))return;const v=(c[p.n][r.id]||0)*10+c[p.n].t*.5+(day[s][r.id]||[]).length*6+(s&&(day[s-1][r.id]||[]).includes(p.n)?4:0)+pen(r,s,p.n)+Math.random();if(v<bk){bk=v;b=p.n;br=r}}));
   if(!b)break;take(br,[s],b);left--}}
 S.roles.filter(r=>r.ov&&r.c>0).forEach(r=>r.s.forEach(s=>{
  const who={};S.roles.filter(q=>!q.ov&&!q.mo).forEach(q=>{const a=(day[s][q.id]||[]).filter(Boolean);a.forEach(n=>who[n]=a.length<2)});
  const a=arr(r,s);
  for(let i=0;i<r.c;i++){let b=null,bk=1e9;
   S.staff.forEach(p=>{if(!(p.n in who)||p.no[r.id]||a.includes(p.n)||p.only||(p.nf&&new Date(k+"T00:00").getDay()===5))return;const v=(c[p.n][r.id]||0)*10+(who[p.n]?100:0)+Math.random();if(v<bk){bk=v;b=p.n}});
   if(!b)break;a.push(b);c[b][r.id]=(c[b][r.id]||0)+1}}));
 S.plan[k]=day}
function genDayOld(k){
 const c=counts(k),day=[{},{},{}],used=[{},{},{}];
 const elig=r=>S.staff.filter(p=>!p.no[r.id]);
 const rs=S.roles.slice().sort((a,b)=>elig(a).length-elig(b).length);
 const pick=(r,ss,last)=>{let best=null,bk=1e9;
  elig(r).forEach(p=>{if(ss.some(s=>used[s][p.n]||off(p.n,k,s)))return;
   const v=(c[p.n][r.id]||0)*10+c[p.n].t*.5+(last&&last.includes(p.n)?4:0)+Math.random();
   if(v<bk){bk=v;best=p.n}});
  if(best){c[best][r.id]=(c[best][r.id]||0)+ss.length;c[best].t+=ss.length;ss.forEach(s=>used[s][best]=1)}
  ss.forEach(s=>(day[s][r.id]=day[s][r.id]||[]).push(best||""))};
 rs.filter(r=>r.st&&r.s.length).forEach(r=>{for(let i=0;i<r.c;i++){
   let best=null,bk=1e9;
   elig(r).forEach(p=>{if(r.s.some(s=>used[s][p.n]||off(p.n,k,s)))return;const v=(c[p.n][r.id]||0)*10+Math.random();if(v<bk){bk=v;best=p.n}});
   if(best){c[best][r.id]=(c[best][r.id]||0)+r.s.length;c[best].t+=r.s.length;r.s.forEach(s=>used[s][best]=1)}
   r.s.forEach(s=>(day[s][r.id]=day[s][r.id]||[]).push(best||""))}});
 for(let s=0;s<3;s++)rs.filter(r=>!r.st&&r.s.includes(s)).forEach(r=>{
  const last=s&&day[s-1][r.id];for(let i=0;i<r.c;i++)pick(r,[s],last)});
 S.plan[k]=day}
function genAll(){Object.keys(S.plan).forEach(k=>{if(k>=P0()&&k<=P1()&&!isPub(k))delete S.plan[k]});Object.keys(S.wk||{}).forEach(w=>{if(w>=wkey(P0())&&w<=P1())delete S.wk[w]});days().forEach(genDay)}
function regenRange(f,t){days().filter(k=>k>=f&&k<=(t||f)).forEach(genDay)}
function leaveText(k){return S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).map(l=>esc(l.n)+(l.y==="full"?"":" ("+l.y.toUpperCase()+" off)")).join("<br>")}
const roleHead=()=>S.roles.map(r=>"<th"+(r.col?` style="background:color-mix(in srgb,${r.col} 60%,var(--sf));color:var(--ink)"`:"")+">"+esc(r.n)+"</th>").join("");
function render(){
 if(pubOnly()&&!VIEW){const l=latestPub();if(l){enterView(l.id);return}}
 const [yy,mm]=S.month.split("-").map(Number),hl=S.hol.split(/[\s,]+/);$("mo").value=mm;$("yr").value=yy;
 {const first=(new Date(yy,mm-1,1).getDay()+6)%7,nd=new Date(yy,mm,0).getDate();
  let cal='<div class="cal">'+["Isn","Sel","Rab","Kha","Jum","Sab","Ahd"].map(x=>`<b>${x}</b>`).join("");
  for(let i=0;i<first;i++)cal+="<span></span>";
  for(let d=1;d<=nd;d++){const dt=new Date(yy,mm-1,d),k=key(dt),on=hl.includes(k);
   cal+=dt.getDay()%6===0?`<span>${d}</span>`:`<button type="button" data-hd="${k}" class="${on?"hd":""}" aria-pressed="${on}">${d}</button>`}
  $("cal").innerHTML=cal+"</div>"}
 const ds=days().filter(k=>S.plan[k]||!RO);ds.forEach(k=>{if(!S.plan[k])genDay(k)});save();
 let h="<thead><tr><th>Time</th>"+roleHead()+"<th>CR / KURSUS / MESYUARAT</th><th>OFF / PELEPASAN</th></tr></thead><tbody>",short=0;
 ds.forEach(k=>{
  const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,P=S.plan[k];
  h+=`<tr class="dh"><td colspan="${S.roles.length+3}">${DN[dt.getDay()]} ${dt.getDate()}/${dt.getMonth()+1}</td></tr>`;
  for(let s=0;s<3;s++){
   const dup={};S.roles.filter(q=>!q.ov).forEach(q=>(P[s][q.id]||[]).forEach(n=>{if(n)dup[n]=(dup[n]||0)+1}));
   h+=`<tr><td class="t">${T[s]}</td>`;
   S.roles.forEach(r=>{if(s&&r.mo&&r.st&&r.s.length>2)return;const a=P[s][r.id];
    h+=(r.mo&&r.st&&r.s.length>2?`<td rowspan="3"${tint(r)}>`:`<td${tint(r)}>`)+(r.lb&&r.lb[s]?`<b>${esc(r.lb[s])}</b>`:"")+(a?a.map((v,i)=>{if(!v&&!r.mo)short++;
     return `<select data-k="${k}" data-s="${s}" data-r="${r.id}" data-i="${i}"${locked?" disabled":""} class="${!v&&!r.mo?"emp":dup[v]>1?"dup":""}"><option value="">—</option>`+
      S.staff.map(p=>`<option${p.n===v?" selected":""}${off(p.n,k,s)?" disabled":""}>${esc(p.n)}</option>`).join("")+"</select>"}).join(""):"")+(r.fx&&r.s.includes(s)?`<b>${esc(r.fx)}</b>`:"")+"</td>"});
   if(!s){const L=lv(k);h+=`<td rowspan="3" class="lv">${L.a.map(esc).join("<br>")}</td><td rowspan="3" class="lv">${L.b.map(esc).join("<br>")}</td>`}
   h+="</tr>"}});
 $("g").innerHTML=h+"</tbody>";
 $("st").innerHTML=ds.length+" working days"+(short?` · <b style="color:var(--wn)">${short} empty slots (not enough staff available)</b>`:" · all slots filled");
 $("dirty").hidden=!dirty;
 $("ps").value=P0();$("pe").value=P1();$("cd").value=C().z1;$("cz").value=C().z2;$("ch").value=C().head;$("l1").value=C().lc1;$("l2").value=C().lc2;
 {const L=Object.values((VIEW?LIVE:S).pubs||{}).sort((a,b)=>b.from.localeCompare(a.from));$("pb").innerHTML=(pubOnly()&&L.length?"":'<option value="">Current (editing)</option>')+L.map(p=>`<option value="${p.id}">${esc(pubLabel(p))}</option>`).join("");$("pb").value=VIEW||(pubOnly()&&L.length?L[0].id:"");$("pb").closest("label").hidden=!L.length}
 $("g").innerHTML=gridHtml();$("gt").textContent=title();$("stc").hidden=$("st").hidden=hideSt();$("ss").checked=S.showStats!==false;$("mv").innerHTML=mobileHtml();{const m=VM==="mobile";$("gw").hidden=m;$("mv").hidden=!m;$("vm").value=VM;if(pubOnly()&&!VIEW){$("gw").hidden=$("mv").hidden=$("stc").hidden=true;$("gn").innerHTML="";$("gt").textContent="";$("st").hidden=false;$("st").textContent="No published jadual yet. Please check again later."}$("vd1").value=VF;$("vd2").value=VT;$("vd1").min=$("vd2").min=P0();$("vd1").max=$("vd2").max=P1()}$("gn").innerHTML=notesHtml();$("nt").value=S.notes||"";$("sp").value=S.prep||"";$("sc").value=S.chk||"";
 $("hn").innerHTML=hsl().map(k=>`<label>${fd(k)} <input data-hn="${k}" value="${esc(holName(k))}"></label>`).join("")||'<span class="mu">No public holidays selected.</span>';
 {const st=document.documentElement.style;st.setProperty("--za",C().z1);st.setProperty("--zb",C().z2);if(S.col){st.setProperty("--dh",C().day);st.setProperty("--dht",tc(C().day));st.setProperty("--hd",C().head);st.setProperty("--hdt",tc(C().head))}else["--dh","--dht","--hd","--hdt"].forEach(v=>st.removeProperty(v))}
 {const hl=S.hol.split(/[\s,]+/),a=new Date(P0()+"T00:00"),e=new Date(P1()+"T00:00");let cal="";
  for(let d=new Date(a.getFullYear(),a.getMonth(),1);d<=e;d.setMonth(d.getMonth()+1)){const y=d.getFullYear(),m=d.getMonth()+1,first=(new Date(y,m-1,1).getDay()+6)%7,nd=new Date(y,m,0).getDate();
   cal+=`<div><b>${MON[m-1]} ${y}</b><div class="cal">`+["Isn","Sel","Rab","Kha","Jum","Sab","Ahd"].map(x=>`<b>${x}</b>`).join("")+"<span></span>".repeat(first);
   for(let i=1;i<=nd;i++){const dt=new Date(y,m-1,i),k=key(dt),on=hl.includes(k);cal+=dt.getDay()%6===0?`<span>${i}</span>`:`<button type="button" data-hd="${k}" class="${on?"hd":""}" aria-pressed="${on}">${i}</button>`}
   cal+="</div></div>"}
  $("cal").innerHTML=cal}
 const ms=[...new Set(Object.keys(S.plan).map(k=>k.slice(0,7)).concat(S.month))].sort(),sel=ms.includes(sumSel)||sumSel==="all"?sumSel:S.month;
 $("sw").innerHTML=ms.map(m=>`<option value="${m}">${MONL(m)}</option>`).join("")+(ms.length>1?'<option value="all">All months combined</option>':"");$("sw").value=sel;
 const c=stats(sel);
 $("sx").innerHTML="<thead><tr><th>Staff</th>"+S.roles.filter(r=>!r.mo).map(r=>"<th>"+esc(r.n)+"</th>").join("")+"<th>Total</th></tr></thead><tbody>"+S.staff.map(p=>{const t=c[p.n].t;
  return `<tr><td><b>${esc(p.n)}</b></td>`+S.roles.filter(r=>!r.mo).map(r=>p.no[r.id]||!r.c?'<td class="m">–</td>':`<td>${t?Math.round((c[p.n][r.id]||0)/t*100):0}%<small>${c[p.n][r.id]||0}×</small></td>`).join("")+`<td>${t}</td></tr>`}).join("")+"</tbody>";
 $("sm").innerHTML="<thead><tr><th>Staff</th>"+roleHead()+"<th>Only role</th><th>Avoid Friday lunch call</th><th></th></tr></thead><tbody>"+S.staff.map((p,i)=>
  `<tr><td><input data-rnm="${i}" value="${esc(p.n)}" size="10" aria-label="Staff name"></td>`+S.roles.map(r=>`<td><input type="checkbox" data-st="${i}" data-ro="${r.id}"${p.no[r.id]?"":" checked"} aria-label="${esc(p.n)} ${esc(r.n)}"></td>`).join("")+`<td><select data-fr="${i}"><option value="">—</option>${S.roles.map(r=>`<option value="${r.id}"${p.only===r.id?" selected":""}>${esc(r.n)}</option>`).join("")}</select></td><td><input type="checkbox" data-nf="${i}"${p.nf?" checked":""} aria-label="Avoid Friday lunch call"></td><td><button class="x" type="button" data-ds="${i}" aria-label="Remove ${esc(p.n)}">✕</button></td></tr>`).join("")+"</tbody>";
 $("rl").innerHTML=S.roles.map(r=>`<div class="r"><input data-rn="${r.id}" value="${esc(r.n)}" aria-label="Role name"><label>Priority <input type="number" min="1" max="9" data-rp="${r.id}" value="${r.pr}"></label><label>Min <input type="number" min="0" max="9" data-rm="${r.id}" value="${r.mn||0}"></label><label>Max <input type="number" min="0" max="9" data-rc="${r.id}" value="${r.c}"></label><label>Area <input data-ra="${r.id}" value="${esc(r.area||"")}" size="3" placeholder="A"></label><label>Fixed text <input data-rf="${r.id}" value="${esc(r.fx||"")}" size="6" placeholder="e.g. PPF"></label>`+
  [0,1,2].map(s=>`<label><input type="checkbox" data-rs="${r.id}" data-n="${s}"${r.s.includes(s)?" checked":""}>S${s+1}</label>`).join("")+
  `<label><input type="checkbox" data-rt="${r.id}"${r.st?" checked":""}>Same person all day</label><label><input type="checkbox" data-rx="${r.id}"${r.ex?" checked":""}>Extra pool</label><label><input type="checkbox" data-rv="${r.id}"${r.ov?" checked":""}>On top of another role</label><label><input type="checkbox" data-rmo="${r.id}"${r.mo?" checked":""}>I choose the person</label><label><input type="checkbox" data-rw="${r.id}"${r.wk?" checked":""}>Same person all week</label><label><input type="checkbox" data-ro2="${r.id}"${r.ow?" checked":""}>Afternoon: once a week</label><label>Colour <input type="color" data-rcol="${r.id}" value="${r.col||"#ffffff"}"></label><button class="x" type="button" data-dr="${r.id}" aria-label="Delete role">✕</button></div>`).join("");
 {const a=$("dr").value,b=$("dn").value;$("dr").innerHTML=S.roles.filter(r=>r.mo).map(r=>`<option value="${r.id}">${esc(r.n)}</option>`).join("");$("dn").innerHTML=S.staff.map(p=>`<option>${esc(p.n)}</option>`).join("");$("dr").value=a;$("dn").value=b}
 $("exm").value=S.exMax;$("ln").innerHTML=S.staff.map(p=>`<option>${esc(p.n)}</option>`).join("");
 $("ll").innerHTML=S.leaves.map(l=>`<span class="tag">${esc(l.n)} · ${esc(l.lb||"CR")} · ${l.f}${l.t&&l.t!==l.f?" to "+l.t:""} · ${l.y==="full"?"Full day":l.y==="hr"?tf(l.ts)+" - "+tf(l.te):l.y.toUpperCase()+" off"}<button class="x" type="button" data-dl="${l.id}" aria-label="Remove leave">✕</button></span>`).join("")||'<span class="mu">No leave added yet.</span>';
}
const touch=()=>{dirty=true;render()};
document.addEventListener("change",e=>{const t=e.target,d=t.dataset;
 if(d.k&&isPub(d.k)){note("This jadual is published and fixed. Unpublish it to make changes.");render();return}
 if(d.k){const rr=S.roles.find(x=>x.id===d.r);if(rr&&rr.mo){(S.man[d.k]=S.man[d.k]||{})[d.r]=t.value;genDay(d.k)}else if(rr&&rr.wk){const w=wkey(d.k);S.wk=S.wk||{};(S.wk[w]=S.wk[w]||{})[d.r]=t.value;wkDays(w).filter(x=>S.plan[x]).forEach(genDay)}else{const A=S.plan[d.k][+d.s][d.r];if(!t.value&&A.length>((rr&&rr.mn)||0))A.splice(+d.i,1);else A[+d.i]=t.value}render()}
 else if(d.st!==undefined){const p=S.staff[+d.st];if(t.checked)delete p.no[d.ro];else p.no[d.ro]=1;touch()}
 else if(d.rn){S.roles.find(r=>r.id===d.rn).n=t.value||"Role";touch()}
 else if(d.rc){S.roles.find(r=>r.id===d.rc).c=Math.max(0,+t.value||0);touch()}
 else if(d.rs){const r=S.roles.find(r=>r.id===d.rs),n=+d.n;r.s=t.checked?[...new Set([...r.s,n])].sort():r.s.filter(x=>x!==n);touch()}
 else if(d.rt){S.roles.find(r=>r.id===d.rt).st=t.checked?1:0;touch()}
 else if(d.rf!==undefined){S.roles.find(r=>r.id===d.rf).fx=t.value.trim();render()}
 else if(d.rp){S.roles.find(r=>r.id===d.rp).pr=Math.max(1,+t.value||1);touch()}
 else if(d.rm){S.roles.find(r=>r.id===d.rm).mn=Math.max(0,+t.value||0);touch()}
 else if(d.rx){S.roles.find(r=>r.id===d.rx).ex=t.checked?1:0;touch()}
 else if(d.ra){S.roles.find(r=>r.id===d.ra).area=t.value.trim().toUpperCase();touch()}
 else if(d.rv){S.roles.find(r=>r.id===d.rv).ov=t.checked?1:0;touch()}
 else if(d.rmo){S.roles.find(r=>r.id===d.rmo).mo=t.checked?1:0;touch()}
 else if(d.nf!==undefined){const p=S.staff[+d.nf];if(t.checked)p.nf=1;else delete p.nf;touch()}
 else if(d.rnm!==undefined){renameStaff(+d.rnm,t.value.trim())}
 else if(d.hn!==undefined){S.holn=S.holn||{};S.holn[d.hn]=t.value;render()}
 else if(d.rw){S.roles.find(r=>r.id===d.rw).wk=t.checked?1:0;touch()}
 else if(d.ro2){S.roles.find(r=>r.id===d.ro2).ow=t.checked?1:0;touch()}
 else if(d.rcol){S.roles.find(r=>r.id===d.rcol).col=t.value;render()}
 else if(d.fr!==undefined){const p=S.staff[+d.fr];if(t.value)p.only=t.value;else delete p.only;touch()}
});
document.addEventListener("click",e=>{const b=e.target.closest("button");if(!b)return;const d=b.dataset;
 if(d.add&&!isPub(d.add.split("|")[0])){const [k,s,r]=d.add.split("|"),P=S.plan[k][+s];(P[r]=P[r]||[]).push("");render()}
 if(d.hd&&!isPub(d.hd)){const a=S.hol.split(/[\s,]+/).filter(Boolean),i=a.indexOf(d.hd);if(i<0){a.push(d.hd);delete S.plan[d.hd];S.holn=S.holn||{};if(!S.holn[d.hd])S.holn[d.hd]="Cuti Umum"}else a.splice(i,1);S.hol=a.sort().join(",");render()}
 if(d.ds!==undefined){S.staff.splice(+d.ds,1);touch()}
 if(d.dr){S.roles=S.roles.filter(r=>r.id!==d.dr);touch()}
 if(d.dl){const l=S.leaves.find(x=>x.id===d.dl);S.leaves=S.leaves.filter(x=>x!==l);regenRange(l.f,l.t);render()}
});
const setMonth=()=>{const y=+$("yr").value;if(y>=2000&&y<=2100){S.month=y+"-"+String($("mo").value).padStart(2,"0");S.from=S.to="";sumSel="";$("lf").value=`${S.month}-01`;$("lt").value="";$("df").value=`${S.month}-01`;$("dt").value="";render();autoView()}};
$("mo").onchange=setMonth;$("yr").onchange=setMonth;
$("regen").onclick=()=>{genAll();dirty=false;render()};
$("la").onclick=()=>{const n=$("ln").value,f=$("lf").value,t=$("lt").value;if(!n||!f){$("lf").focus();return}
 const y=$("ly").value;if(y==="hr"&&(!$("lh1").value||!$("lh2").value||$("lh2").value<=$("lh1").value)){note("Set a start and end time for hourly leave.");return}
 S.leaves.push({id:uid("l"),n,f,t:t&&t>=f?t:"",y,ts:$("lh1").value,te:$("lh2").value,ex:$("lhx").checked,lb:($("lx").value.trim()||$("lr").value).toUpperCase()});$("lx").value="";regenRange(f,t&&t>=f?t:f);render()};
$("as").onclick=()=>{const n=$("ns").value.trim();if(!n||S.staff.some(p=>p.n===n)){$("ns").focus();return}S.staff.push({n,no:{}});$("ns").value="";touch()};
$("ar").onclick=()=>{S.roles.push({id:uid("r"),n:"New role",c:1,s:[0,1,2],st:0,pr:4,mn:0,ex:0,fx:"",ov:0,mo:0,wk:0,area:""});touch()};
$("pr").onclick=()=>window.print();
$("exm").onchange=()=>{S.exMax=Math.max(0,+$("exm").value||0);touch()};
$("th").onclick=()=>{const r=document.documentElement,dk=r.dataset.theme?r.dataset.theme==="dark":matchMedia("(prefers-color-scheme:dark)").matches;r.dataset.theme=dk?"light":"dark"};
$("csv").onclick=()=>{
 const L=[["Date","Day","Time"].concat(S.roles.map(r=>r.n),["On leave"])];
 days().forEach(k=>{const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN;
  for(let s=0;s<3;s++)L.push([k,DN[dt.getDay()],T[s]].concat(S.roles.map(r=>(S.plan[k][s][r.id]||[]).filter(Boolean).join(" / ")),[s?"":leaveText(k).replace(/<br>/g,"; ").replace(/&amp;/g,"&")]))});
 const csv=L.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(",")).join("\n");
 const a=document.createElement("a");a.href="data:text/csv;charset=utf-8,"+encodeURIComponent(csv);a.download="jadual-kaunter-"+S.month+".csv";document.body.appendChild(a);a.click();a.remove()};
let DL=null;try{claude.use("downloads").then(x=>{DL=x}).catch(()=>{})}catch(e){}
const MON=["Januari","Februari","Mac","April","Mei","Jun","Julai","Ogos","September","Oktober","November","Disember"];
$("mo").innerHTML=MON.map((n,i)=>`<option value="${i+1}">${n}</option>`).join("");
const note=m=>{$("msg").textContent=m};
const fd=k=>{const [y,m,d]=k.split("-");return d+"/"+m+"/"+y};
const title=()=>{const a=P0(),b=P1(),[y,m]=a.split("-").map(Number);return (S.title===undefined?"JADUAL KAUNTER DI FARMASI KK BANDAR KOTA TINGGI":S.title)+(a.slice(0,7)===b.slice(0,7)?" PADA BULAN "+MON[m-1].toUpperCase()+" "+y:" BAGI "+fd(a)+" HINGGA "+fd(b))};
const plain=k=>S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).map(l=>l.n+(l.y==="full"?"":" ("+l.y.toUpperCase()+" off)")).join("; ");
function tbl(){const head=["Time",...S.roles.map(r=>r.n),"CR / KURSUS / MESYUARAT","OFF / PELEPASAN"],rows=[];
 days().forEach(k=>{const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN;
  rows.push({d:DN[dt.getDay()]+" "+dt.getDate()+"/"+(dt.getMonth()+1)});
  for(let s=0;s<3;s++)rows.push([T[s],...S.roles.map(r=>r.s.includes(s)?[(r.lb&&r.lb[s]&&(S.plan[k][s][r.id]||[]).some(Boolean)?r.lb[s]+": ":"")+((S.plan[k][s][r.id]||[]).filter(Boolean)).join(" / "),r.fx].filter(Boolean).join(" + "):""),s?"":lv(k).a.join("; "),s?"":lv(k).b.join("; ")])});
 return {head,rows}}
async function saveFile(name,data,ok){
 if(!DL){try{const b=new Blob([data],{type:"application/octet-stream"}),a=document.createElement("a");a.href=URL.createObjectURL(b);a.download=name;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(a.href),4000);note(ok||"Saved "+name)}catch(e){note("Saving files isn’t available in this view.")}return}
 try{await DL.save({filename:name,data});note(ok||"Saved "+name)}
 catch(e){note(e&&e.code==="declined"?"Download cancelled.":"Could not save the file ("+((e&&e.code)||"error")+").")}}
$("xl").onclick=()=>{
 if(!window.XLSX){note("Excel export is still loading. Try again in a moment.");return}
 const t=tbl(),aoa=[[title()],[],t.head],mg=[];
 t.rows.forEach(r=>{if(r.d){aoa.push([r.d]);mg.push({s:{r:aoa.length-1,c:0},e:{r:aoa.length-1,c:t.head.length-1}})}else aoa.push(r)});
 const ws=XLSX.utils.aoa_to_sheet(aoa),wb=XLSX.utils.book_new();ws["!merges"]=mg;ws["!cols"]=t.head.map((h,i)=>({wch:i?20:20}));
 XLSX.utils.book_append_sheet(wb,ws,"Jadual");
 const sa=[];sumBlocks().forEach(b=>{sa.push(["Role rotation summary: "+b.t],b.head,...b.body,[])});
 if(sa.length)XLSX.utils.book_append_sheet(wb,XLSX.utils.aoa_to_sheet(sa),"Summary");
 saveFile("jadual-kaunter-"+S.month+".xlsx",XLSX.write(wb,{bookType:"xlsx",type:"array"}),"Saved. To use it in Google Sheets, choose File > Import > Upload.")};
$("pdf").onclick=()=>{
 if(!window.jspdf||!window.jspdf.jsPDF){note("PDF export is still loading. Try again in a moment.");return}
 const doc=new window.jspdf.jsPDF({orientation:"landscape",unit:"mm",format:"a4"}),t=tbl(),n=t.head.length;
 if(!doc.autoTable){note("PDF export is still loading. Try again in a moment.");return}
 doc.setFontSize(11);doc.text(title(),148.5,9,{align:"center"});
 doc.autoTable({head:[t.head],body:t.rows.map(r=>r.d?[{content:r.d,colSpan:n,styles:{fillColor:hx(C().day),textColor:tcr(C().day),fontStyle:"bold"}}]:r),startY:13,theme:"grid",styles:{fontSize:6,cellPadding:.8,overflow:"linebreak",textColor:20},headStyles:{fillColor:hx(C().head),textColor:tcr(C().head)},margin:{left:6,right:6,top:8,bottom:8},didParseCell:d=>{if(d.section!=="body")return;const r=S.roles[d.column.index-1];if(r&&r.col&&typeof d.row.raw[0]==="string")d.cell.styles.fillColor=hx(r.col).map(v=>Math.round(v*.35+166))}});
 sumBlocks().forEach(b=>{doc.addPage();doc.setFontSize(11);doc.text("Role rotation summary: "+b.t,148.5,9,{align:"center"});
  doc.autoTable({head:[b.head],body:b.body,startY:13,theme:"grid",styles:{fontSize:7,cellPadding:1,textColor:20},headStyles:{fillColor:[225,231,230],textColor:20},margin:{left:6,right:6}})});
 saveFile("jadual-kaunter-"+S.month+".pdf",doc.output("arraybuffer"))};
$("csv").onclick=()=>{const t=tbl();let d="";const L=[["Day",...t.head]];
 t.rows.forEach(r=>{if(r.d)d=r.d;else L.push([d,...r])});
 saveFile("jadual-kaunter-"+S.month+".csv","\ufeff"+L.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(",")).join("\n"))};
function setDuty(n){const r=$("dr").value,f=$("df").value,t=$("dt").value;if(!r||!f){note("Choose a duty and a start date.");return}
 days().filter(k=>k>=f&&k<=(t&&t>=f?t:f)&&!isPub(k)).forEach(k=>{(S.man[k]=S.man[k]||{})[r]=n;genDay(k)});render()}
$("da").onclick=()=>setDuty($("dn").value);$("dc").onclick=()=>setDuty("");
function wkey(k){const d=new Date(k+"T00:00");d.setDate(d.getDate()-((d.getDay()+6)%7));return key(d)}
function wkDays(w){const h=S.hol.split(/[\s,]+/),o=[];for(let i=0;i<5;i++){const d=new Date(w+"T00:00");d.setDate(d.getDate()+i);const k=key(d);if(!h.includes(k))o.push(k)}return o}
function wkPick(r,k){const w=wkey(k);S.wk=S.wk||{};const W=S.wk[w]=S.wk[w]||{};if(W[r.id])return W[r.id];
 const hist={};Object.keys(S.wk).forEach(x=>{const n=x!==w&&S.wk[x][r.id];if(n)hist[n]=(hist[n]||0)+1});
 const wd=wkDays(w);let b="",bk=1e9;
 S.staff.forEach(p=>{if(p.no[r.id]||(p.only&&p.only!==r.id))return;const lq=wd.filter(d=>[0,1,2].some(s=>off(p.n,d,s))).length;const v=(hist[p.n]||0)*10+lq*20+Math.random();if(v<bk){bk=v;b=p.n}});
 return W[r.id]=b}
function lv(k){const a=[],b=[];S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).forEach(l=>{const t=(l.lb||"CR").toUpperCase(),n=l.n.toUpperCase();
 if(l.y!=="full")b.push(n+" - "+l.y.toUpperCase()+" OFF"+(t==="CR"?"":" ("+t+")"));else if(t==="PELEPASAN"||t==="OFF")b.push(n+" - "+t);else a.push(n+" - "+t)});return {a,b}}
function C(){return Object.assign({day:"#0f6b74",head:"#e1e7e6",z1:"#ffffff",z2:"#eeeeee",lc1:"#2b6cd9",lc2:"#f28c1e"},S.col)}
function hx(h){return [1,3,5].map(i=>parseInt(h.slice(i,i+2),16))}
function tc(h){const [r,g,b]=hx(h);return (r*299+g*587+b*114)/1000>150?"#111111":"#ffffff"}
function tcr(h){return tc(h)==="#ffffff"?255:20}
function tintC(c){return c?` style="box-shadow:inset 0 0 0 999px color-mix(in srgb,${c} 30%,transparent)"`:""}
function tint(r){return tintC(r.col)}
function lcCol(ro,s){const L=ro.lb&&ro.lb[s];return L==="LC1"?C().lc1:L==="LC2"?C().lc2:""}
$("ps").onchange=()=>{const v=$("ps").value;if(!v)return;S.from=v;if(S.to&&S.to<v)S.to="";S.month=v.slice(0,7);sumSel="";render();autoView()};
$("pe").onchange=()=>{const v=$("pe").value;if(!v)return;if(v<P0()){note("The end date must be after the start date.");render();return}S.to=v;render();autoView()};
$("cd").onchange=()=>{S.col=Object.assign(C(),{z1:$("cd").value});render()};
$("cz").onchange=()=>{S.col=Object.assign(C(),{z2:$("cz").value});render()};
$("ch").onchange=()=>{S.col=Object.assign(C(),{head:$("ch").value});render()};
$("cr").onclick=()=>{delete S.col;S.roles.forEach(r=>delete r.col);render()};
function daysAll(){const o=[];for(let d=new Date(P0()+"T00:00"),e=new Date(P1()+"T00:00");d<=e;d.setDate(d.getDate()+1)){const w=d.getDay();if(w&&w<6&&(!RO||isHol(key(d))||S.plan[key(d)]))o.push(key(d))}return o}
function isHol(k){return S.hol.split(/[\s,]+/).includes(k)}
function holName(k){return (S.holn&&S.holn[k])||"Cuti Umum"}
function lv2(k){const a=[],o=[[],[],[]];S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).forEach(l=>{const t=(l.lb||"CR").toUpperCase(),n=l.n.toUpperCase(),x=t==="CR"?"":" ("+t+")";
 if(l.y==="hr"){[0,1,2].forEach(s=>{if(ov(k,s,l))o[s].push(n+" - OFF "+tf(l.ts)+" - "+tf(l.te)+(t==="CR"||t==="PELEPASAN"||t==="OFF"?"":x))})}else if(l.y==="am")o[0].push(n+" - AM OFF"+x);else if(l.y==="pm")o[2].push(n+" - PM OFF"+x);else if(t==="PELEPASAN"||t==="OFF")o[0].push(n+" - "+t);else a.push(n+" - "+t)});return {a,o}}
function ctext(k,s,ro){if(ro.wk)return (((S.wk||{})[wkey(k)]||{})[ro.id]||"").toUpperCase();
 if(!ro.s.includes(s))return "";
 const nm=((S.plan[k][s]||{})[ro.id]||[]).filter(Boolean).map(x=>x.toUpperCase()).join("/\n");
 return ro.fx?(nm?nm+"/\n":"")+ro.fx:(ro.lb&&ro.lb[s]&&nm?ro.lb[s]+": ":"")+nm}
function selH(k,s,r,i,v,bad,col){return `<select data-k="${k}" data-s="${s}" data-r="${r}" data-i="${i}"${locked||VIEW?" disabled":""}${bad?` class="${bad}"`:""}${col?` style="color:${col};font-weight:800"`:""}><option value=""></option>`+S.staff.map(p=>`<option value="${esc(p.n)}"${p.n===v?" selected":""}${off(p.n,k,s)?" disabled":""}>${esc(p.n.toUpperCase())}</option>`).join("")+"</select>"}
function lcMap(k,s){const m={};S.roles.filter(r=>r.ov&&r.lb&&r.lb[s]).forEach(r=>{const c=lcCol(r,s);if(c)((S.plan[k][s]||{})[r.id]||[]).forEach(n=>{if(n)m[n.toUpperCase()]=c})});return m}
function cellOf(k,s,ro,ed,rs){const act=ro.s.includes(s),lc=act?lcCol(ro,s):"",st=lc?tintC(lc):tint(ro),col=lc||ro.col,lm=ro.ov||!act?{}:lcMap(k,s);
 if(!act&&!ro.fx)return {t:"",rs,st,col};
 if(!ed)return {t:ctext(k,s,ro),rs,st,col,lcs:lm};
 const P=S.plan[k][s],a=P[ro.id]||[],d={};S.roles.filter(q=>!q.ov).forEach(q=>(P[q.id]||[]).forEach(n=>{if(n)d[n]=(d[n]||0)+1}));
 const pre=ro.lb&&ro.lb[s]?`<b${lc?` style="color:${lc}"`:""}>${esc(ro.lb[s])}:</b>&nbsp;`:"",fxd=act&&ro.fx?`<div class="nm"><b>${esc(ro.fx)}</b></div>`:"";
 const h=(a.length?a.map((v,i)=>`<div class="nm">${i?"":pre}${selH(k,s,ro.id,i,v,hideSt()?"":(!v&&!ro.mo?"emp":d[v]>1?"dup":""),lm[(v||"").toUpperCase()])}</div>`).join(""):(pre?`<div class="nm">${pre}</div>`:""))+fxd+(locked||VIEW?"":`<button type="button" class="x pl np" data-add="${k}|${s}|${ro.id}" aria-label="Add person">+</button>`);
 return {h,rs,st,col,lcs:lm}}
function build(ed){const rows=[],ds=daysAll(),cov={},nR=S.roles.length;
 ds.forEach((k,di)=>{if(ed&&!inView(k))return;const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,h=isHol(k),L=lv2(k),w=wkey(k);
  for(let s=0;s<3;s++){const r=[];
   if(!s)r.push({t:DN[dt.getDay()],rs:3,c:"dy c1"},{t:dt.getDate()+"/"+(dt.getMonth()+1),rs:3,c:"dy c2"});
   r.push({t:T[s],c:"tm c3"});
   if(h){if(!s)r.push({t:holName(k).toUpperCase(),rs:3,cs:nR+2,c:"hl"})}
   else{
    S.roles.forEach(ro=>{
     if(ro.wk){if(cov[ro.id+k])return;let n=0;for(let j=di;j<ds.length&&wkey(ds[j])===w&&!isHol(ds[j])&&(!ed||inView(ds[j]));j++){cov[ro.id+ds[j]]=1;n++}
      const nm=((S.wk||{})[w]||{})[ro.id]||"";r.push({t:nm.toUpperCase(),h:ed?`<div class="nm">${selH(k,ro.s[0],ro.id,0,nm,"")}</div>`:undefined,rs:3*n,st:tint(ro),col:ro.col});return}
     if(ro.mo){if(!s)r.push(cellOf(k,ro.s[0]||0,ro,ed,3));return}
     r.push(cellOf(k,s,ro,ed,1))});
    if(!s)r.push({t:L.a.join("\n"),rs:3,c:"lv"});
    r.push({t:L.o[s].join("\n"),c:"lv"})}
   r.cls=(di%2?"db":"da")+(s?"":" dstart");r.forEach(c=>{c.z=di%2;c.ds=!s});rows.push(r)}});
 return rows}
const thS=r=>r.col?` style="background:color-mix(in srgb,${r.col} 60%,#fff);color:#000"`:"";
function gridHtml(){let h="<thead><tr><th class='c1'>HARI</th><th class='c2'>TARIKH</th><th class='c3'>MASA</th>"+S.roles.map(r=>`<th${thS(r)}>${esc(r.n.toUpperCase()).replace(" (","<br>(")}</th>`).join("")+"<th>CR/KURSUS/<br>MESYUARAT</th><th>OFF/<br>PELEPASAN</th></tr></thead><tbody>";
 const BR=build(true);if(!BR.length)h+=`<tr><td colspan="${S.roles.length+5}">No days match the date you chose.</td></tr>`;
 BR.forEach(r=>{h+=`<tr class="${r.cls||""}">`+r.map(c=>`<td class="${c.c||""}"${c.rs>1?` rowspan="${c.rs}"`:""}${c.cs>1?` colspan="${c.cs}"`:""}${c.st||""}>${c.h!==undefined?c.h:esc(c.t||"").replace(/\n/g,"<br>")}</td>`).join("")+"</tr>"});
 return h+"</tbody>"}
const hsl=()=>S.hol.split(/[\s,]+/).filter(k=>k&&k>=P0()&&k<=P1()).sort();
const hdrs=()=>["HARI","TARIKH","MASA",...S.roles.map(r=>r.n.toUpperCase()),"CR/KURSUS/ MESYUARAT","OFF/ PELEPASAN"];
const notesArr=()=>(S.notes||"").split("\n").filter(x=>x.trim()).map((x,i)=>(i+1)+") "+x);
function notesHtml(){return `<div class="gn"><div><b>PH:</b>${hsl().map(k=>"<div>"+fd(k)+" - "+esc(holName(k))+"</div>").join("")}</div><div><b>Catatan:</b>${notesArr().map(x=>"<div>"+esc(x)+"</div>").join("")}</div></div><div class="sg"><div>Disediakan oleh<div class="ln"></div>${sigH(S.prep)}</div><div>Disemak &amp; Disahkan oleh<div class="ln"></div>${sigH(S.chk)}</div></div>`}
function sigA(t){const a=(t||"").split("\n");return ["( "+(a[0]||"")+" )",...a.slice(1)]}
function sigH(t){return sigA(t).map(esc).join("<br>")}
function sigRows(){const a=sigA(S.prep),b=sigA(S.chk),n=Math.max(a.length,b.length);return Array.from({length:n},(_,i)=>[a[i]||"","","","",b[i]||""])}
function mig5(x){if(x.v5)return false;x.roles.forEach(r=>{if(r.n==="Dispensing")r.ow=1});x.v5=1;return true}
function dblHist(rid,w0){const byW={};Object.keys(S.plan).forEach(d=>{const w=wkey(d);if(w>=w0)return;(((S.plan[d][2]||{})[rid])||[]).forEach(n=>{if(n){const m=byW[w]=byW[w]||{};m[n]=(m[n]||0)+1}})});
 const h={};Object.keys(byW).forEach(w=>{const ago=(new Date(w0)-new Date(w))/6048e5;Object.entries(byW[w]).forEach(([n,c])=>{if(c>=2)h[n]=(h[n]||0)+1+(ago<=8?1:0)})});return h}
let VM="",fsOn=false,Z=1,VF="",VT="",sumOpen=false;
function saveLive(){if(VIEW){const k=S,v=VIEW;S=LIVE;VIEW="";persist();S=k;VIEW=v}else persist()}
function pubOnly(){return RO||locked}
function latestPub(){return Object.values((VIEW?LIVE:S).pubs||{}).sort((a,b)=>b.from.localeCompare(a.from))[0]}
function hideSt(){return (RO||locked)&&S.showStats===false&&!sumOpen}
function inView(k){return (!VF||k>=VF)&&(!(VT||VF)||k<=(VT||VF))}try{VM=localStorage.getItem("jkView")||""}catch(e){}if(!VM)VM=(window.innerWidth||1200)<700?"mobile":"web";
function applyZ(){document.documentElement.style.setProperty("--z",String(Z*(fsOn?1.3:1)))}
function mCell(k,s,ro){const a=((S.plan[k][s]||{})[ro.id]||[]).filter(Boolean),lm=ro.ov?{}:lcMap(k,s),lc=lcCol(ro,s);
 const parts=a.map(n=>`<span${lm[n.toUpperCase()]?` style="color:${lm[n.toUpperCase()]};font-weight:800"`:""}>${esc(n.toUpperCase())}</span>`);if(ro.fx)parts.push(esc(ro.fx));
 return {h:(ro.lb&&ro.lb[s]&&a.length?`<b style="color:${lc||"inherit"};flex:none">${esc(ro.lb[s])}:</b> `:"")+parts.join("/ ")}}
function mobileHtml(){let h="";daysAll().forEach((k,di)=>{if(!inView(k))return;const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,L=lv2(k),w=wkey(k);
 h+=`<div class="md ${di%2?"db":"da"}"><div class="mh">${DN[dt.getDay()]} ${dt.getDate()}/${dt.getMonth()+1}</div>`;
 if(isHol(k)){h+=`<div class="ms hl">${esc(holName(k).toUpperCase())}</div></div>`;return}
 const nm=r=>r.wk?(((S.wk||{})[w]||{})[r.id]||""):((((S.plan[k][r.s[0]||0])||{})[r.id]||[])[0]||"");
 const day=S.roles.filter(r=>r.mo||r.wk).sort((a,b)=>(b.mo?1:0)-(a.mo?1:0)).map(r=>{const n=nm(r);return n||r.mo?`<div class="mr"><b>${esc(r.n)}</b><span>${n?esc(n.toUpperCase()):"-"}</span></div>`:""}).join("");
 if(day)h+=`<div class="ms">${day}</div>`;
 for(let s=0;s<3;s++){const rows=S.roles.filter(r=>!r.wk&&!r.mo&&!r.ov&&r.s.includes(s)).map(r=>{const c=mCell(k,s,r);return c.h?`<div class="mr"><b>${esc(r.n)}</b><span>${c.h}</span></div>`:""}).join("");
  h+=`<div class="ms"><div class="mt">${T[s]}</div>${rows}${L.o[s].length?`<div class="mr"><b>OFF / PELEPASAN</b><span>${L.o[s].map(esc).join("<br>")}</span></div>`:""}</div>`}
 if(L.a.length)h+=`<div class="ms"><div class="mr"><b>CR / KURSUS / MESYUARAT</b><span>${L.a.map(esc).join("<br>")}</span></div></div>`;
 const lcr=[];S.roles.filter(r=>r.ov&&r.lb).forEach(r=>r.s.forEach(s=>{const a=((S.plan[k][s]||{})[r.id]||[]).filter(Boolean);if(a.length&&r.lb[s]){const c=lcCol(r,s);lcr.push(`<div class="mr" style="background:color-mix(in srgb,${c||"#888"} 25%,transparent);border-radius:4px;padding:2px 4px"><b style="color:${c||"inherit"}">${esc(r.lb[s])}</b><span>${a.map(n=>esc(n.toUpperCase())).join("/ ")}</span></div>`)}}));
 if(lcr.length)h+=`<div class="ms">${lcr.join("")}</div>`;
 h+="</div>"});return h||'<p class="mu">No days in this period.</p>'}
$("vd1").onchange=()=>{VF=$("vd1").value;render()};$("vd2").onchange=()=>{VT=$("vd2").value;render()};
$("vdx").onclick=()=>{VF=VT="";render()};$("vdt").onclick=()=>{VF=key(new Date());VT="";render()};
$("vm").onchange=()=>{VM=$("vm").value;try{localStorage.setItem("jkView",VM)}catch(e){}render()};
$("fs").onclick=()=>{fsOn=!fsOn;$("sc1").classList.toggle("full",fsOn);document.body.classList.toggle("fso",fsOn);$("fs").textContent=fsOn?"Close":"Open bigger";applyZ()};
$("zi").onclick=()=>{Z=Math.min(2,Z+.15);applyZ()};$("zo").onclick=()=>{Z=Math.max(.6,Z-.15);applyZ()};
document.addEventListener("keydown",e=>{if(e.key==="Escape"&&fsOn)$("fs").onclick()});
function tm(t){return +t.slice(0,2)*60+ +t.slice(3,5)}
function tf(t){const h=+t.slice(0,2);return (h%12||12)+(t.slice(3,5)==="00"?"":"."+t.slice(3,5))+(h<12?"AM":"PM")}
function ov(k,s,l){const R=new Date(k+"T00:00").getDay()===5?[[480,630],[630,735],[885,1020]]:[[480,630],[630,780],[840,1020]];return tm(l.ts)<R[s][1]&&tm(l.te)>R[s][0]}
function isPub(k){return Object.values(S.pubs||{}).some(p=>k>=p.from&&k<=p.to)}
function pubLabel(p){return p.from.slice(0,7)===p.to.slice(0,7)?MONL(p.from.slice(0,7)):fd(p.from)+" - "+fd(p.to)}
function enterView(id){const p=((VIEW?LIVE:S).pubs||{})[id];if(!p)return;if(!VIEW)LIVE=S;const v=JSON.parse(JSON.stringify(p.d));v.from=p.from;v.to=p.to;v.month=p.from.slice(0,7);v.pubs=LIVE.pubs;v.pw=LIVE.pw;v.exMax=LIVE.exMax;v.showStats=LIVE.showStats;v.man=v.man||{};v.wk=v.wk||{};v.leaves=v.leaves||[];VIEW=id;S=v;sumSel="";lockUI();render()}
function exitView(){if(!VIEW)return;S=LIVE;LIVE=null;VIEW="";sumSel="";lockUI();render()}
function autoView(){const p=Object.values(S.pubs||{}).find(q=>q.from===P0()&&q.to===P1());if(p)enterView(p.id)}
function publish(){if(VIEW||RO)return;const f=P0(),t=P1(),ks=Object.keys(S.plan).filter(k=>k>=f&&k<=t);
 if(!ks.length){note("Nothing to publish for this period.");return}
 if(Object.values(S.pubs||{}).some(p=>p.from<=t&&p.to>=f)){note("This period overlaps a jadual that is already published.");return}
 const d={roles:S.roles,staff:S.staff,hol:S.hol,holn:S.holn,leaves:S.leaves.filter(l=>l.f<=t&&(l.t||l.f)>=f),notes:S.notes,prep:S.prep,chk:S.chk,col:S.col,title:S.title,plan:{},man:{},wk:{}};
 ks.forEach(k=>{d.plan[k]=S.plan[k];if(S.man&&S.man[k])d.man[k]=S.man[k]});
 Object.keys(S.wk||{}).forEach(w=>{if(w>=wkey(f)&&w<=t)d.wk[w]=S.wk[w]});
 const id=f+"_"+t;S.pubs=S.pubs||{};S.pubs[id]={id,from:f,to:t,at:Date.now(),d:JSON.parse(JSON.stringify(d))};
 save();note("Published. Now press Download updated page and replace the file on your web host, so staff see it.");enterView(id)}
function pubOff(del){if(!VIEW||RO)return;const id=VIEW,p=LIVE.pubs[id];S=LIVE;LIVE=null;VIEW="";
 if(del&&p){Object.keys(S.plan).forEach(k=>{if(k>=p.from&&k<=p.to)delete S.plan[k]});Object.keys(S.wk||{}).forEach(w=>{if(w>=wkey(p.from)&&w<=p.to)delete S.wk[w]});Object.keys(S.man||{}).forEach(k=>{if(k>=p.from&&k<=p.to)delete S.man[k]})}
 delete S.pubs[id];unp=0;note(del?"Published jadual deleted.":"Unpublished. You can edit this jadual again.");save();lockUI();render()}
function unpublish(del){if(!VIEW||RO)return;const m=del?"delpub":"unpub";
 if(S.pw){openPw(m);return}
 if(unp!==m){unp=m;note(del?"Select Delete again to confirm. This removes the published jadual and its schedule.":"Select Unpublish to edit again to confirm. The jadual will become editable.");setTimeout(()=>{unp=0},6000);return}
 pubOff(del)}
$("pb").onchange=()=>{const v=$("pb").value;if(v)enterView(v);else exitView()};
function downloadPage(){const L=VIEW?LIVE:S,el=document.getElementById("jktpl");
 if(!el||!el.textContent){note("This copy of the page can\u2019t build the file.");return}
 if(!L.pw){note("Set a password first, so staff only see the published jadual.");return}
 if(!Object.keys(L.pubs||{}).length){note("Publish at least one jadual first.");return}
 const o=Object.assign({},L);o.plan={};o.man={};o.wk={};o.leaves=[];
 const RS="</scr"+"ipt",ES="<\\/scr"+"ipt",T=el.textContent.split(ES).join(RS),mk="<div id=\"jk-"+"slot\" hidden></div>",
 seed=JSON.stringify(o).split("<").join("\\u003c"),
 tpl="<scr"+"ipt type=\"text/plain\" id=\"jktpl\">"+T.split(RS).join(ES)+RS+">",
 html=T.replace("__JK_"+"ED__",()=>seed).replace(mk,()=>tpl);
 saveFile("index.html",html,"Saved index.html. Replace the file on your web host with it so staff see the update.")}
$("vf").onclick=downloadPage;
$("usm").onclick=()=>{note("");openPw("sum")};
$("ss").onchange=()=>{const L=VIEW?LIVE:S;L.showStats=S.showStats=$("ss").checked;saveLive();render()};
$("pub").onclick=publish;$("unp").onclick=()=>unpublish(false);$("dpb").onclick=()=>unpublish(true);
function renameStaff(i,nn){const p=S.staff[i],old=p.n;if(!nn||nn===old||S.staff.some(x=>x.n===nn)){render();return}
 p.n=nn;Object.values(S.plan).forEach(day=>day.forEach(ss=>{for(const r in ss)ss[r]=ss[r].map(x=>x===old?nn:x)}));
 S.leaves.forEach(l=>{if(l.n===old)l.n=nn});[S.man,S.wk].forEach(m=>Object.values(m||{}).forEach(o=>{for(const r in o)if(o[r]===old)o[r]=nn}));render()}
$("nt").onchange=()=>{S.notes=$("nt").value;render()};$("sp").onchange=()=>{S.prep=$("sp").value;render()};$("sc").onchange=()=>{S.chk=$("sc").value;render()};
$("l1").onchange=()=>{S.col=Object.assign(C(),{lc1:$("l1").value});render()};$("l2").onchange=()=>{S.col=Object.assign(C(),{lc2:$("l2").value});render()};
$("pdf").onclick=()=>{
 if(!window.jspdf||!window.jspdf.jsPDF){note("PDF export is still loading. Try again in a moment.");return}
 const doc=new window.jspdf.jsPDF({orientation:"landscape",unit:"mm",format:"a4"});
 if(!doc.autoTable){note("PDF export is still loading. Try again in a moment.");return}
 const hd=S.col?hx(C().head):[217,217,217],dy=S.col?hx(C().day):[255,255,255];
 const body=build(false).map(r=>r.map(c=>({content:c.t,lcs:c.lcs,rowSpan:c.rs||1,colSpan:c.cs||1,styles:Object.assign({fillColor:hx(c.z?C().z2:C().z1),lineWidth:c.ds?{top:.7,right:.15,bottom:.15,left:.15}:.15},(c.c||"").startsWith("dy")?{fontStyle:"bold"}:{},c.c==="hl"?{fontStyle:"bold",fontSize:9}:{},c.col?{fillColor:hx(c.col).map(v=>Math.round(v*.35+166))}:{})})));
 doc.setFontSize(11);doc.setFont(undefined,"bold");doc.text(title(),148.5,9,{align:"center"});
 doc.autoTable({head:[hdrs()],body,startY:13,theme:"grid",styles:{fontSize:5.5,cellPadding:.7,halign:"center",valign:"middle",lineColor:[40,40,40],lineWidth:.15,textColor:0,overflow:"linebreak"},headStyles:{fillColor:hd,textColor:S.col?tcr(C().head):0},margin:{left:5,right:5,top:8,bottom:8},
  didParseCell:d=>{const r=d.cell.raw;if(d.section==="body"&&r&&r.lcs&&d.cell.getTextPos&&d.cell.text.some(t=>r.lcs[t.replace(/\/\s*$/,"").trim()]))d.cell.styles.textColor=d.cell.styles.fillColor},
  didDrawCell:d=>{try{const r=d.cell.raw;if(d.section!=="body"||!r||!r.lcs||!d.cell.text.some(t=>r.lcs[t.replace(/\/\s*$/,"").trim()]))return;
   const p=d.cell.getTextPos(),fs=d.cell.styles.fontSize||5.5,lh=fs*(d.doc.getLineHeightFactor?d.doc.getLineHeightFactor():1.15)/d.doc.internal.scaleFactor;
   d.doc.setFontSize(fs);d.doc.setFont(undefined,d.cell.styles.fontStyle||"normal");
   d.cell.text.forEach((t,i)=>{const c=r.lcs[t.replace(/\/\s*$/,"").trim()];d.doc.setTextColor(...(c?hx(c):[0,0,0]));d.doc.text(t,p.x,p.y+i*lh,{align:"center",baseline:"top"})});d.doc.setTextColor(0)}catch(e){}}});
 let y=doc.lastAutoTable.finalY+5;doc.setFont(undefined,"normal");doc.setFontSize(7);
 ["PH:",...hsl().map(k=>fd(k)+" - "+holName(k)),"","Catatan:",...notesArr()].flatMap(t=>doc.splitTextToSize(t,280)).forEach(t=>{if(y>200){doc.addPage();y=12}doc.text(t,8,y);y+=3.4});
 if(y>180){doc.addPage();y=14}y+=8;
 [[70,"Disediakan oleh",S.prep],[220,"Disemak & Disahkan oleh",S.chk]].forEach(([x,t,n])=>{doc.text(t,x,y,{align:"center"});doc.text(".............................................",x,y+14,{align:"center"});doc.text(sigA(n),x,y+18,{align:"center"})});
 sumBlocks().forEach(b=>{doc.addPage();doc.setFontSize(11);doc.text("Role rotation summary: "+b.t,148.5,9,{align:"center"});
  doc.autoTable({head:[b.head],body:b.body,startY:13,theme:"grid",styles:{fontSize:7,cellPadding:1,textColor:20},headStyles:{fillColor:[225,231,230],textColor:20},margin:{left:6,right:6}})});
 saveFile("jadual-kaunter-"+S.month+".pdf",doc.output("arraybuffer"))};
$("xl").onclick=()=>{
 if(!window.XLSX){note("Excel export is still loading. Try again in a moment.");return}
 const H=hdrs(),aoa=[[title()],[],H],mg=[{s:{r:0,c:0},e:{r:0,c:H.length-1}}];let occ=[];
 build(false).forEach((r,ri)=>{const row=[],prev=occ.slice(),news=[];let c=0;
  r.forEach(cell=>{while(prev[c]>0)c++;row[c]=(cell.t||"").replace(/\n/g," ");const rs=cell.rs||1,cs=cell.cs||1;if(rs>1||cs>1)mg.push({s:{r:3+ri,c},e:{r:3+ri+rs-1,c:c+cs-1}});for(let i=0;i<cs;i++)news.push([c+i,rs-1]);c+=cs});
  occ=prev.map(v=>v>0?v-1:0);news.forEach(([i,v])=>{occ[i]=v});aoa.push(Array.from(row,x=>x===undefined?"":x))});
 aoa.push([],["PH:"],...hsl().map(k=>[fd(k)+" - "+holName(k)]),[],["Catatan:"],...notesArr().map(x=>[x]),[],["Disediakan oleh","","","","Disemak & Disahkan oleh"],[],...sigRows());
 const ws=XLSX.utils.aoa_to_sheet(aoa),wb=XLSX.utils.book_new();ws["!merges"]=mg;ws["!cols"]=H.map((h,i)=>({wch:i<2?10:i===2?20:18}));
 XLSX.utils.book_append_sheet(wb,ws,"Jadual");
 const sa=[];sumBlocks().forEach(b=>{sa.push(["Role rotation summary: "+b.t],b.head,...b.body,[])});
 if(sa.length)XLSX.utils.book_append_sheet(wb,XLSX.utils.aoa_to_sheet(sa),"Summary");
 saveFile("jadual-kaunter-"+S.month+".xlsx",XLSX.write(wb,{bookType:"xlsx",type:"array"}),"Saved. To use it in Google Sheets, choose File > Import > Upload.")};
$("csv").onclick=()=>{const L=[hdrs()],mgd=ro=>ro.wk||ro.mo;
 daysAll().forEach(k=>{const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,h=isHol(k),X=lv2(k);
  for(let s=0;s<3;s++)L.push([s?"":DN[dt.getDay()],s?"":dt.getDate()+"/"+(dt.getMonth()+1),T[s],...S.roles.map((ro,i)=>h?(!s&&!i?holName(k).toUpperCase():""):((mgd(ro)&&s)?"":ctext(k,mgd(ro)?(ro.s[0]||0):s,ro)).replace(/\n/g," ")),h||s?"":X.a.join("; "),h?"":X.o[s].join("; ")])});
 saveFile("jadual-kaunter-"+S.month+".csv","\ufeff"+L.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(",")).join("\n"))};
$("df").value=`${S.month}-01`;
$("ti").value=S.title===undefined?"JADUAL KAUNTER DI FARMASI KK BANDAR KOTA TINGGI":S.title;
$("ti").onchange=()=>{S.title=$("ti").value;save()};
function MONL(m){return MON[+m.slice(5)-1]+" "+m.slice(0,4)}
function stats(m){const c={};S.staff.forEach(p=>c[p.n]={t:0});
 for(const k in S.plan){if(m!=="all"&&k.slice(0,7)!==m)continue;
  S.plan[k].forEach(ss=>{for(const r in ss)(S.roles.some(q=>q.id===r&&q.mo)?[]:ss[r]).forEach(n=>{if(c[n]){c[n][r]=(c[n][r]||0)+1;c[n].t++}})})}
 return c}
function sumBlocks(){if(hideSt())return [];const ms=[...new Set(Object.keys(S.plan).map(k=>k.slice(0,7)))].sort();if(ms.length>1)ms.push("all");
 return ms.map(m=>{const c=stats(m);return {t:m==="all"?"All months combined":MONL(m),head:["Staff",...S.roles.filter(r=>!r.mo).map(r=>r.n),"Total"],
  body:S.staff.map(p=>{const t=c[p.n].t;return [p.n,...S.roles.filter(r=>!r.mo).map(r=>p.no[r.id]||!r.c?"–":(t?Math.round((c[p.n][r.id]||0)/t*100):0)+"% ("+(c[p.n][r.id]||0)+")"),t]})}})}
$("sw").onchange=()=>{sumSel=$("sw").value;render()};
const sha=async s=>[...new Uint8Array(await crypto.subtle.digest("SHA-256",new TextEncoder().encode("jk|"+s)))].map(x=>x.toString(16).padStart(2,"0")).join("");
const lockUI=()=>{if(RO)locked=true;document.body.classList.toggle("lk",locked||!!VIEW);$("lock").hidden=RO;$("lock").textContent=!S.pw?"Set password":locked?"Unlock editing":"Lock editing";$("pwc").hidden=$("pwr").hidden=RO||!!VIEW||!(S.pw&&!locked);$("lkn").hidden=!(locked||VIEW);$("lkn").textContent=VIEW?"Published jadual ("+pubLabel(S.pubs[VIEW])+"). This version is fixed.":RO?"View only. This schedule is shared by its owner.":"Editing is locked. You can view and export only.";$("unp").hidden=$("dpb").hidden=!(VIEW&&!RO&&!locked);$("vf").hidden=$("ssl").hidden=RO||locked;$("usm").hidden=!(hideSt()&&S.pw)};
let pm="";
const openPw=m=>{pm=m;$("pwb").hidden=false;$("pw1").value=$("pw2").value="";$("pw1").placeholder=m==="unlock"||m==="unpub"||m==="delpub"||m==="sum"?"Password":m==="remove"?"Current password":"New password";$("pw2").hidden=!(m==="set"||m==="change");$("pwok").textContent={set:"Save password",change:"Save password",unlock:"Unlock",unpub:"Unpublish",delpub:"Delete",sum:"Show summary",remove:"Remove password"}[m];$("pw1").focus()};
$("lock").onclick=()=>{if(RO)return;note("");if(!S.pw)openPw("set");else if(locked)openPw("unlock");else{locked=true;lockUI();render()}};
$("pwc").onclick=()=>openPw("change");$("pwr").onclick=()=>openPw("remove");$("pwx").onclick=()=>{$("pwb").hidden=true};
$("pwok").onclick=async()=>{const a=$("pw1").value;if(!a){note("Enter a password.");return}
 try{
  if(pm==="set"||pm==="change"){if(a.length<4){note("Use at least 4 characters.");return}if(a!==$("pw2").value){note("The two passwords don’t match.");return}{const T=VIEW?LIVE:S;T.pw=S.pw=await sha(a)}if(pm==="set")locked=true;note("Password saved.")}
  else{if(await sha(a)!==S.pw){note("Wrong password.");return}if(pm==="unlock")locked=false;else if(pm==="sum"){sumOpen=true}else if(pm==="unpub"||pm==="delpub"){pubOff(pm==="delpub")}else{delete S.pw;if(VIEW)delete LIVE.pw;locked=false}note(pm==="unlock"?"Editing unlocked.":pm==="remove"?"Password removed.":pm==="sum"?"Summary unlocked for this visit.":pm==="delpub"?"Published jadual deleted.":"Unpublished. You can edit this jadual again.")}
 }catch(e){note("Passwords can’t be used in this view.");return}
 $("pwb").hidden=true;saveLive();if(pm==="unlock"&&VIEW){exitView();return}lockUI();render()};
["pw1","pw2"].forEach(i=>$(i).addEventListener("keydown",e=>{if(e.key==="Enter")$("pwok").click()}));
[$("cal"),$("ln"),$("sm"),$("rl"),$("dr"),$("cd"),$("nt")].forEach(e=>e.closest(".c").classList.add("ed"));
["regen","dirty","pub"].forEach(i=>$(i).classList.add("ed"));$("ti").closest("label").classList.add("ed");
lockUI();
$("lf").value=`${S.month}-01`;
if(mig)genAll();
render();
function prune(){const src=VIEW?LIVE:S,o=Object.assign({},src),cut=key(new Date(Date.now()-400*864e5));o.plan={};Object.keys(src.plan).forEach(k=>{if(k>=cut)o.plan[k]=src.plan[k]});return o}
function pushRemote(){if(!DOC||RO)return;clearTimeout(wTimer);wTimer=setTimeout(async()=>{
 if(busy){pushRemote();return}
 const j=JSON.stringify(prune());if(j===remoteSig)return;if(j.length>250000){note("Shared storage is almost full. Unpublish an old jadual to free space.");return}busy=true;remoteSig=j;
 try{await DOC.set({json:j})}catch(e){remoteSig="";if(e&&e.code==="invalid_argument"){RO=true;lockUI();render();note("View only: you can’t save changes to the shared schedule.")}else note("Could not save to the shared schedule ("+((e&&e.code)||"error")+").")}
 busy=false},900)}
function adopt(j){let x;try{x=JSON.parse(j)}catch(e){return}if(!x||!x.roles||!x.staff||!x.plan)return;remoteSig=j;x.pubs=x.pubs||{};const m5=mig5(x);if(VIEW){LIVE=x;if(x.pubs[VIEW])S.pubs=x.pubs;else{S=x;LIVE=null;VIEW=""}}else{S=x;if(m5&&!RO)genAll()}locked=RO||!!x.pw;if(RO&&!VIEW){const l=Object.values(x.pubs).sort((a,b)=>b.from.localeCompare(a.from))[0];if(l){enterView(l.id);return}}lockUI();render()}
["mo","yr","ps","pe"].forEach(i=>$(i).closest("label").classList.add("ed"));
(async()=>{try{
 if(!window.claude||!claude.use)return;
 const [db,user]=await Promise.all([claude.use("db"),claude.use("user")]);
 if(!db)return;
 if(user&&(await user.canEdit())===false)RO=true;
 DOC=db.doc("app/state");
 const snap=await DOC.get();
 if(snap.exists&&snap.data().json)adopt(snap.data().json);else if(!RO)pushRemote();
 if(RO){lockUI();render()}
 DOC.onSnapshot(s=>{if(s.exists&&s.data().json&&s.data().json!==remoteSig)adopt(s.data().json)},()=>{});
}catch(e){}})();
})();
<\/script>
</body>
</html>
</script>
<script>
(function(){
const EDSEED={"month": "2026-01", "hol": "2026-01-22,2026-12-25,2027-01-22", "staff": [{"n": "Ainul", "no": {}}, {"n": "Safwanah", "no": {}}, {"n": "Farahin", "no": {}}, {"n": "Lai", "no": {}}, {"n": "Faiz", "no": {}, "nf": 1}, {"n": "Husna", "no": {}}, {"n": "Faridah", "no": {}, "only": "r6"}, {"n": "Christine", "no": {}}, {"n": "Sim", "no": {}}, {"n": "Yvonne", "no": {}}, {"n": "Balqis", "no": {}}], "roles": [{"id": "r1", "n": "Register", "c": 0, "s": [0, 1, 2], "st": 0, "fx": "PPF", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 0}, {"id": "r2", "n": "Screening & Transcribe", "c": 3, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 3, "mn": 2, "ex": 0, "area": "B", "ov": 0, "mo": 0}, {"id": "r3", "n": "Filling & Labelling", "c": 2, "s": [0, 1, 2], "st": 0, "fx": "PPF", "pr": 5, "mn": 0, "ex": 1, "area": "B", "ov": 0, "mo": 0}, {"id": "r4", "n": "CQDC & Time Keeper", "c": 1, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 2, "mn": 1, "ex": 0, "area": "A", "ov": 0, "mo": 0}, {"id": "r5", "n": "Dispensing", "c": 2, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 1, "mn": 2, "ex": 0, "area": "A", "ov": 0, "mo": 0, "ow": 1}, {"id": "r6", "n": "Runner", "c": 2, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 5, "mn": 0, "ex": 1, "area": "B", "ov": 0, "mo": 0}, {"id": "r7", "n": "DMTAC (9.30AM-4PM)", "c": 1, "s": [0, 1, 2], "st": 1, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 1}, {"id": "r8", "n": "METHADONE (8AM-9.30AM)", "c": 1, "s": [0], "st": 0, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 1}, {"id": "r9", "n": "LUNCH CALL (1PM-2PM)", "c": 1, "s": [1, 2], "st": 0, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 1, "lb": {"1": "LC1", "2": "LC2"}, "mo": 0}, {"id": "r10", "n": "Suhu & Return Med", "c": 1, "s": [2], "st": 0, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 0, "wk": 1}], "leaves": [], "plan": {}, "exMax": 2, "man": {}, "v2": 1, "v3": 1, "v4": 1, "holn": {"2026-12-25": "Hari Krismas", "2027-01-22": "Hari Thaipusam", "2026-01-22": "Thaipusam"}, "notes": "Staf DMTAC boleh membantu sebagai RUNNER jika tiada sesi DMTAC dijalankan\nStaf Metadon boleh membantu di kaunter sebaik sahaja selesai sesi pendispensan metadon\nSekiranya ada staf yang kursus/mesyuarat/program/CR/EL/MC, tugasan staf tersebut akan digantikan dengan staf lain\nSetiap kali pertukaran shift, sanitasi kaunter dan ruang kerja hendaklah dilakukan\nStaf LC1 akan berehat jam 12-1petang, dan LC2 akan berehat jam 2-3petang. Tugasan akan digantikan oleh RUNNER.\nRETURN MED bertanggungjawab meletakkan semula semua ubat yang ditolak pesakit ke kaunter dan memastikan tong ubat dikosongkan setiap Jumaat 5 petang\nLUNCH CALL pada hari Jumaat adalah secara standby sehingga semua pesakit di klinik selesai pada sesi pagi.\nPF DISPENSING sesi petang dikehendaki bertugas sehingga selesai pendispensan semua pesakit baharu. Tempoh bertugas selepas waktu kerja rasmi adalah layak untuk tuntutan Off Hours dengan kelulusan Pegawai Farmasi Y/M.\nBagi sebarang rujukan \"PPF\", sila rujuk Jadual PPF.", "prep": "YVONNE WONG BIK YA", "chk": "FARIDAH BINTI MOHD YUNOS", "wk": {}, "from": "", "to": "", "pw": "4828352544eaa4318f3a97716b5bb642379ab9dfec925b51a13a05924eca745c", "pubs": {"2026-01-01_2026-01-31": {"id": "2026-01-01_2026-01-31", "from": "2026-01-01", "to": "2026-01-31", "at": 1796533868602, "d": {"roles": [{"id": "r1", "n": "Register", "c": 0, "s": [0, 1, 2], "st": 0, "fx": "PPF", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 0}, {"id": "r2", "n": "Screening & Transcribe", "c": 3, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 3, "mn": 2, "ex": 0, "area": "B", "ov": 0, "mo": 0}, {"id": "r3", "n": "Filling & Labelling", "c": 2, "s": [0, 1, 2], "st": 0, "fx": "PPF", "pr": 5, "mn": 0, "ex": 1, "area": "B", "ov": 0, "mo": 0}, {"id": "r4", "n": "CQDC & Time Keeper", "c": 1, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 2, "mn": 1, "ex": 0, "area": "A", "ov": 0, "mo": 0}, {"id": "r5", "n": "Dispensing", "c": 2, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 1, "mn": 2, "ex": 0, "area": "A", "ov": 0, "mo": 0, "ow": 1}, {"id": "r6", "n": "Runner", "c": 2, "s": [0, 1, 2], "st": 0, "fx": "", "pr": 5, "mn": 0, "ex": 1, "area": "B", "ov": 0, "mo": 0}, {"id": "r7", "n": "DMTAC (9.30AM-4PM)", "c": 1, "s": [0, 1, 2], "st": 1, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 1}, {"id": "r8", "n": "METHADONE (8AM-9.30AM)", "c": 1, "s": [0], "st": 0, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 1}, {"id": "r9", "n": "LUNCH CALL (1PM-2PM)", "c": 1, "s": [1, 2], "st": 0, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 1, "lb": {"1": "LC1", "2": "LC2"}, "mo": 0}, {"id": "r10", "n": "Suhu & Return Med", "c": 1, "s": [2], "st": 0, "fx": "", "pr": 4, "mn": 0, "ex": 0, "area": "", "ov": 0, "mo": 0, "wk": 1}], "staff": [{"n": "Ainul", "no": {}}, {"n": "Safwanah", "no": {}}, {"n": "Farahin", "no": {}}, {"n": "Lai", "no": {}}, {"n": "Faiz", "no": {}, "nf": 1}, {"n": "Husna", "no": {}}, {"n": "Faridah", "no": {}, "only": "r6"}, {"n": "Christine", "no": {}}, {"n": "Sim", "no": {}}, {"n": "Yvonne", "no": {}}, {"n": "Balqis", "no": {}}], "hol": "2026-01-22,2026-12-25,2027-01-22", "holn": {"2026-12-25": "Hari Krismas", "2027-01-22": "Hari Thaipusam", "2026-01-22": "Thaipusam"}, "leaves": [], "notes": "Staf DMTAC boleh membantu sebagai RUNNER jika tiada sesi DMTAC dijalankan\nStaf Metadon boleh membantu di kaunter sebaik sahaja selesai sesi pendispensan metadon\nSekiranya ada staf yang kursus/mesyuarat/program/CR/EL/MC, tugasan staf tersebut akan digantikan dengan staf lain\nSetiap kali pertukaran shift, sanitasi kaunter dan ruang kerja hendaklah dilakukan\nStaf LC1 akan berehat jam 12-1petang, dan LC2 akan berehat jam 2-3petang. Tugasan akan digantikan oleh RUNNER.\nRETURN MED bertanggungjawab meletakkan semula semua ubat yang ditolak pesakit ke kaunter dan memastikan tong ubat dikosongkan setiap Jumaat 5 petang\nLUNCH CALL pada hari Jumaat adalah secara standby sehingga semua pesakit di klinik selesai pada sesi pagi.\nPF DISPENSING sesi petang dikehendaki bertugas sehingga selesai pendispensan semua pesakit baharu. Tempoh bertugas selepas waktu kerja rasmi adalah layak untuk tuntutan Off Hours dengan kelulusan Pegawai Farmasi Y/M.\nBagi sebarang rujukan \"PPF\", sila rujuk Jadual PPF.", "prep": "YVONNE WONG BIK YA", "chk": "FARIDAH BINTI MOHD YUNOS", "plan": {"2026-01-01": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Yvonne", "Balqis"], "r4": ["Husna"], "r2": ["Faiz", "Sim", "Lai"], "r3": ["Farahin"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Sim", "Ainul"], "r4": ["Safwanah"], "r2": ["Husna", "Yvonne", "Christine"], "r3": ["Balqis"], "r9": ["Christine"]}, {"r7": [""], "r10": ["Christine"], "r6": ["Faridah"], "r5": ["Faiz", "Lai"], "r4": ["Farahin"], "r2": ["Balqis", "Safwanah", "Ainul"], "r3": ["Sim"], "r9": ["Ainul"]}], "2026-01-02": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Safwanah", "Husna"], "r4": ["Yvonne"], "r2": ["Farahin", "Lai", "Faiz"], "r3": ["Christine"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Farahin", "Christine"], "r4": ["Lai"], "r2": ["Safwanah", "Ainul", "Husna"], "r3": ["Yvonne"], "r9": ["Safwanah"]}, {"r7": [""], "r10": ["Christine"], "r6": ["Faridah"], "r5": ["Balqis", "Yvonne"], "r4": ["Faiz"], "r2": ["Sim", "Farahin", "Lai"], "r3": ["Ainul"], "r9": ["Farahin"]}], "2026-01-05": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Ainul", "Safwanah"], "r4": ["Sim"], "r2": ["Balqis", "Yvonne", "Christine"], "r3": ["Husna"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Sim", "Faiz"], "r4": ["Balqis"], "r2": ["Husna", "Ainul", "Safwanah"], "r3": ["Lai"], "r9": ["Husna"]}, {"r7": [""], "r10": ["Husna"], "r6": ["Faridah", "Yvonne"], "r5": ["Lai", "Farahin"], "r4": ["Christine"], "r2": ["Faiz", "Sim", "Balqis"], "r9": ["Faiz"]}], "2026-01-06": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Husna", "Safwanah"], "r4": ["Ainul"], "r2": ["Farahin", "Christine", "Lai"], "r3": ["Faiz"]}, {"r7": [""], "r6": ["Faridah", "Balqis"], "r5": ["Christine", "Farahin"], "r4": ["Lai"], "r2": ["Yvonne", "Faiz", "Safwanah"], "r9": ["Balqis"]}, {"r7": [""], "r10": ["Husna"], "r6": ["Faridah", "Lai"], "r5": ["Balqis", "Sim"], "r4": ["Yvonne"], "r2": ["Ainul", "Farahin", "Christine"], "r9": ["Sim"]}], "2026-01-07": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Faiz", "Ainul"], "r4": ["Farahin"], "r2": ["Yvonne", "Sim", "Balqis"], "r3": ["Safwanah"]}, {"r7": [""], "r6": ["Faridah", "Ainul"], "r5": ["Yvonne", "Lai"], "r4": ["Sim"], "r2": ["Husna", "Faiz", "Safwanah"], "r9": ["Lai"]}, {"r7": [""], "r10": ["Husna"], "r6": ["Faridah", "Sim"], "r5": ["Christine", "Safwanah"], "r4": ["Ainul"], "r2": ["Yvonne", "Farahin", "Lai"], "r9": ["Yvonne"]}], "2026-01-08": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Farahin"], "r5": ["Husna", "Faiz"], "r4": ["Balqis"], "r2": ["Christine", "Ainul", "Safwanah"]}, {"r7": [""], "r6": ["Faridah", "Faiz"], "r5": ["Sim", "Christine"], "r4": ["Safwanah"], "r2": ["Balqis", "Husna", "Farahin"], "r9": ["Balqis"]}, {"r7": [""], "r10": ["Husna"], "r6": ["Faridah", "Safwanah"], "r5": ["Ainul", "Yvonne"], "r4": ["Faiz"], "r2": ["Sim", "Christine", "Lai"], "r9": ["Lai"]}], "2026-01-09": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Husna"], "r5": ["Balqis", "Farahin"], "r4": ["Christine"], "r2": ["Yvonne", "Ainul", "Faiz"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Lai", "Husna"], "r4": ["Ainul"], "r2": ["Sim", "Balqis", "Christine"], "r3": ["Farahin"], "r9": ["Sim"]}, {"r7": [""], "r10": ["Husna"], "r6": ["Faridah"], "r5": ["Faiz", "Sim"], "r4": ["Farahin"], "r2": ["Yvonne", "Safwanah", "Lai"], "r3": ["Ainul"], "r9": ["Safwanah"]}], "2026-01-12": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Christine"], "r5": ["Yvonne", "Balqis"], "r4": ["Husna"], "r2": ["Farahin", "Faiz", "Sim"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Farahin", "Christine"], "r4": ["Faiz"], "r2": ["Husna", "Balqis", "Ainul"], "r3": ["Yvonne"], "r9": ["Farahin"]}, {"r7": [""], "r10": ["Sim"], "r6": ["Faridah", "Farahin"], "r5": ["Safwanah", "Ainul"], "r4": ["Lai"], "r2": ["Yvonne", "Faiz", "Christine"], "r9": ["Faiz"]}], "2026-01-13": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Husna", "Balqis"], "r4": ["Yvonne"], "r2": ["Ainul", "Lai", "Safwanah"], "r3": ["Sim"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Lai", "Safwanah"], "r4": ["Sim"], "r2": ["Husna", "Farahin", "Balqis"], "r3": ["Christine"], "r9": ["Husna"]}, {"r7": [""], "r10": ["Sim"], "r6": ["Faridah"], "r5": ["Yvonne", "Christine"], "r4": ["Balqis"], "r2": ["Safwanah", "Ainul", "Faiz"], "r3": ["Lai"], "r9": ["Ainul"]}], "2026-01-14": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Lai", "Faiz"], "r4": ["Safwanah"], "r2": ["Sim", "Husna", "Yvonne"], "r3": ["Balqis"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Farahin", "Ainul"], "r4": ["Christine"], "r2": ["Balqis", "Lai", "Safwanah"], "r3": ["Faiz"], "r9": ["Lai"]}, {"r7": [""], "r10": ["Sim"], "r6": ["Faridah", "Yvonne"], "r5": ["Husna", "Lai"], "r4": ["Balqis"], "r2": ["Farahin", "Christine", "Faiz"], "r9": ["Christine"]}], "2026-01-15": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Sim", "Ainul"], "r4": ["Farahin"], "r2": ["Husna", "Lai", "Balqis"], "r3": ["Safwanah"]}, {"r7": [""], "r6": ["Faridah", "Faiz"], "r5": ["Yvonne", "Safwanah"], "r4": ["Husna"], "r2": ["Sim", "Farahin", "Christine"], "r9": ["Yvonne"]}, {"r7": [""], "r10": ["Sim"], "r6": ["Faridah", "Lai"], "r5": ["Faiz", "Balqis"], "r4": ["Ainul"], "r2": ["Yvonne", "Husna", "Safwanah"], "r9": ["Faiz"]}], "2026-01-16": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Farahin", "Christine"], "r4": ["Yvonne"], "r2": ["Ainul", "Sim", "Balqis"], "r3": ["Faiz"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Sim", "Husna"], "r4": ["Safwanah"], "r2": ["Christine", "Faiz", "Yvonne"], "r3": ["Lai"], "r9": ["Sim"]}, {"r7": [""], "r10": ["Sim"], "r6": ["Faridah", "Christine"], "r5": ["Farahin", "Ainul"], "r4": ["Lai"], "r2": ["Husna", "Balqis", "Safwanah"], "r9": ["Ainul"]}], "2026-01-19": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Sim"], "r5": ["Safwanah", "Balqis"], "r4": ["Husna"], "r2": ["Ainul", "Farahin", "Lai"]}, {"r7": [""], "r6": ["Faridah", "Balqis"], "r5": ["Yvonne", "Faiz"], "r4": ["Sim"], "r2": ["Christine", "Husna", "Safwanah"], "r9": ["Yvonne"]}, {"r7": [""], "r10": ["Yvonne"], "r6": ["Faridah"], "r5": ["Lai", "Christine"], "r4": ["Farahin"], "r2": ["Sim", "Ainul", "Faiz"], "r3": ["Husna"], "r9": ["Christine"]}], "2026-01-20": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Safwanah"], "r5": ["Husna", "Sim"], "r4": ["Faiz"], "r2": ["Farahin", "Yvonne", "Lai"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Ainul", "Balqis"], "r4": ["Christine"], "r2": ["Sim", "Faiz", "Husna"], "r3": ["Farahin"], "r9": ["Balqis"]}, {"r7": [""], "r10": ["Yvonne"], "r6": ["Faridah", "Husna"], "r5": ["Farahin", "Safwanah"], "r4": ["Lai"], "r2": ["Ainul", "Balqis", "Christine"], "r9": ["Safwanah"]}], "2026-01-21": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Faiz", "Yvonne"], "r4": ["Ainul"], "r2": ["Lai", "Farahin", "Sim"], "r3": ["Safwanah"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Lai", "Christine"], "r4": ["Balqis"], "r2": ["Yvonne", "Safwanah", "Ainul"], "r3": ["Husna"], "r9": ["Lai"]}, {"r7": [""], "r10": ["Yvonne"], "r6": ["Faridah"], "r5": ["Sim", "Husna"], "r4": ["Faiz"], "r2": ["Farahin", "Balqis", "Lai"], "r3": ["Christine"], "r9": ["Farahin"]}], "2026-01-23": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Husna"], "r5": ["Ainul", "Safwanah"], "r4": ["Christine"], "r2": ["Faiz", "Yvonne", "Sim"]}, {"r7": [""], "r6": ["Faridah", "Ainul"], "r5": ["Balqis", "Faiz"], "r4": ["Yvonne"], "r2": ["Christine", "Husna", "Farahin"], "r9": ["Husna"]}, {"r7": [""], "r10": ["Yvonne"], "r6": ["Faridah", "Farahin"], "r5": ["Ainul", "Balqis"], "r4": ["Safwanah"], "r2": ["Lai", "Faiz", "Sim"], "r9": ["Farahin"]}], "2026-01-26": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Christine", "Lai"], "r4": ["Sim"], "r2": ["Safwanah", "Balqis", "Ainul"], "r3": ["Yvonne"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Farahin", "Yvonne"], "r4": ["Husna"], "r2": ["Christine", "Faiz", "Lai"], "r3": ["Sim"], "r9": ["Christine"]}, {"r7": [""], "r10": ["Ainul"], "r6": ["Faridah", "Lai"], "r5": ["Sim", "Husna"], "r4": ["Balqis"], "r2": ["Yvonne", "Safwanah", "Farahin"], "r9": ["Sim"]}], "2026-01-27": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Sim"], "r5": ["Faiz", "Safwanah"], "r4": ["Ainul"], "r2": ["Husna", "Balqis", "Christine"]}, {"r7": [""], "r6": ["Faridah", "Faiz"], "r5": ["Lai", "Yvonne"], "r4": ["Farahin"], "r2": ["Ainul", "Sim", "Safwanah"], "r9": ["Ainul"]}, {"r7": [""], "r10": ["Ainul"], "r6": ["Faridah"], "r5": ["Christine", "Farahin"], "r4": ["Faiz"], "r2": ["Yvonne", "Husna", "Balqis"], "r3": ["Lai"], "r9": ["Husna"]}], "2026-01-28": [{"r7": [""], "r8": [""], "r6": ["Faridah"], "r5": ["Husna", "Sim"], "r4": ["Safwanah"], "r2": ["Faiz", "Farahin", "Christine"], "r3": ["Ainul"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Balqis", "Safwanah"], "r4": ["Christine"], "r2": ["Lai", "Ainul", "Yvonne"], "r3": ["Husna"], "r9": ["Yvonne"]}, {"r7": [""], "r10": ["Ainul"], "r6": ["Faridah", "Safwanah"], "r5": ["Lai", "Faiz"], "r4": ["Yvonne"], "r2": ["Husna", "Sim", "Balqis"], "r9": ["Safwanah"]}], "2026-01-29": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Ainul"], "r5": ["Farahin", "Christine"], "r4": ["Sim"], "r2": ["Faiz", "Lai", "Yvonne"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Ainul", "Yvonne"], "r4": ["Lai"], "r2": ["Farahin", "Safwanah", "Christine"], "r3": ["Balqis"], "r9": ["Yvonne"]}, {"r7": [""], "r10": ["Ainul"], "r6": ["Faridah", "Yvonne"], "r5": ["Balqis", "Safwanah"], "r4": ["Husna"], "r2": ["Sim", "Faiz", "Lai"], "r9": ["Balqis"]}], "2026-01-30": [{"r7": [""], "r8": [""], "r6": ["Faridah", "Balqis"], "r5": ["Sim", "Faiz"], "r4": ["Christine"], "r2": ["Ainul", "Husna", "Safwanah"]}, {"r7": [""], "r6": ["Faridah"], "r5": ["Husna", "Farahin"], "r4": ["Balqis"], "r2": ["Christine", "Sim", "Yvonne"], "r3": ["Faiz"], "r9": ["Husna"]}, {"r7": [""], "r10": ["Ainul"], "r6": ["Faridah", "Christine"], "r5": ["Yvonne", "Lai"], "r4": ["Safwanah"], "r2": ["Farahin", "Balqis", "Husna"], "r9": ["Lai"]}]}, "man": {}, "wk": {"2025-12-29": {"r10": "Christine"}, "2026-01-05": {"r10": "Husna"}, "2026-01-12": {"r10": "Sim"}, "2026-01-19": {"r10": "Yvonne"}, "2026-01-26": {"r10": "Ainul"}}}}}, "v5": 1, "showStats": false};
const KEY="jadualKaunterV1",$=i=>document.getElementById(i),DN=["AHAD","ISNIN","SELASA","RABU","KHAMIS","JUMAAT","SABTU"];
const TN=["8:00 AM - 10:30 AM","10:30 AM - 1:00 PM","2:00 PM - 5:00 PM"],TF=["8:00 AM - 10:30 AM","10:30 AM - 12:15 PM","2.45 PM - 5.00 PM"];
let S={month:"2026-12",hol:"2026-12-25",
 staff:["Ainul","Safwanah","Farahin","Lai","Faiz","Husna","Faridah","Christine","Sim","Yvonne","Balqis"].map(n=>({n,no:{}})),
 roles:[["Register"],["Screening & Transcribe"],["Filling & Labelling"],["CQDC & Time Keeper"],["Dispensing"],["Runner"],["DMTAC (9.30 AM–4 PM)",[0,1,2],1],["Methadone (8–9.30 AM)",[0]],["Lunch Call (LC1/LC2)",[0,2]],["Suhu & Return Med",[2]]].map((r,i)=>({id:"r"+(i+1),n:r[0],c:1,s:r[1]||[0,1,2],st:r[2]||0})),
 leaves:[],plan:{}};
{let ok=false;try{const x=JSON.parse(localStorage.getItem(KEY));if(x&&x.roles&&x.staff){S=x;ok=true}}catch(e){}if(!ok){S=JSON.parse(JSON.stringify(EDSEED));S.plan=S.plan||{};S.man=S.man||{};S.wk=S.wk||{};Object.values(S.pubs||{}).forEach(p=>{Object.assign(S.plan,p.d.plan||{});Object.assign(S.man,p.d.man||{});Object.assign(S.wk,p.d.wk||{})})}}
let mig=false;S.roles.forEach(r=>{if(r.fx===undefined){const rg=r.n==="Register";r.fx=rg||r.n.startsWith("Filling")?"PPF":"";if(rg)r.c=0;if(r.fx)mig=true}});
const MG={"Dispensing":[1,2,2],"CQDC & Time Keeper":[2,1,1],"Screening & Transcribe":[3,3,2],"Filling & Labelling":[5,2,0,1],"Runner":[5,2,0,1]};
S.roles.forEach(r=>{if(r.pr===undefined){const m=MG[r.n];r.pr=m?m[0]:4;r.mn=m?m[2]:0;r.ex=m&&m[3]?1:0;if(m)r.c=m[1];mig=true}});if(S.exMax===undefined)S.exMax=2;
const AR={"Dispensing":"A","CQDC & Time Keeper":"A","Screening & Transcribe":"B","Filling & Labelling":"B","Runner":"B"};S.roles.forEach(r=>{if(r.area===undefined){r.area=AR[r.n]||"";mig=true}});
S.roles.forEach(r=>{if(r.ov===undefined){r.ov=r.n.startsWith("Lunch Call")?1:0;if(r.ov){r.s=[1,2];r.lb={1:"LC1",2:"LC2"}}mig=true}});
S.roles.forEach(r=>{if(r.mo===undefined){r.mo=r.n.startsWith("DMTAC")?1:0;if(r.mo){r.st=1;r.c=1;r.s=[0,1,2]}mig=true}});if(!S.man)S.man={};if(!S.v2){S.roles.forEach(r=>{if(r.n.startsWith("Methadone")){r.mo=1;r.c=1}});S.v2=1;mig=true}if(!S.v3){S.roles.forEach(r=>{if(r.n.startsWith("Suhu")){r.wk=1;r.c=1}});S.v3=1;mig=true}
if(S.col&&S.col.z2==="#e3edf0")S.col.z2="#eeeeee";if(!S.pubs)S.pubs={};if(mig5(S))mig=true;
if(!S.v4){S.roles.forEach(r=>{if(r.n.startsWith("DMTAC"))r.n="DMTAC (9.30AM-4PM)";else if(r.n.startsWith("Methadone"))r.n="METHADONE (8AM-9.30AM)";else if(r.n.startsWith("Lunch Call"))r.n="LUNCH CALL (1PM-2PM)"});S.v4=1;if(!S.holn)S.holn={"2026-12-25":"Hari Krismas"};
 if(S.notes===undefined)S.notes=["Staf DMTAC boleh membantu sebagai RUNNER jika tiada sesi DMTAC dijalankan","Staf Metadon boleh membantu di kaunter sebaik sahaja selesai sesi pendispensan metadon","Sekiranya ada staf yang kursus/mesyuarat/program/CR/EL/MC, tugasan staf tersebut akan digantikan dengan staf lain","Setiap kali pertukaran shift, sanitasi kaunter dan ruang kerja hendaklah dilakukan","Staf LC1 akan berehat jam 12-1petang, dan LC2 akan berehat jam 2-3petang. Tugasan akan digantikan oleh RUNNER.","RETURN MED bertanggungjawab meletakkan semula semua ubat yang ditolak pesakit ke kaunter dan memastikan tong ubat dikosongkan setiap Jumaat 5 petang","LUNCH CALL pada hari Jumaat adalah secara standby sehingga semua pesakit di klinik selesai pada sesi pagi.","PF DISPENSING sesi petang dikehendaki bertugas sehingga selesai pendispensan semua pesakit baharu. Tempoh bertugas selepas waktu kerja rasmi adalah layak untuk tuntutan Off Hours dengan kelulusan Pegawai Farmasi Y/M.",'Bagi sebarang rujukan "PPF", sila rujuk Jadual PPF.'].join("\n");
 if(S.prep===undefined){S.prep="YVONNE WONG BIK YA";S.chk="FARIDAH BINTI MOHD YUNOS"}}
let dirty=false,locked=!!S.pw,sumSel="",DOC=null,RO=false,wTimer=0,busy=false,remoteSig="",VIEW="",LIVE=null,unp=0;
const persist=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}pushRemote()};
const save=()=>{if(VIEW||locked)return;persist()};
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const key=d=>d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0");
const uid=p=>p+Math.random().toString(36).slice(2,7);
function mEnd(){const [y,m]=S.month.split("-").map(Number);return key(new Date(y,m,0))}
function P0(){return S.from||S.month+"-01"}
function P1(){return S.to||mEnd()}
function days(){const h=S.hol.split(/[\s,]+/),o=[];for(let d=new Date(P0()+"T00:00"),e=new Date(P1()+"T00:00");d<=e;d.setDate(d.getDate()+1)){const k=key(d),w=d.getDay();if(w&&w<6&&!h.includes(k))o.push(k)}return o}
function daysOld(){const [y,m]=S.month.split("-").map(Number),h=S.hol.split(/[\s,]+/),o=[];
 for(let d=1,n=new Date(y,m,0).getDate();d<=n;d++){const dt=new Date(y,m-1,d),w=dt.getDay(),k=key(dt);if(w&&w<6&&!h.includes(k))o.push(k)}return o}
const off=(n,k,s)=>S.leaves.some(l=>l.n===n&&k>=l.f&&k<=(l.t||l.f)&&(l.y==="full"||(l.y==="am"&&s<2)||(l.y==="pm"&&s===2)||(l.y==="hr"&&l.ex&&ov(k,s,l))));
function counts(skip){const c={};S.staff.forEach(p=>c[p.n]={t:0});
 for(const k in S.plan){if(k===skip||k<P0()||k>P1())continue;
  S.plan[k].forEach(ss=>{for(const r in ss)(S.roles.some(q=>q.id===r&&q.mo)?[]:ss[r]).forEach(n=>{if(c[n]){c[n][r]=(c[n][r]||0)+1;c[n].t++}})})}
 return c}
function genDay(k){if(isPub(k))return;
 const c=counts(k),day=[{},{},{}],used=[{},{},{}];
 const elig=r=>S.staff.filter(p=>!p.no[r.id]);
 const free=(p,ss)=>!ss.some(s=>used[s][p.n]||off(p.n,k,s));
 const ar=[{},{},{}],pv={},ds=days(),pi=ds.indexOf(k)-1;
 if(pi>=0&&S.plan[ds[pi]])S.roles.forEach(r=>{if(r.area)((S.plan[ds[pi]][2]||{})[r.id]||[]).forEach(n=>pv[n]=r.area)});
 const wk0=wkey(k),wd=wkDays(wk0).filter(x=>x!==k),dh={};S.roles.filter(q=>q.ow).forEach(q=>{dh[q.id]=dblHist(q.id,wk0)});
 const wc=(rid,n)=>wd.reduce((a,d)=>a+((((S.plan[d]||[])[2]||{})[rid])||[]).filter(m=>m===n).length,0);
 const owp=(r,s,n)=>{if(!r.ow||s!==2)return 0;const c1=wc(r.id,n);if(c1>=2)return 9000;if(c1===0)return 0;return (S.staff.some(p=>p.n!==n&&wc(r.id,p.n)>=2)?3000:1000)+((dh[r.id]||{})[n]||0)*60};
 const pen=(r,s,n)=>(r.area&&(s?ar[s-1][n]:pv[n])===r.area?50:0)+owp(r,s,n);
 const arr=(r,s)=>day[s][r.id]=day[s][r.id]||[];
 const take=(r,ss,n)=>{c[n][r.id]=(c[n][r.id]||0)+ss.length;c[n].t+=ss.length;ss.forEach(s=>{used[s][n]=1;if(r.area)ar[s][n]=r.area;arr(r,s).push(n)})};
 const best=(r,ss,last)=>{let b=null,bk=1e9;elig(r).forEach(p=>{if(!free(p,ss))return;const v=(c[p.n][r.id]||0)*10+c[p.n].t*.5+(last&&last.includes(p.n)?4:0)+pen(r,ss[0],p.n)+Math.random();if(v<bk){bk=v;b=p.n}});return b};
 const pad=(r,s)=>{const a=arr(r,s);while(a.length<(r.mn||0))a.push("")};
 S.roles.filter(r=>r.mo).forEach(r=>{const n=((S.man||{})[k]||{})[r.id];
  if(n&&S.staff.some(p=>p.n===n)&&free({n},r.s))take(r,r.s,n);
  r.s.forEach(s=>{const a=arr(r,s);if(!a.length)a.push("")})});
 S.roles.filter(r=>r.wk&&r.c>0).forEach(r=>{let n=wkPick(r,k);if(!(n&&free({n},r.s)))n=best(r,r.s);if(n)take(r,r.s,n);r.s.forEach(s=>arr(r,s))});
 const fixed=[{},{},{}];
 S.staff.forEach(p=>{const o=p.only&&S.roles.find(q=>q.id===p.only);if(!o||p.no[o.id])return;o.s.forEach(s=>{if(!free(p,[s]))return;take(o,[s],p.n);fixed[s][p.n]=o.id})});
 S.roles.filter(r=>!r.ex&&!r.ov&&!r.mo&&!r.wk&&r.c>0).sort((a,b)=>(a.pr||9)-(b.pr||9)).forEach(r=>{
  if(r.st){for(let i=0;i<r.c;i++){const n=best(r,r.s);if(n)take(r,r.s,n)}r.s.forEach(s=>pad(r,s))}
  else r.s.forEach(s=>{const last=s&&day[s-1][r.id];for(let i=0;i<r.c;i++){const n=best(r,[s],last);if(!n)break;take(r,[s],n)}pad(r,s)})});
 S.roles.filter(r=>r.mn>0&&r.pr<=2&&!r.mo&&!r.ex&&!r.ov&&!r.wk).sort((a,b)=>(a.pr||9)-(b.pr||9)).forEach(r=>r.s.forEach(s=>{const a=arr(r,s);
  for(let i=0;i<a.length;i++){if(a[i])continue;
   const n=Object.keys(fixed[s]).find(x=>!S.staff.find(p=>p.n===x).no[r.id]);if(!n)break;
   const o=S.roles.find(q=>q.id===fixed[s][n]),oa=day[s][o.id];oa.splice(oa.indexOf(n),1);c[n][o.id]--;
   a[i]=n;c[n][r.id]=(c[n][r.id]||0)+1;if(r.area)ar[s][n]=r.area;delete fixed[s][n]}}));
 const ex=S.roles.filter(r=>r.ex&&r.c>0);
 for(let s=0;s<3;s++){let left=(S.exMax===undefined?2:S.exMax)-Object.values(fixed[s]).filter(id=>ex.some(q=>q.id===id)).length;
  while(left>0){let b=null,br=null,bk=1e9;
   ex.filter(r=>r.s.includes(s)&&(day[s][r.id]||[]).length<r.c).forEach(r=>elig(r).forEach(p=>{if(!free(p,[s]))return;const v=(c[p.n][r.id]||0)*10+c[p.n].t*.5+(day[s][r.id]||[]).length*6+(s&&(day[s-1][r.id]||[]).includes(p.n)?4:0)+pen(r,s,p.n)+Math.random();if(v<bk){bk=v;b=p.n;br=r}}));
   if(!b)break;take(br,[s],b);left--}}
 S.roles.filter(r=>r.ov&&r.c>0).forEach(r=>r.s.forEach(s=>{
  const who={};S.roles.filter(q=>!q.ov&&!q.mo).forEach(q=>{const a=(day[s][q.id]||[]).filter(Boolean);a.forEach(n=>who[n]=a.length<2)});
  const a=arr(r,s);
  for(let i=0;i<r.c;i++){let b=null,bk=1e9;
   S.staff.forEach(p=>{if(!(p.n in who)||p.no[r.id]||a.includes(p.n)||p.only||(p.nf&&new Date(k+"T00:00").getDay()===5))return;const v=(c[p.n][r.id]||0)*10+(who[p.n]?100:0)+Math.random();if(v<bk){bk=v;b=p.n}});
   if(!b)break;a.push(b);c[b][r.id]=(c[b][r.id]||0)+1}}));
 S.plan[k]=day}
function genDayOld(k){
 const c=counts(k),day=[{},{},{}],used=[{},{},{}];
 const elig=r=>S.staff.filter(p=>!p.no[r.id]);
 const rs=S.roles.slice().sort((a,b)=>elig(a).length-elig(b).length);
 const pick=(r,ss,last)=>{let best=null,bk=1e9;
  elig(r).forEach(p=>{if(ss.some(s=>used[s][p.n]||off(p.n,k,s)))return;
   const v=(c[p.n][r.id]||0)*10+c[p.n].t*.5+(last&&last.includes(p.n)?4:0)+Math.random();
   if(v<bk){bk=v;best=p.n}});
  if(best){c[best][r.id]=(c[best][r.id]||0)+ss.length;c[best].t+=ss.length;ss.forEach(s=>used[s][best]=1)}
  ss.forEach(s=>(day[s][r.id]=day[s][r.id]||[]).push(best||""))};
 rs.filter(r=>r.st&&r.s.length).forEach(r=>{for(let i=0;i<r.c;i++){
   let best=null,bk=1e9;
   elig(r).forEach(p=>{if(r.s.some(s=>used[s][p.n]||off(p.n,k,s)))return;const v=(c[p.n][r.id]||0)*10+Math.random();if(v<bk){bk=v;best=p.n}});
   if(best){c[best][r.id]=(c[best][r.id]||0)+r.s.length;c[best].t+=r.s.length;r.s.forEach(s=>used[s][best]=1)}
   r.s.forEach(s=>(day[s][r.id]=day[s][r.id]||[]).push(best||""))}});
 for(let s=0;s<3;s++)rs.filter(r=>!r.st&&r.s.includes(s)).forEach(r=>{
  const last=s&&day[s-1][r.id];for(let i=0;i<r.c;i++)pick(r,[s],last)});
 S.plan[k]=day}
function genAll(){Object.keys(S.plan).forEach(k=>{if(k>=P0()&&k<=P1()&&!isPub(k))delete S.plan[k]});Object.keys(S.wk||{}).forEach(w=>{if(w>=wkey(P0())&&w<=P1())delete S.wk[w]});days().forEach(genDay)}
function regenRange(f,t){days().filter(k=>k>=f&&k<=(t||f)).forEach(genDay)}
function leaveText(k){return S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).map(l=>esc(l.n)+(l.y==="full"?"":" ("+l.y.toUpperCase()+" off)")).join("<br>")}
const roleHead=()=>S.roles.map(r=>"<th"+(r.col?` style="background:color-mix(in srgb,${r.col} 60%,var(--sf));color:var(--ink)"`:"")+">"+esc(r.n)+"</th>").join("");
function render(){
 if(pubOnly()&&!VIEW){const l=latestPub();if(l){enterView(l.id);return}}
 const [yy,mm]=S.month.split("-").map(Number),hl=S.hol.split(/[\s,]+/);$("mo").value=mm;$("yr").value=yy;
 {const first=(new Date(yy,mm-1,1).getDay()+6)%7,nd=new Date(yy,mm,0).getDate();
  let cal='<div class="cal">'+["Isn","Sel","Rab","Kha","Jum","Sab","Ahd"].map(x=>`<b>${x}</b>`).join("");
  for(let i=0;i<first;i++)cal+="<span></span>";
  for(let d=1;d<=nd;d++){const dt=new Date(yy,mm-1,d),k=key(dt),on=hl.includes(k);
   cal+=dt.getDay()%6===0?`<span>${d}</span>`:`<button type="button" data-hd="${k}" class="${on?"hd":""}" aria-pressed="${on}">${d}</button>`}
  $("cal").innerHTML=cal+"</div>"}
 const ds=days().filter(k=>S.plan[k]||!RO);ds.forEach(k=>{if(!S.plan[k])genDay(k)});save();
 let h="<thead><tr><th>Time</th>"+roleHead()+"<th>CR / KURSUS / MESYUARAT</th><th>OFF / PELEPASAN</th></tr></thead><tbody>",short=0;
 ds.forEach(k=>{
  const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,P=S.plan[k];
  h+=`<tr class="dh"><td colspan="${S.roles.length+3}">${DN[dt.getDay()]} ${dt.getDate()}/${dt.getMonth()+1}</td></tr>`;
  for(let s=0;s<3;s++){
   const dup={};S.roles.filter(q=>!q.ov).forEach(q=>(P[s][q.id]||[]).forEach(n=>{if(n)dup[n]=(dup[n]||0)+1}));
   h+=`<tr><td class="t">${T[s]}</td>`;
   S.roles.forEach(r=>{if(s&&r.mo&&r.st&&r.s.length>2)return;const a=P[s][r.id];
    h+=(r.mo&&r.st&&r.s.length>2?`<td rowspan="3"${tint(r)}>`:`<td${tint(r)}>`)+(r.lb&&r.lb[s]?`<b>${esc(r.lb[s])}</b>`:"")+(a?a.map((v,i)=>{if(!v&&!r.mo)short++;
     return `<select data-k="${k}" data-s="${s}" data-r="${r.id}" data-i="${i}"${locked?" disabled":""} class="${!v&&!r.mo?"emp":dup[v]>1?"dup":""}"><option value="">—</option>`+
      S.staff.map(p=>`<option${p.n===v?" selected":""}${off(p.n,k,s)?" disabled":""}>${esc(p.n)}</option>`).join("")+"</select>"}).join(""):"")+(r.fx&&r.s.includes(s)?`<b>${esc(r.fx)}</b>`:"")+"</td>"});
   if(!s){const L=lv(k);h+=`<td rowspan="3" class="lv">${L.a.map(esc).join("<br>")}</td><td rowspan="3" class="lv">${L.b.map(esc).join("<br>")}</td>`}
   h+="</tr>"}});
 $("g").innerHTML=h+"</tbody>";
 $("st").innerHTML=ds.length+" working days"+(short?` · <b style="color:var(--wn)">${short} empty slots (not enough staff available)</b>`:" · all slots filled");
 $("dirty").hidden=!dirty;
 $("ps").value=P0();$("pe").value=P1();$("cd").value=C().z1;$("cz").value=C().z2;$("ch").value=C().head;$("l1").value=C().lc1;$("l2").value=C().lc2;
 {const L=Object.values((VIEW?LIVE:S).pubs||{}).sort((a,b)=>b.from.localeCompare(a.from));$("pb").innerHTML=(pubOnly()&&L.length?"":'<option value="">Current (editing)</option>')+L.map(p=>`<option value="${p.id}">${esc(pubLabel(p))}</option>`).join("");$("pb").value=VIEW||(pubOnly()&&L.length?L[0].id:"");$("pb").closest("label").hidden=!L.length}
 $("g").innerHTML=gridHtml();$("gt").textContent=title();$("stc").hidden=$("st").hidden=hideSt();$("ss").checked=S.showStats!==false;$("mv").innerHTML=mobileHtml();{const m=VM==="mobile";$("gw").hidden=m;$("mv").hidden=!m;$("vm").value=VM;if(pubOnly()&&!VIEW){$("gw").hidden=$("mv").hidden=$("stc").hidden=true;$("gn").innerHTML="";$("gt").textContent="";$("st").hidden=false;$("st").textContent="No published jadual yet. Please check again later."}$("vd1").value=VF;$("vd2").value=VT;$("vd1").min=$("vd2").min=P0();$("vd1").max=$("vd2").max=P1()}$("gn").innerHTML=notesHtml();$("nt").value=S.notes||"";$("sp").value=S.prep||"";$("sc").value=S.chk||"";
 $("hn").innerHTML=hsl().map(k=>`<label>${fd(k)} <input data-hn="${k}" value="${esc(holName(k))}"></label>`).join("")||'<span class="mu">No public holidays selected.</span>';
 {const st=document.documentElement.style;st.setProperty("--za",C().z1);st.setProperty("--zb",C().z2);if(S.col){st.setProperty("--dh",C().day);st.setProperty("--dht",tc(C().day));st.setProperty("--hd",C().head);st.setProperty("--hdt",tc(C().head))}else["--dh","--dht","--hd","--hdt"].forEach(v=>st.removeProperty(v))}
 {const hl=S.hol.split(/[\s,]+/),a=new Date(P0()+"T00:00"),e=new Date(P1()+"T00:00");let cal="";
  for(let d=new Date(a.getFullYear(),a.getMonth(),1);d<=e;d.setMonth(d.getMonth()+1)){const y=d.getFullYear(),m=d.getMonth()+1,first=(new Date(y,m-1,1).getDay()+6)%7,nd=new Date(y,m,0).getDate();
   cal+=`<div><b>${MON[m-1]} ${y}</b><div class="cal">`+["Isn","Sel","Rab","Kha","Jum","Sab","Ahd"].map(x=>`<b>${x}</b>`).join("")+"<span></span>".repeat(first);
   for(let i=1;i<=nd;i++){const dt=new Date(y,m-1,i),k=key(dt),on=hl.includes(k);cal+=dt.getDay()%6===0?`<span>${i}</span>`:`<button type="button" data-hd="${k}" class="${on?"hd":""}" aria-pressed="${on}">${i}</button>`}
   cal+="</div></div>"}
  $("cal").innerHTML=cal}
 const ms=[...new Set(Object.keys(S.plan).map(k=>k.slice(0,7)).concat(S.month))].sort(),sel=ms.includes(sumSel)||sumSel==="all"?sumSel:S.month;
 $("sw").innerHTML=ms.map(m=>`<option value="${m}">${MONL(m)}</option>`).join("")+(ms.length>1?'<option value="all">All months combined</option>':"");$("sw").value=sel;
 const c=stats(sel);
 $("sx").innerHTML="<thead><tr><th>Staff</th>"+S.roles.filter(r=>!r.mo).map(r=>"<th>"+esc(r.n)+"</th>").join("")+"<th>Total</th></tr></thead><tbody>"+S.staff.map(p=>{const t=c[p.n].t;
  return `<tr><td><b>${esc(p.n)}</b></td>`+S.roles.filter(r=>!r.mo).map(r=>p.no[r.id]||!r.c?'<td class="m">–</td>':`<td>${t?Math.round((c[p.n][r.id]||0)/t*100):0}%<small>${c[p.n][r.id]||0}×</small></td>`).join("")+`<td>${t}</td></tr>`}).join("")+"</tbody>";
 $("sm").innerHTML="<thead><tr><th>Staff</th>"+roleHead()+"<th>Only role</th><th>Avoid Friday lunch call</th><th></th></tr></thead><tbody>"+S.staff.map((p,i)=>
  `<tr><td><input data-rnm="${i}" value="${esc(p.n)}" size="10" aria-label="Staff name"></td>`+S.roles.map(r=>`<td><input type="checkbox" data-st="${i}" data-ro="${r.id}"${p.no[r.id]?"":" checked"} aria-label="${esc(p.n)} ${esc(r.n)}"></td>`).join("")+`<td><select data-fr="${i}"><option value="">—</option>${S.roles.map(r=>`<option value="${r.id}"${p.only===r.id?" selected":""}>${esc(r.n)}</option>`).join("")}</select></td><td><input type="checkbox" data-nf="${i}"${p.nf?" checked":""} aria-label="Avoid Friday lunch call"></td><td><button class="x" type="button" data-ds="${i}" aria-label="Remove ${esc(p.n)}">✕</button></td></tr>`).join("")+"</tbody>";
 $("rl").innerHTML=S.roles.map(r=>`<div class="r"><input data-rn="${r.id}" value="${esc(r.n)}" aria-label="Role name"><label>Priority <input type="number" min="1" max="9" data-rp="${r.id}" value="${r.pr}"></label><label>Min <input type="number" min="0" max="9" data-rm="${r.id}" value="${r.mn||0}"></label><label>Max <input type="number" min="0" max="9" data-rc="${r.id}" value="${r.c}"></label><label>Area <input data-ra="${r.id}" value="${esc(r.area||"")}" size="3" placeholder="A"></label><label>Fixed text <input data-rf="${r.id}" value="${esc(r.fx||"")}" size="6" placeholder="e.g. PPF"></label>`+
  [0,1,2].map(s=>`<label><input type="checkbox" data-rs="${r.id}" data-n="${s}"${r.s.includes(s)?" checked":""}>S${s+1}</label>`).join("")+
  `<label><input type="checkbox" data-rt="${r.id}"${r.st?" checked":""}>Same person all day</label><label><input type="checkbox" data-rx="${r.id}"${r.ex?" checked":""}>Extra pool</label><label><input type="checkbox" data-rv="${r.id}"${r.ov?" checked":""}>On top of another role</label><label><input type="checkbox" data-rmo="${r.id}"${r.mo?" checked":""}>I choose the person</label><label><input type="checkbox" data-rw="${r.id}"${r.wk?" checked":""}>Same person all week</label><label><input type="checkbox" data-ro2="${r.id}"${r.ow?" checked":""}>Afternoon: once a week</label><label>Colour <input type="color" data-rcol="${r.id}" value="${r.col||"#ffffff"}"></label><button class="x" type="button" data-dr="${r.id}" aria-label="Delete role">✕</button></div>`).join("");
 {const a=$("dr").value,b=$("dn").value;$("dr").innerHTML=S.roles.filter(r=>r.mo).map(r=>`<option value="${r.id}">${esc(r.n)}</option>`).join("");$("dn").innerHTML=S.staff.map(p=>`<option>${esc(p.n)}</option>`).join("");$("dr").value=a;$("dn").value=b}
 $("exm").value=S.exMax;$("ln").innerHTML=S.staff.map(p=>`<option>${esc(p.n)}</option>`).join("");
 $("ll").innerHTML=S.leaves.map(l=>`<span class="tag">${esc(l.n)} · ${esc(l.lb||"CR")} · ${l.f}${l.t&&l.t!==l.f?" to "+l.t:""} · ${l.y==="full"?"Full day":l.y==="hr"?tf(l.ts)+" - "+tf(l.te):l.y.toUpperCase()+" off"}<button class="x" type="button" data-dl="${l.id}" aria-label="Remove leave">✕</button></span>`).join("")||'<span class="mu">No leave added yet.</span>';
}
const touch=()=>{dirty=true;render()};
document.addEventListener("change",e=>{const t=e.target,d=t.dataset;
 if(d.k&&isPub(d.k)){note("This jadual is published and fixed. Unpublish it to make changes.");render();return}
 if(d.k){const rr=S.roles.find(x=>x.id===d.r);if(rr&&rr.mo){(S.man[d.k]=S.man[d.k]||{})[d.r]=t.value;genDay(d.k)}else if(rr&&rr.wk){const w=wkey(d.k);S.wk=S.wk||{};(S.wk[w]=S.wk[w]||{})[d.r]=t.value;wkDays(w).filter(x=>S.plan[x]).forEach(genDay)}else{const A=S.plan[d.k][+d.s][d.r];if(!t.value&&A.length>((rr&&rr.mn)||0))A.splice(+d.i,1);else A[+d.i]=t.value}render()}
 else if(d.st!==undefined){const p=S.staff[+d.st];if(t.checked)delete p.no[d.ro];else p.no[d.ro]=1;touch()}
 else if(d.rn){S.roles.find(r=>r.id===d.rn).n=t.value||"Role";touch()}
 else if(d.rc){S.roles.find(r=>r.id===d.rc).c=Math.max(0,+t.value||0);touch()}
 else if(d.rs){const r=S.roles.find(r=>r.id===d.rs),n=+d.n;r.s=t.checked?[...new Set([...r.s,n])].sort():r.s.filter(x=>x!==n);touch()}
 else if(d.rt){S.roles.find(r=>r.id===d.rt).st=t.checked?1:0;touch()}
 else if(d.rf!==undefined){S.roles.find(r=>r.id===d.rf).fx=t.value.trim();render()}
 else if(d.rp){S.roles.find(r=>r.id===d.rp).pr=Math.max(1,+t.value||1);touch()}
 else if(d.rm){S.roles.find(r=>r.id===d.rm).mn=Math.max(0,+t.value||0);touch()}
 else if(d.rx){S.roles.find(r=>r.id===d.rx).ex=t.checked?1:0;touch()}
 else if(d.ra){S.roles.find(r=>r.id===d.ra).area=t.value.trim().toUpperCase();touch()}
 else if(d.rv){S.roles.find(r=>r.id===d.rv).ov=t.checked?1:0;touch()}
 else if(d.rmo){S.roles.find(r=>r.id===d.rmo).mo=t.checked?1:0;touch()}
 else if(d.nf!==undefined){const p=S.staff[+d.nf];if(t.checked)p.nf=1;else delete p.nf;touch()}
 else if(d.rnm!==undefined){renameStaff(+d.rnm,t.value.trim())}
 else if(d.hn!==undefined){S.holn=S.holn||{};S.holn[d.hn]=t.value;render()}
 else if(d.rw){S.roles.find(r=>r.id===d.rw).wk=t.checked?1:0;touch()}
 else if(d.ro2){S.roles.find(r=>r.id===d.ro2).ow=t.checked?1:0;touch()}
 else if(d.rcol){S.roles.find(r=>r.id===d.rcol).col=t.value;render()}
 else if(d.fr!==undefined){const p=S.staff[+d.fr];if(t.value)p.only=t.value;else delete p.only;touch()}
});
document.addEventListener("click",e=>{const b=e.target.closest("button");if(!b)return;const d=b.dataset;
 if(d.add&&!isPub(d.add.split("|")[0])){const [k,s,r]=d.add.split("|"),P=S.plan[k][+s];(P[r]=P[r]||[]).push("");render()}
 if(d.hd&&!isPub(d.hd)){const a=S.hol.split(/[\s,]+/).filter(Boolean),i=a.indexOf(d.hd);if(i<0){a.push(d.hd);delete S.plan[d.hd];S.holn=S.holn||{};if(!S.holn[d.hd])S.holn[d.hd]="Cuti Umum"}else a.splice(i,1);S.hol=a.sort().join(",");render()}
 if(d.ds!==undefined){S.staff.splice(+d.ds,1);touch()}
 if(d.dr){S.roles=S.roles.filter(r=>r.id!==d.dr);touch()}
 if(d.dl){const l=S.leaves.find(x=>x.id===d.dl);S.leaves=S.leaves.filter(x=>x!==l);regenRange(l.f,l.t);render()}
});
const setMonth=()=>{const y=+$("yr").value;if(y>=2000&&y<=2100){S.month=y+"-"+String($("mo").value).padStart(2,"0");S.from=S.to="";sumSel="";$("lf").value=`${S.month}-01`;$("lt").value="";$("df").value=`${S.month}-01`;$("dt").value="";render();autoView()}};
$("mo").onchange=setMonth;$("yr").onchange=setMonth;
$("regen").onclick=()=>{genAll();dirty=false;render()};
$("la").onclick=()=>{const n=$("ln").value,f=$("lf").value,t=$("lt").value;if(!n||!f){$("lf").focus();return}
 const y=$("ly").value;if(y==="hr"&&(!$("lh1").value||!$("lh2").value||$("lh2").value<=$("lh1").value)){note("Set a start and end time for hourly leave.");return}
 S.leaves.push({id:uid("l"),n,f,t:t&&t>=f?t:"",y,ts:$("lh1").value,te:$("lh2").value,ex:$("lhx").checked,lb:($("lx").value.trim()||$("lr").value).toUpperCase()});$("lx").value="";regenRange(f,t&&t>=f?t:f);render()};
$("as").onclick=()=>{const n=$("ns").value.trim();if(!n||S.staff.some(p=>p.n===n)){$("ns").focus();return}S.staff.push({n,no:{}});$("ns").value="";touch()};
$("ar").onclick=()=>{S.roles.push({id:uid("r"),n:"New role",c:1,s:[0,1,2],st:0,pr:4,mn:0,ex:0,fx:"",ov:0,mo:0,wk:0,area:""});touch()};
$("pr").onclick=()=>window.print();
$("exm").onchange=()=>{S.exMax=Math.max(0,+$("exm").value||0);touch()};
$("th").onclick=()=>{const r=document.documentElement,dk=r.dataset.theme?r.dataset.theme==="dark":matchMedia("(prefers-color-scheme:dark)").matches;r.dataset.theme=dk?"light":"dark"};
$("csv").onclick=()=>{
 const L=[["Date","Day","Time"].concat(S.roles.map(r=>r.n),["On leave"])];
 days().forEach(k=>{const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN;
  for(let s=0;s<3;s++)L.push([k,DN[dt.getDay()],T[s]].concat(S.roles.map(r=>(S.plan[k][s][r.id]||[]).filter(Boolean).join(" / ")),[s?"":leaveText(k).replace(/<br>/g,"; ").replace(/&amp;/g,"&")]))});
 const csv=L.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(",")).join("\n");
 const a=document.createElement("a");a.href="data:text/csv;charset=utf-8,"+encodeURIComponent(csv);a.download="jadual-kaunter-"+S.month+".csv";document.body.appendChild(a);a.click();a.remove()};
let DL=null;try{claude.use("downloads").then(x=>{DL=x}).catch(()=>{})}catch(e){}
const MON=["Januari","Februari","Mac","April","Mei","Jun","Julai","Ogos","September","Oktober","November","Disember"];
$("mo").innerHTML=MON.map((n,i)=>`<option value="${i+1}">${n}</option>`).join("");
const note=m=>{$("msg").textContent=m};
const fd=k=>{const [y,m,d]=k.split("-");return d+"/"+m+"/"+y};
const title=()=>{const a=P0(),b=P1(),[y,m]=a.split("-").map(Number);return (S.title===undefined?"JADUAL KAUNTER DI FARMASI KK BANDAR KOTA TINGGI":S.title)+(a.slice(0,7)===b.slice(0,7)?" PADA BULAN "+MON[m-1].toUpperCase()+" "+y:" BAGI "+fd(a)+" HINGGA "+fd(b))};
const plain=k=>S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).map(l=>l.n+(l.y==="full"?"":" ("+l.y.toUpperCase()+" off)")).join("; ");
function tbl(){const head=["Time",...S.roles.map(r=>r.n),"CR / KURSUS / MESYUARAT","OFF / PELEPASAN"],rows=[];
 days().forEach(k=>{const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN;
  rows.push({d:DN[dt.getDay()]+" "+dt.getDate()+"/"+(dt.getMonth()+1)});
  for(let s=0;s<3;s++)rows.push([T[s],...S.roles.map(r=>r.s.includes(s)?[(r.lb&&r.lb[s]&&(S.plan[k][s][r.id]||[]).some(Boolean)?r.lb[s]+": ":"")+((S.plan[k][s][r.id]||[]).filter(Boolean)).join(" / "),r.fx].filter(Boolean).join(" + "):""),s?"":lv(k).a.join("; "),s?"":lv(k).b.join("; ")])});
 return {head,rows}}
async function saveFile(name,data,ok){
 if(!DL){try{const b=new Blob([data],{type:"application/octet-stream"}),a=document.createElement("a");a.href=URL.createObjectURL(b);a.download=name;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(a.href),4000);note(ok||"Saved "+name)}catch(e){note("Saving files isn’t available in this view.")}return}
 try{await DL.save({filename:name,data});note(ok||"Saved "+name)}
 catch(e){note(e&&e.code==="declined"?"Download cancelled.":"Could not save the file ("+((e&&e.code)||"error")+").")}}
$("xl").onclick=()=>{
 if(!window.XLSX){note("Excel export is still loading. Try again in a moment.");return}
 const t=tbl(),aoa=[[title()],[],t.head],mg=[];
 t.rows.forEach(r=>{if(r.d){aoa.push([r.d]);mg.push({s:{r:aoa.length-1,c:0},e:{r:aoa.length-1,c:t.head.length-1}})}else aoa.push(r)});
 const ws=XLSX.utils.aoa_to_sheet(aoa),wb=XLSX.utils.book_new();ws["!merges"]=mg;ws["!cols"]=t.head.map((h,i)=>({wch:i?20:20}));
 XLSX.utils.book_append_sheet(wb,ws,"Jadual");
 const sa=[];sumBlocks().forEach(b=>{sa.push(["Role rotation summary: "+b.t],b.head,...b.body,[])});
 if(sa.length)XLSX.utils.book_append_sheet(wb,XLSX.utils.aoa_to_sheet(sa),"Summary");
 saveFile("jadual-kaunter-"+S.month+".xlsx",XLSX.write(wb,{bookType:"xlsx",type:"array"}),"Saved. To use it in Google Sheets, choose File > Import > Upload.")};
$("pdf").onclick=()=>{
 if(!window.jspdf||!window.jspdf.jsPDF){note("PDF export is still loading. Try again in a moment.");return}
 const doc=new window.jspdf.jsPDF({orientation:"landscape",unit:"mm",format:"a4"}),t=tbl(),n=t.head.length;
 if(!doc.autoTable){note("PDF export is still loading. Try again in a moment.");return}
 doc.setFontSize(11);doc.text(title(),148.5,9,{align:"center"});
 doc.autoTable({head:[t.head],body:t.rows.map(r=>r.d?[{content:r.d,colSpan:n,styles:{fillColor:hx(C().day),textColor:tcr(C().day),fontStyle:"bold"}}]:r),startY:13,theme:"grid",styles:{fontSize:6,cellPadding:.8,overflow:"linebreak",textColor:20},headStyles:{fillColor:hx(C().head),textColor:tcr(C().head)},margin:{left:6,right:6,top:8,bottom:8},didParseCell:d=>{if(d.section!=="body")return;const r=S.roles[d.column.index-1];if(r&&r.col&&typeof d.row.raw[0]==="string")d.cell.styles.fillColor=hx(r.col).map(v=>Math.round(v*.35+166))}});
 sumBlocks().forEach(b=>{doc.addPage();doc.setFontSize(11);doc.text("Role rotation summary: "+b.t,148.5,9,{align:"center"});
  doc.autoTable({head:[b.head],body:b.body,startY:13,theme:"grid",styles:{fontSize:7,cellPadding:1,textColor:20},headStyles:{fillColor:[225,231,230],textColor:20},margin:{left:6,right:6}})});
 saveFile("jadual-kaunter-"+S.month+".pdf",doc.output("arraybuffer"))};
$("csv").onclick=()=>{const t=tbl();let d="";const L=[["Day",...t.head]];
 t.rows.forEach(r=>{if(r.d)d=r.d;else L.push([d,...r])});
 saveFile("jadual-kaunter-"+S.month+".csv","\ufeff"+L.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(",")).join("\n"))};
function setDuty(n){const r=$("dr").value,f=$("df").value,t=$("dt").value;if(!r||!f){note("Choose a duty and a start date.");return}
 days().filter(k=>k>=f&&k<=(t&&t>=f?t:f)&&!isPub(k)).forEach(k=>{(S.man[k]=S.man[k]||{})[r]=n;genDay(k)});render()}
$("da").onclick=()=>setDuty($("dn").value);$("dc").onclick=()=>setDuty("");
function wkey(k){const d=new Date(k+"T00:00");d.setDate(d.getDate()-((d.getDay()+6)%7));return key(d)}
function wkDays(w){const h=S.hol.split(/[\s,]+/),o=[];for(let i=0;i<5;i++){const d=new Date(w+"T00:00");d.setDate(d.getDate()+i);const k=key(d);if(!h.includes(k))o.push(k)}return o}
function wkPick(r,k){const w=wkey(k);S.wk=S.wk||{};const W=S.wk[w]=S.wk[w]||{};if(W[r.id])return W[r.id];
 const hist={};Object.keys(S.wk).forEach(x=>{const n=x!==w&&S.wk[x][r.id];if(n)hist[n]=(hist[n]||0)+1});
 const wd=wkDays(w);let b="",bk=1e9;
 S.staff.forEach(p=>{if(p.no[r.id]||(p.only&&p.only!==r.id))return;const lq=wd.filter(d=>[0,1,2].some(s=>off(p.n,d,s))).length;const v=(hist[p.n]||0)*10+lq*20+Math.random();if(v<bk){bk=v;b=p.n}});
 return W[r.id]=b}
function lv(k){const a=[],b=[];S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).forEach(l=>{const t=(l.lb||"CR").toUpperCase(),n=l.n.toUpperCase();
 if(l.y!=="full")b.push(n+" - "+l.y.toUpperCase()+" OFF"+(t==="CR"?"":" ("+t+")"));else if(t==="PELEPASAN"||t==="OFF")b.push(n+" - "+t);else a.push(n+" - "+t)});return {a,b}}
function C(){return Object.assign({day:"#0f6b74",head:"#e1e7e6",z1:"#ffffff",z2:"#eeeeee",lc1:"#2b6cd9",lc2:"#f28c1e"},S.col)}
function hx(h){return [1,3,5].map(i=>parseInt(h.slice(i,i+2),16))}
function tc(h){const [r,g,b]=hx(h);return (r*299+g*587+b*114)/1000>150?"#111111":"#ffffff"}
function tcr(h){return tc(h)==="#ffffff"?255:20}
function tintC(c){return c?` style="box-shadow:inset 0 0 0 999px color-mix(in srgb,${c} 30%,transparent)"`:""}
function tint(r){return tintC(r.col)}
function lcCol(ro,s){const L=ro.lb&&ro.lb[s];return L==="LC1"?C().lc1:L==="LC2"?C().lc2:""}
$("ps").onchange=()=>{const v=$("ps").value;if(!v)return;S.from=v;if(S.to&&S.to<v)S.to="";S.month=v.slice(0,7);sumSel="";render();autoView()};
$("pe").onchange=()=>{const v=$("pe").value;if(!v)return;if(v<P0()){note("The end date must be after the start date.");render();return}S.to=v;render();autoView()};
$("cd").onchange=()=>{S.col=Object.assign(C(),{z1:$("cd").value});render()};
$("cz").onchange=()=>{S.col=Object.assign(C(),{z2:$("cz").value});render()};
$("ch").onchange=()=>{S.col=Object.assign(C(),{head:$("ch").value});render()};
$("cr").onclick=()=>{delete S.col;S.roles.forEach(r=>delete r.col);render()};
function daysAll(){const o=[];for(let d=new Date(P0()+"T00:00"),e=new Date(P1()+"T00:00");d<=e;d.setDate(d.getDate()+1)){const w=d.getDay();if(w&&w<6&&(!RO||isHol(key(d))||S.plan[key(d)]))o.push(key(d))}return o}
function isHol(k){return S.hol.split(/[\s,]+/).includes(k)}
function holName(k){return (S.holn&&S.holn[k])||"Cuti Umum"}
function lv2(k){const a=[],o=[[],[],[]];S.leaves.filter(l=>k>=l.f&&k<=(l.t||l.f)).forEach(l=>{const t=(l.lb||"CR").toUpperCase(),n=l.n.toUpperCase(),x=t==="CR"?"":" ("+t+")";
 if(l.y==="hr"){[0,1,2].forEach(s=>{if(ov(k,s,l))o[s].push(n+" - OFF "+tf(l.ts)+" - "+tf(l.te)+(t==="CR"||t==="PELEPASAN"||t==="OFF"?"":x))})}else if(l.y==="am")o[0].push(n+" - AM OFF"+x);else if(l.y==="pm")o[2].push(n+" - PM OFF"+x);else if(t==="PELEPASAN"||t==="OFF")o[0].push(n+" - "+t);else a.push(n+" - "+t)});return {a,o}}
function ctext(k,s,ro){if(ro.wk)return (((S.wk||{})[wkey(k)]||{})[ro.id]||"").toUpperCase();
 if(!ro.s.includes(s))return "";
 const nm=((S.plan[k][s]||{})[ro.id]||[]).filter(Boolean).map(x=>x.toUpperCase()).join("/\n");
 return ro.fx?(nm?nm+"/\n":"")+ro.fx:(ro.lb&&ro.lb[s]&&nm?ro.lb[s]+": ":"")+nm}
function selH(k,s,r,i,v,bad,col){return `<select data-k="${k}" data-s="${s}" data-r="${r}" data-i="${i}"${locked||VIEW?" disabled":""}${bad?` class="${bad}"`:""}${col?` style="color:${col};font-weight:800"`:""}><option value=""></option>`+S.staff.map(p=>`<option value="${esc(p.n)}"${p.n===v?" selected":""}${off(p.n,k,s)?" disabled":""}>${esc(p.n.toUpperCase())}</option>`).join("")+"</select>"}
function lcMap(k,s){const m={};S.roles.filter(r=>r.ov&&r.lb&&r.lb[s]).forEach(r=>{const c=lcCol(r,s);if(c)((S.plan[k][s]||{})[r.id]||[]).forEach(n=>{if(n)m[n.toUpperCase()]=c})});return m}
function cellOf(k,s,ro,ed,rs){const act=ro.s.includes(s),lc=act?lcCol(ro,s):"",st=lc?tintC(lc):tint(ro),col=lc||ro.col,lm=ro.ov||!act?{}:lcMap(k,s);
 if(!act&&!ro.fx)return {t:"",rs,st,col};
 if(!ed)return {t:ctext(k,s,ro),rs,st,col,lcs:lm};
 const P=S.plan[k][s],a=P[ro.id]||[],d={};S.roles.filter(q=>!q.ov).forEach(q=>(P[q.id]||[]).forEach(n=>{if(n)d[n]=(d[n]||0)+1}));
 const pre=ro.lb&&ro.lb[s]?`<b${lc?` style="color:${lc}"`:""}>${esc(ro.lb[s])}:</b>&nbsp;`:"",fxd=act&&ro.fx?`<div class="nm"><b>${esc(ro.fx)}</b></div>`:"";
 const h=(a.length?a.map((v,i)=>`<div class="nm">${i?"":pre}${selH(k,s,ro.id,i,v,hideSt()?"":(!v&&!ro.mo?"emp":d[v]>1?"dup":""),lm[(v||"").toUpperCase()])}</div>`).join(""):(pre?`<div class="nm">${pre}</div>`:""))+fxd+(locked||VIEW?"":`<button type="button" class="x pl np" data-add="${k}|${s}|${ro.id}" aria-label="Add person">+</button>`);
 return {h,rs,st,col,lcs:lm}}
function build(ed){const rows=[],ds=daysAll(),cov={},nR=S.roles.length;
 ds.forEach((k,di)=>{if(ed&&!inView(k))return;const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,h=isHol(k),L=lv2(k),w=wkey(k);
  for(let s=0;s<3;s++){const r=[];
   if(!s)r.push({t:DN[dt.getDay()],rs:3,c:"dy c1"},{t:dt.getDate()+"/"+(dt.getMonth()+1),rs:3,c:"dy c2"});
   r.push({t:T[s],c:"tm c3"});
   if(h){if(!s)r.push({t:holName(k).toUpperCase(),rs:3,cs:nR+2,c:"hl"})}
   else{
    S.roles.forEach(ro=>{
     if(ro.wk){if(cov[ro.id+k])return;let n=0;for(let j=di;j<ds.length&&wkey(ds[j])===w&&!isHol(ds[j])&&(!ed||inView(ds[j]));j++){cov[ro.id+ds[j]]=1;n++}
      const nm=((S.wk||{})[w]||{})[ro.id]||"";r.push({t:nm.toUpperCase(),h:ed?`<div class="nm">${selH(k,ro.s[0],ro.id,0,nm,"")}</div>`:undefined,rs:3*n,st:tint(ro),col:ro.col});return}
     if(ro.mo){if(!s)r.push(cellOf(k,ro.s[0]||0,ro,ed,3));return}
     r.push(cellOf(k,s,ro,ed,1))});
    if(!s)r.push({t:L.a.join("\n"),rs:3,c:"lv"});
    r.push({t:L.o[s].join("\n"),c:"lv"})}
   r.cls=(di%2?"db":"da")+(s?"":" dstart");r.forEach(c=>{c.z=di%2;c.ds=!s});rows.push(r)}});
 return rows}
const thS=r=>r.col?` style="background:color-mix(in srgb,${r.col} 60%,#fff);color:#000"`:"";
function gridHtml(){let h="<thead><tr><th class='c1'>HARI</th><th class='c2'>TARIKH</th><th class='c3'>MASA</th>"+S.roles.map(r=>`<th${thS(r)}>${esc(r.n.toUpperCase()).replace(" (","<br>(")}</th>`).join("")+"<th>CR/KURSUS/<br>MESYUARAT</th><th>OFF/<br>PELEPASAN</th></tr></thead><tbody>";
 const BR=build(true);if(!BR.length)h+=`<tr><td colspan="${S.roles.length+5}">No days match the date you chose.</td></tr>`;
 BR.forEach(r=>{h+=`<tr class="${r.cls||""}">`+r.map(c=>`<td class="${c.c||""}"${c.rs>1?` rowspan="${c.rs}"`:""}${c.cs>1?` colspan="${c.cs}"`:""}${c.st||""}>${c.h!==undefined?c.h:esc(c.t||"").replace(/\n/g,"<br>")}</td>`).join("")+"</tr>"});
 return h+"</tbody>"}
const hsl=()=>S.hol.split(/[\s,]+/).filter(k=>k&&k>=P0()&&k<=P1()).sort();
const hdrs=()=>["HARI","TARIKH","MASA",...S.roles.map(r=>r.n.toUpperCase()),"CR/KURSUS/ MESYUARAT","OFF/ PELEPASAN"];
const notesArr=()=>(S.notes||"").split("\n").filter(x=>x.trim()).map((x,i)=>(i+1)+") "+x);
function notesHtml(){return `<div class="gn"><div><b>PH:</b>${hsl().map(k=>"<div>"+fd(k)+" - "+esc(holName(k))+"</div>").join("")}</div><div><b>Catatan:</b>${notesArr().map(x=>"<div>"+esc(x)+"</div>").join("")}</div></div><div class="sg"><div>Disediakan oleh<div class="ln"></div>${sigH(S.prep)}</div><div>Disemak &amp; Disahkan oleh<div class="ln"></div>${sigH(S.chk)}</div></div>`}
function sigA(t){const a=(t||"").split("\n");return ["( "+(a[0]||"")+" )",...a.slice(1)]}
function sigH(t){return sigA(t).map(esc).join("<br>")}
function sigRows(){const a=sigA(S.prep),b=sigA(S.chk),n=Math.max(a.length,b.length);return Array.from({length:n},(_,i)=>[a[i]||"","","","",b[i]||""])}
function mig5(x){if(x.v5)return false;x.roles.forEach(r=>{if(r.n==="Dispensing")r.ow=1});x.v5=1;return true}
function dblHist(rid,w0){const byW={};Object.keys(S.plan).forEach(d=>{const w=wkey(d);if(w>=w0)return;(((S.plan[d][2]||{})[rid])||[]).forEach(n=>{if(n){const m=byW[w]=byW[w]||{};m[n]=(m[n]||0)+1}})});
 const h={};Object.keys(byW).forEach(w=>{const ago=(new Date(w0)-new Date(w))/6048e5;Object.entries(byW[w]).forEach(([n,c])=>{if(c>=2)h[n]=(h[n]||0)+1+(ago<=8?1:0)})});return h}
let VM="",fsOn=false,Z=1,VF="",VT="",sumOpen=false;
function saveLive(){if(VIEW){const k=S,v=VIEW;S=LIVE;VIEW="";persist();S=k;VIEW=v}else persist()}
function pubOnly(){return RO||locked}
function latestPub(){return Object.values((VIEW?LIVE:S).pubs||{}).sort((a,b)=>b.from.localeCompare(a.from))[0]}
function hideSt(){return (RO||locked)&&S.showStats===false&&!sumOpen}
function inView(k){return (!VF||k>=VF)&&(!(VT||VF)||k<=(VT||VF))}try{VM=localStorage.getItem("jkView")||""}catch(e){}if(!VM)VM=(window.innerWidth||1200)<700?"mobile":"web";
function applyZ(){document.documentElement.style.setProperty("--z",String(Z*(fsOn?1.3:1)))}
function mCell(k,s,ro){const a=((S.plan[k][s]||{})[ro.id]||[]).filter(Boolean),lm=ro.ov?{}:lcMap(k,s),lc=lcCol(ro,s);
 const parts=a.map(n=>`<span${lm[n.toUpperCase()]?` style="color:${lm[n.toUpperCase()]};font-weight:800"`:""}>${esc(n.toUpperCase())}</span>`);if(ro.fx)parts.push(esc(ro.fx));
 return {h:(ro.lb&&ro.lb[s]&&a.length?`<b style="color:${lc||"inherit"};flex:none">${esc(ro.lb[s])}:</b> `:"")+parts.join("/ ")}}
function mobileHtml(){let h="";daysAll().forEach((k,di)=>{if(!inView(k))return;const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,L=lv2(k),w=wkey(k);
 h+=`<div class="md ${di%2?"db":"da"}"><div class="mh">${DN[dt.getDay()]} ${dt.getDate()}/${dt.getMonth()+1}</div>`;
 if(isHol(k)){h+=`<div class="ms hl">${esc(holName(k).toUpperCase())}</div></div>`;return}
 const nm=r=>r.wk?(((S.wk||{})[w]||{})[r.id]||""):((((S.plan[k][r.s[0]||0])||{})[r.id]||[])[0]||"");
 const day=S.roles.filter(r=>r.mo||r.wk).sort((a,b)=>(b.mo?1:0)-(a.mo?1:0)).map(r=>{const n=nm(r);return n||r.mo?`<div class="mr"><b>${esc(r.n)}</b><span>${n?esc(n.toUpperCase()):"-"}</span></div>`:""}).join("");
 if(day)h+=`<div class="ms">${day}</div>`;
 for(let s=0;s<3;s++){const rows=S.roles.filter(r=>!r.wk&&!r.mo&&!r.ov&&r.s.includes(s)).map(r=>{const c=mCell(k,s,r);return c.h?`<div class="mr"><b>${esc(r.n)}</b><span>${c.h}</span></div>`:""}).join("");
  h+=`<div class="ms"><div class="mt">${T[s]}</div>${rows}${L.o[s].length?`<div class="mr"><b>OFF / PELEPASAN</b><span>${L.o[s].map(esc).join("<br>")}</span></div>`:""}</div>`}
 if(L.a.length)h+=`<div class="ms"><div class="mr"><b>CR / KURSUS / MESYUARAT</b><span>${L.a.map(esc).join("<br>")}</span></div></div>`;
 const lcr=[];S.roles.filter(r=>r.ov&&r.lb).forEach(r=>r.s.forEach(s=>{const a=((S.plan[k][s]||{})[r.id]||[]).filter(Boolean);if(a.length&&r.lb[s]){const c=lcCol(r,s);lcr.push(`<div class="mr" style="background:color-mix(in srgb,${c||"#888"} 25%,transparent);border-radius:4px;padding:2px 4px"><b style="color:${c||"inherit"}">${esc(r.lb[s])}</b><span>${a.map(n=>esc(n.toUpperCase())).join("/ ")}</span></div>`)}}));
 if(lcr.length)h+=`<div class="ms">${lcr.join("")}</div>`;
 h+="</div>"});return h||'<p class="mu">No days in this period.</p>'}
$("vd1").onchange=()=>{VF=$("vd1").value;render()};$("vd2").onchange=()=>{VT=$("vd2").value;render()};
$("vdx").onclick=()=>{VF=VT="";render()};$("vdt").onclick=()=>{VF=key(new Date());VT="";render()};
$("vm").onchange=()=>{VM=$("vm").value;try{localStorage.setItem("jkView",VM)}catch(e){}render()};
$("fs").onclick=()=>{fsOn=!fsOn;$("sc1").classList.toggle("full",fsOn);document.body.classList.toggle("fso",fsOn);$("fs").textContent=fsOn?"Close":"Open bigger";applyZ()};
$("zi").onclick=()=>{Z=Math.min(2,Z+.15);applyZ()};$("zo").onclick=()=>{Z=Math.max(.6,Z-.15);applyZ()};
document.addEventListener("keydown",e=>{if(e.key==="Escape"&&fsOn)$("fs").onclick()});
function tm(t){return +t.slice(0,2)*60+ +t.slice(3,5)}
function tf(t){const h=+t.slice(0,2);return (h%12||12)+(t.slice(3,5)==="00"?"":"."+t.slice(3,5))+(h<12?"AM":"PM")}
function ov(k,s,l){const R=new Date(k+"T00:00").getDay()===5?[[480,630],[630,735],[885,1020]]:[[480,630],[630,780],[840,1020]];return tm(l.ts)<R[s][1]&&tm(l.te)>R[s][0]}
function isPub(k){return Object.values(S.pubs||{}).some(p=>k>=p.from&&k<=p.to)}
function pubLabel(p){return p.from.slice(0,7)===p.to.slice(0,7)?MONL(p.from.slice(0,7)):fd(p.from)+" - "+fd(p.to)}
function enterView(id){const p=((VIEW?LIVE:S).pubs||{})[id];if(!p)return;if(!VIEW)LIVE=S;const v=JSON.parse(JSON.stringify(p.d));v.from=p.from;v.to=p.to;v.month=p.from.slice(0,7);v.pubs=LIVE.pubs;v.pw=LIVE.pw;v.exMax=LIVE.exMax;v.showStats=LIVE.showStats;v.man=v.man||{};v.wk=v.wk||{};v.leaves=v.leaves||[];VIEW=id;S=v;sumSel="";lockUI();render()}
function exitView(){if(!VIEW)return;S=LIVE;LIVE=null;VIEW="";sumSel="";lockUI();render()}
function autoView(){const p=Object.values(S.pubs||{}).find(q=>q.from===P0()&&q.to===P1());if(p)enterView(p.id)}
function publish(){if(VIEW||RO)return;const f=P0(),t=P1(),ks=Object.keys(S.plan).filter(k=>k>=f&&k<=t);
 if(!ks.length){note("Nothing to publish for this period.");return}
 if(Object.values(S.pubs||{}).some(p=>p.from<=t&&p.to>=f)){note("This period overlaps a jadual that is already published.");return}
 const d={roles:S.roles,staff:S.staff,hol:S.hol,holn:S.holn,leaves:S.leaves.filter(l=>l.f<=t&&(l.t||l.f)>=f),notes:S.notes,prep:S.prep,chk:S.chk,col:S.col,title:S.title,plan:{},man:{},wk:{}};
 ks.forEach(k=>{d.plan[k]=S.plan[k];if(S.man&&S.man[k])d.man[k]=S.man[k]});
 Object.keys(S.wk||{}).forEach(w=>{if(w>=wkey(f)&&w<=t)d.wk[w]=S.wk[w]});
 const id=f+"_"+t;S.pubs=S.pubs||{};S.pubs[id]={id,from:f,to:t,at:Date.now(),d:JSON.parse(JSON.stringify(d))};
 save();note("Published. Now press Download updated page and replace the file on your web host, so staff see it.");enterView(id)}
function pubOff(del){if(!VIEW||RO)return;const id=VIEW,p=LIVE.pubs[id];S=LIVE;LIVE=null;VIEW="";
 if(del&&p){Object.keys(S.plan).forEach(k=>{if(k>=p.from&&k<=p.to)delete S.plan[k]});Object.keys(S.wk||{}).forEach(w=>{if(w>=wkey(p.from)&&w<=p.to)delete S.wk[w]});Object.keys(S.man||{}).forEach(k=>{if(k>=p.from&&k<=p.to)delete S.man[k]})}
 delete S.pubs[id];unp=0;note(del?"Published jadual deleted.":"Unpublished. You can edit this jadual again.");save();lockUI();render()}
function unpublish(del){if(!VIEW||RO)return;const m=del?"delpub":"unpub";
 if(S.pw){openPw(m);return}
 if(unp!==m){unp=m;note(del?"Select Delete again to confirm. This removes the published jadual and its schedule.":"Select Unpublish to edit again to confirm. The jadual will become editable.");setTimeout(()=>{unp=0},6000);return}
 pubOff(del)}
$("pb").onchange=()=>{const v=$("pb").value;if(v)enterView(v);else exitView()};
function downloadPage(){const L=VIEW?LIVE:S,el=document.getElementById("jktpl");
 if(!el||!el.textContent){note("This copy of the page can\u2019t build the file.");return}
 if(!L.pw){note("Set a password first, so staff only see the published jadual.");return}
 if(!Object.keys(L.pubs||{}).length){note("Publish at least one jadual first.");return}
 const o=Object.assign({},L);o.plan={};o.man={};o.wk={};o.leaves=[];
 const RS="</scr"+"ipt",ES="<\\/scr"+"ipt",T=el.textContent.split(ES).join(RS),mk="<div id=\"jk-"+"slot\" hidden></div>",
 seed=JSON.stringify(o).split("<").join("\\u003c"),
 tpl="<scr"+"ipt type=\"text/plain\" id=\"jktpl\">"+T.split(RS).join(ES)+RS+">",
 html=T.replace("__JK_"+"ED__",()=>seed).replace(mk,()=>tpl);
 saveFile("index.html",html,"Saved index.html. Replace the file on your web host with it so staff see the update.")}
$("vf").onclick=downloadPage;
$("usm").onclick=()=>{note("");openPw("sum")};
$("ss").onchange=()=>{const L=VIEW?LIVE:S;L.showStats=S.showStats=$("ss").checked;saveLive();render()};
$("pub").onclick=publish;$("unp").onclick=()=>unpublish(false);$("dpb").onclick=()=>unpublish(true);
function renameStaff(i,nn){const p=S.staff[i],old=p.n;if(!nn||nn===old||S.staff.some(x=>x.n===nn)){render();return}
 p.n=nn;Object.values(S.plan).forEach(day=>day.forEach(ss=>{for(const r in ss)ss[r]=ss[r].map(x=>x===old?nn:x)}));
 S.leaves.forEach(l=>{if(l.n===old)l.n=nn});[S.man,S.wk].forEach(m=>Object.values(m||{}).forEach(o=>{for(const r in o)if(o[r]===old)o[r]=nn}));render()}
$("nt").onchange=()=>{S.notes=$("nt").value;render()};$("sp").onchange=()=>{S.prep=$("sp").value;render()};$("sc").onchange=()=>{S.chk=$("sc").value;render()};
$("l1").onchange=()=>{S.col=Object.assign(C(),{lc1:$("l1").value});render()};$("l2").onchange=()=>{S.col=Object.assign(C(),{lc2:$("l2").value});render()};
$("pdf").onclick=()=>{
 if(!window.jspdf||!window.jspdf.jsPDF){note("PDF export is still loading. Try again in a moment.");return}
 const doc=new window.jspdf.jsPDF({orientation:"landscape",unit:"mm",format:"a4"});
 if(!doc.autoTable){note("PDF export is still loading. Try again in a moment.");return}
 const hd=S.col?hx(C().head):[217,217,217],dy=S.col?hx(C().day):[255,255,255];
 const body=build(false).map(r=>r.map(c=>({content:c.t,lcs:c.lcs,rowSpan:c.rs||1,colSpan:c.cs||1,styles:Object.assign({fillColor:hx(c.z?C().z2:C().z1),lineWidth:c.ds?{top:.7,right:.15,bottom:.15,left:.15}:.15},(c.c||"").startsWith("dy")?{fontStyle:"bold"}:{},c.c==="hl"?{fontStyle:"bold",fontSize:9}:{},c.col?{fillColor:hx(c.col).map(v=>Math.round(v*.35+166))}:{})})));
 doc.setFontSize(11);doc.setFont(undefined,"bold");doc.text(title(),148.5,9,{align:"center"});
 doc.autoTable({head:[hdrs()],body,startY:13,theme:"grid",styles:{fontSize:5.5,cellPadding:.7,halign:"center",valign:"middle",lineColor:[40,40,40],lineWidth:.15,textColor:0,overflow:"linebreak"},headStyles:{fillColor:hd,textColor:S.col?tcr(C().head):0},margin:{left:5,right:5,top:8,bottom:8},
  didParseCell:d=>{const r=d.cell.raw;if(d.section==="body"&&r&&r.lcs&&d.cell.getTextPos&&d.cell.text.some(t=>r.lcs[t.replace(/\/\s*$/,"").trim()]))d.cell.styles.textColor=d.cell.styles.fillColor},
  didDrawCell:d=>{try{const r=d.cell.raw;if(d.section!=="body"||!r||!r.lcs||!d.cell.text.some(t=>r.lcs[t.replace(/\/\s*$/,"").trim()]))return;
   const p=d.cell.getTextPos(),fs=d.cell.styles.fontSize||5.5,lh=fs*(d.doc.getLineHeightFactor?d.doc.getLineHeightFactor():1.15)/d.doc.internal.scaleFactor;
   d.doc.setFontSize(fs);d.doc.setFont(undefined,d.cell.styles.fontStyle||"normal");
   d.cell.text.forEach((t,i)=>{const c=r.lcs[t.replace(/\/\s*$/,"").trim()];d.doc.setTextColor(...(c?hx(c):[0,0,0]));d.doc.text(t,p.x,p.y+i*lh,{align:"center",baseline:"top"})});d.doc.setTextColor(0)}catch(e){}}});
 let y=doc.lastAutoTable.finalY+5;doc.setFont(undefined,"normal");doc.setFontSize(7);
 ["PH:",...hsl().map(k=>fd(k)+" - "+holName(k)),"","Catatan:",...notesArr()].flatMap(t=>doc.splitTextToSize(t,280)).forEach(t=>{if(y>200){doc.addPage();y=12}doc.text(t,8,y);y+=3.4});
 if(y>180){doc.addPage();y=14}y+=8;
 [[70,"Disediakan oleh",S.prep],[220,"Disemak & Disahkan oleh",S.chk]].forEach(([x,t,n])=>{doc.text(t,x,y,{align:"center"});doc.text(".............................................",x,y+14,{align:"center"});doc.text(sigA(n),x,y+18,{align:"center"})});
 sumBlocks().forEach(b=>{doc.addPage();doc.setFontSize(11);doc.text("Role rotation summary: "+b.t,148.5,9,{align:"center"});
  doc.autoTable({head:[b.head],body:b.body,startY:13,theme:"grid",styles:{fontSize:7,cellPadding:1,textColor:20},headStyles:{fillColor:[225,231,230],textColor:20},margin:{left:6,right:6}})});
 saveFile("jadual-kaunter-"+S.month+".pdf",doc.output("arraybuffer"))};
$("xl").onclick=()=>{
 if(!window.XLSX){note("Excel export is still loading. Try again in a moment.");return}
 const H=hdrs(),aoa=[[title()],[],H],mg=[{s:{r:0,c:0},e:{r:0,c:H.length-1}}];let occ=[];
 build(false).forEach((r,ri)=>{const row=[],prev=occ.slice(),news=[];let c=0;
  r.forEach(cell=>{while(prev[c]>0)c++;row[c]=(cell.t||"").replace(/\n/g," ");const rs=cell.rs||1,cs=cell.cs||1;if(rs>1||cs>1)mg.push({s:{r:3+ri,c},e:{r:3+ri+rs-1,c:c+cs-1}});for(let i=0;i<cs;i++)news.push([c+i,rs-1]);c+=cs});
  occ=prev.map(v=>v>0?v-1:0);news.forEach(([i,v])=>{occ[i]=v});aoa.push(Array.from(row,x=>x===undefined?"":x))});
 aoa.push([],["PH:"],...hsl().map(k=>[fd(k)+" - "+holName(k)]),[],["Catatan:"],...notesArr().map(x=>[x]),[],["Disediakan oleh","","","","Disemak & Disahkan oleh"],[],...sigRows());
 const ws=XLSX.utils.aoa_to_sheet(aoa),wb=XLSX.utils.book_new();ws["!merges"]=mg;ws["!cols"]=H.map((h,i)=>({wch:i<2?10:i===2?20:18}));
 XLSX.utils.book_append_sheet(wb,ws,"Jadual");
 const sa=[];sumBlocks().forEach(b=>{sa.push(["Role rotation summary: "+b.t],b.head,...b.body,[])});
 if(sa.length)XLSX.utils.book_append_sheet(wb,XLSX.utils.aoa_to_sheet(sa),"Summary");
 saveFile("jadual-kaunter-"+S.month+".xlsx",XLSX.write(wb,{bookType:"xlsx",type:"array"}),"Saved. To use it in Google Sheets, choose File > Import > Upload.")};
$("csv").onclick=()=>{const L=[hdrs()],mgd=ro=>ro.wk||ro.mo;
 daysAll().forEach(k=>{const dt=new Date(k+"T00:00"),T=dt.getDay()===5?TF:TN,h=isHol(k),X=lv2(k);
  for(let s=0;s<3;s++)L.push([s?"":DN[dt.getDay()],s?"":dt.getDate()+"/"+(dt.getMonth()+1),T[s],...S.roles.map((ro,i)=>h?(!s&&!i?holName(k).toUpperCase():""):((mgd(ro)&&s)?"":ctext(k,mgd(ro)?(ro.s[0]||0):s,ro)).replace(/\n/g," ")),h||s?"":X.a.join("; "),h?"":X.o[s].join("; ")])});
 saveFile("jadual-kaunter-"+S.month+".csv","\ufeff"+L.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(",")).join("\n"))};
$("df").value=`${S.month}-01`;
$("ti").value=S.title===undefined?"JADUAL KAUNTER DI FARMASI KK BANDAR KOTA TINGGI":S.title;
$("ti").onchange=()=>{S.title=$("ti").value;save()};
function MONL(m){return MON[+m.slice(5)-1]+" "+m.slice(0,4)}
function stats(m){const c={};S.staff.forEach(p=>c[p.n]={t:0});
 for(const k in S.plan){if(m!=="all"&&k.slice(0,7)!==m)continue;
  S.plan[k].forEach(ss=>{for(const r in ss)(S.roles.some(q=>q.id===r&&q.mo)?[]:ss[r]).forEach(n=>{if(c[n]){c[n][r]=(c[n][r]||0)+1;c[n].t++}})})}
 return c}
function sumBlocks(){if(hideSt())return [];const ms=[...new Set(Object.keys(S.plan).map(k=>k.slice(0,7)))].sort();if(ms.length>1)ms.push("all");
 return ms.map(m=>{const c=stats(m);return {t:m==="all"?"All months combined":MONL(m),head:["Staff",...S.roles.filter(r=>!r.mo).map(r=>r.n),"Total"],
  body:S.staff.map(p=>{const t=c[p.n].t;return [p.n,...S.roles.filter(r=>!r.mo).map(r=>p.no[r.id]||!r.c?"–":(t?Math.round((c[p.n][r.id]||0)/t*100):0)+"% ("+(c[p.n][r.id]||0)+")"),t]})}})}
$("sw").onchange=()=>{sumSel=$("sw").value;render()};
const sha=async s=>[...new Uint8Array(await crypto.subtle.digest("SHA-256",new TextEncoder().encode("jk|"+s)))].map(x=>x.toString(16).padStart(2,"0")).join("");
const lockUI=()=>{if(RO)locked=true;document.body.classList.toggle("lk",locked||!!VIEW);$("lock").hidden=RO;$("lock").textContent=!S.pw?"Set password":locked?"Unlock editing":"Lock editing";$("pwc").hidden=$("pwr").hidden=RO||!!VIEW||!(S.pw&&!locked);$("lkn").hidden=!(locked||VIEW);$("lkn").textContent=VIEW?"Published jadual ("+pubLabel(S.pubs[VIEW])+"). This version is fixed.":RO?"View only. This schedule is shared by its owner.":"Editing is locked. You can view and export only.";$("unp").hidden=$("dpb").hidden=!(VIEW&&!RO&&!locked);$("vf").hidden=$("ssl").hidden=RO||locked;$("usm").hidden=!(hideSt()&&S.pw)};
let pm="";
const openPw=m=>{pm=m;$("pwb").hidden=false;$("pw1").value=$("pw2").value="";$("pw1").placeholder=m==="unlock"||m==="unpub"||m==="delpub"||m==="sum"?"Password":m==="remove"?"Current password":"New password";$("pw2").hidden=!(m==="set"||m==="change");$("pwok").textContent={set:"Save password",change:"Save password",unlock:"Unlock",unpub:"Unpublish",delpub:"Delete",sum:"Show summary",remove:"Remove password"}[m];$("pw1").focus()};
$("lock").onclick=()=>{if(RO)return;note("");if(!S.pw)openPw("set");else if(locked)openPw("unlock");else{locked=true;lockUI();render()}};
$("pwc").onclick=()=>openPw("change");$("pwr").onclick=()=>openPw("remove");$("pwx").onclick=()=>{$("pwb").hidden=true};
$("pwok").onclick=async()=>{const a=$("pw1").value;if(!a){note("Enter a password.");return}
 try{
  if(pm==="set"||pm==="change"){if(a.length<4){note("Use at least 4 characters.");return}if(a!==$("pw2").value){note("The two passwords don’t match.");return}{const T=VIEW?LIVE:S;T.pw=S.pw=await sha(a)}if(pm==="set")locked=true;note("Password saved.")}
  else{if(await sha(a)!==S.pw){note("Wrong password.");return}if(pm==="unlock")locked=false;else if(pm==="sum"){sumOpen=true}else if(pm==="unpub"||pm==="delpub"){pubOff(pm==="delpub")}else{delete S.pw;if(VIEW)delete LIVE.pw;locked=false}note(pm==="unlock"?"Editing unlocked.":pm==="remove"?"Password removed.":pm==="sum"?"Summary unlocked for this visit.":pm==="delpub"?"Published jadual deleted.":"Unpublished. You can edit this jadual again.")}
 }catch(e){note("Passwords can’t be used in this view.");return}
 $("pwb").hidden=true;saveLive();if(pm==="unlock"&&VIEW){exitView();return}lockUI();render()};
["pw1","pw2"].forEach(i=>$(i).addEventListener("keydown",e=>{if(e.key==="Enter")$("pwok").click()}));
[$("cal"),$("ln"),$("sm"),$("rl"),$("dr"),$("cd"),$("nt")].forEach(e=>e.closest(".c").classList.add("ed"));
["regen","dirty","pub"].forEach(i=>$(i).classList.add("ed"));$("ti").closest("label").classList.add("ed");
lockUI();
$("lf").value=`${S.month}-01`;
if(mig)genAll();
render();
function prune(){const src=VIEW?LIVE:S,o=Object.assign({},src),cut=key(new Date(Date.now()-400*864e5));o.plan={};Object.keys(src.plan).forEach(k=>{if(k>=cut)o.plan[k]=src.plan[k]});return o}
function pushRemote(){if(!DOC||RO)return;clearTimeout(wTimer);wTimer=setTimeout(async()=>{
 if(busy){pushRemote();return}
 const j=JSON.stringify(prune());if(j===remoteSig)return;if(j.length>250000){note("Shared storage is almost full. Unpublish an old jadual to free space.");return}busy=true;remoteSig=j;
 try{await DOC.set({json:j})}catch(e){remoteSig="";if(e&&e.code==="invalid_argument"){RO=true;lockUI();render();note("View only: you can’t save changes to the shared schedule.")}else note("Could not save to the shared schedule ("+((e&&e.code)||"error")+").")}
 busy=false},900)}
function adopt(j){let x;try{x=JSON.parse(j)}catch(e){return}if(!x||!x.roles||!x.staff||!x.plan)return;remoteSig=j;x.pubs=x.pubs||{};const m5=mig5(x);if(VIEW){LIVE=x;if(x.pubs[VIEW])S.pubs=x.pubs;else{S=x;LIVE=null;VIEW=""}}else{S=x;if(m5&&!RO)genAll()}locked=RO||!!x.pw;if(RO&&!VIEW){const l=Object.values(x.pubs).sort((a,b)=>b.from.localeCompare(a.from))[0];if(l){enterView(l.id);return}}lockUI();render()}
["mo","yr","ps","pe"].forEach(i=>$(i).closest("label").classList.add("ed"));
(async()=>{try{
 if(!window.claude||!claude.use)return;
 const [db,user]=await Promise.all([claude.use("db"),claude.use("user")]);
 if(!db)return;
 if(user&&(await user.canEdit())===false)RO=true;
 DOC=db.doc("app/state");
 const snap=await DOC.get();
 if(snap.exists&&snap.data().json)adopt(snap.data().json);else if(!RO)pushRemote();
 if(RO){lockUI();render()}
 DOC.onSnapshot(s=>{if(s.exists&&s.data().json&&s.data().json!==remoteSig)adopt(s.data().json)},()=>{});
}catch(e){}})();
})();
</script>
</body>
</html>
