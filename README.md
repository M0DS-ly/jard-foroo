[Uploading index.html…]()
<!doctype html><html lang="ar" dir="rtl"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>body{margin:0}[hidden]{display:none!important}</style><title>منظومة جرد الفروع</title><meta name="robots" content="noindex"></head><body><title>منظومة جرد الفروع</title>
<meta name="claude:viewport-fit-sides" content="cover">
<meta name="claude:search" content="منظومة لجرد فروع صندوق التأمين الصحي العام: خطة الجرد، سجلات الأصول والعهد، الفروقات، التوصيات، وتقارير Excel. واجهة عربية برتقالية.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800&family=Tajawal:wght@400;500;700&display=swap">
<style>
/* Layout: dark right-hand sidebar (tabs on phones), orange title band with actions, tinted status cards, one table per view. Orange = brand; green/red = settlement state only. */
:root{
  --bg:#EEF0F4; --surface:#FFFFFF; --ink:#1B2230; --muted:#5C6575; --line:#DCE0E7;
  --accent:#E8751A; --accent-ink:#FFFFFF; --band-a:#F6A04A; --band-b:#EC8528; --band-ink:#2A1600;
  --side:#1E2A3B; --side-ink:#E6EBF3; --side-mute:#9FB0C6; --side-line:#2F3F55;
  --green:#176B3F; --green-bg:#E1F4E8; --red:#A8201A; --red-bg:#FBE6E3; --amber:#8A5300; --amber-bg:#FFF0D6; --blue:#1D4FA8; --blue-bg:#E4ECFA;
  --overlay:rgba(20,24,32,.55);
  --font:'Tajawal','Segoe UI',Tahoma,Arial,sans-serif;
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#0F131A; --surface:#1A202B; --ink:#E9ECF1; --muted:#A0A8B6; --line:#2B3342;
  --accent:#F29345; --accent-ink:#1A0E00; --band-a:#B2580F; --band-b:#8E460B; --band-ink:#FFF3E6;
  --side:#121823; --side-ink:#E6EBF3; --side-mute:#8EA0B8; --side-line:#26344A;
  --green:#6FD3A0; --green-bg:#15301F; --red:#FF9A91; --red-bg:#381C1B; --amber:#F2C27A; --amber-bg:#3A2C15; --blue:#8DB4FF; --blue-bg:#17284A; --overlay:rgba(0,0,0,.65); color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#0F131A; --surface:#1A202B; --ink:#E9ECF1; --muted:#A0A8B6; --line:#2B3342;
  --accent:#F29345; --accent-ink:#1A0E00; --band-a:#B2580F; --band-b:#8E460B; --band-ink:#FFF3E6;
  --side:#121823; --side-ink:#E6EBF3; --side-mute:#8EA0B8; --side-line:#26344A;
  --green:#6FD3A0; --green-bg:#15301F; --red:#FF9A91; --red-bg:#381C1B; --amber:#F2C27A; --amber-bg:#3A2C15; --blue:#8DB4FF; --blue-bg:#17284A; --overlay:rgba(0,0,0,.65); color-scheme:dark}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--ink);font-family:var(--font);font-size:15px;line-height:1.6;direction:rtl}
.gut{padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.band{background:linear-gradient(90deg,var(--band-a),var(--band-b));color:var(--band-ink)}
.band-in{max-width:1360px;margin:auto;padding-block:16px;display:flex;flex-wrap:wrap;gap:12px 20px;align-items:center}
.brand{display:flex;gap:12px;align-items:center;flex:1;min-width:240px}
.emblem{width:46px;height:46px;border-radius:12px;background:var(--band-ink);color:var(--band-a);display:grid;place-items:center;flex:none}
.band h1{margin:0;font-size:21px;font-weight:700;line-height:1.3}
.band p{margin:0;font-size:13px;opacity:.92}
.band-acts{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.save-pill{display:inline-flex;gap:6px;align-items:center;padding:4px 12px;border-radius:99px;background:rgba(255,255,255,.88);color:#14532D;font-size:13px;font-weight:600}
.save-pill.warn{color:#7A3E00}
.dot{width:8px;height:8px;border-radius:50%;background:currentColor}
.shell{max-width:1360px;margin:auto;display:grid;grid-template-columns:240px minmax(0,1fr);gap:20px;padding-block:20px;align-items:start}
aside{background:var(--side);color:var(--side-ink);border-radius:14px;padding:14px;display:flex;flex-direction:column;gap:6px;position:sticky;top:12px}
aside .grp{font-size:12px;color:var(--side-mute);padding:6px 10px 2px;font-weight:600}
aside button.nav{font:inherit;text-align:right;color:var(--side-ink);background:transparent;border:0;border-radius:9px;padding:10px 12px;cursor:pointer;display:flex;justify-content:space-between;align-items:center;gap:8px}
aside button.nav:hover{background:var(--side-line)}
aside button.nav[aria-current="page"]{background:var(--accent);color:var(--accent-ink);font-weight:700}
aside .count{font-size:12px;padding:0 8px;border-radius:99px;background:var(--accent);color:var(--accent-ink);font-weight:700}
aside button.nav[aria-current="page"] .count{background:var(--accent-ink);color:var(--accent)}
aside hr{border:0;border-top:1px solid var(--side-line);margin:8px 0;width:100%}
aside select{width:100%;background:var(--surface);color:var(--ink);border-color:transparent}
main{min-width:0;display:flex;flex-direction:column;gap:16px}
.head h2{margin:0;font-size:20px}
.sub{color:var(--muted);font-size:14px;margin:2px 0 0;max-width:80ch}
.card-top{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:16px;position:relative;overflow:hidden;display:flex;flex-direction:column;gap:14px}
.card-top::before{content:"";position:absolute;inset:0 0 auto 0;height:4px;background:linear-gradient(90deg,var(--accent),#D64545,#7A5AC8)}
.controls{display:flex;flex-wrap:wrap;gap:12px;align-items:end}
.controls label,label.f{display:flex;flex-direction:column;gap:4px;font-size:13px;color:var(--muted);min-width:0}
select,input,textarea{font:inherit;color:var(--ink);background:var(--surface);border:1.5px solid var(--line);border-radius:9px;padding:8px 10px;min-width:0;max-width:100%}
input[type=number]{width:120px}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.btn{font:inherit;font-weight:600;padding:8px 15px;border-radius:9px;border:1.5px solid var(--line);background:var(--surface);color:var(--ink);cursor:pointer;display:inline-flex;gap:6px;align-items:center;white-space:nowrap}
.btn:hover{border-color:var(--accent)}
.btn.primary{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn.danger{color:var(--red);border-color:var(--red)}
.card-top .btn.green{background:#17803F;border-color:#17803F;color:#fff}
.btn.small{padding:3px 11px;font-size:13.5px;font-weight:500}
.btn:disabled{opacity:.45;cursor:not-allowed}
.band .btn{background:rgba(255,255,255,.9);color:#1B2230;border-color:transparent}
.band .btn.green{background:#17803F;color:#fff}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px}
.kpi{border-radius:13px;padding:14px 16px;min-width:0}
.kpi .n{font-size:32px;font-weight:700;line-height:1.2;font-variant-numeric:tabular-nums;direction:ltr;text-align:right;unicode-bidi:isolate}
.kpi .t{font-weight:700}.kpi .d{font-size:13px;opacity:.85}
.kpi.red{background:var(--red-bg);color:var(--red)}.kpi.green{background:var(--green-bg);color:var(--green)}.kpi.amber{background:var(--amber-bg);color:var(--amber)}.kpi.blue{background:var(--blue-bg);color:var(--blue)}.kpi.plain{background:var(--surface);border:1px solid var(--line)}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:14px;overflow:hidden}
.panel-h{padding:12px 16px;border-bottom:1px solid var(--line);display:flex;flex-wrap:wrap;gap:10px;align-items:center}
.panel-h b{flex:1;min-width:160px}
.scroll{overflow-x:auto}
table{border-collapse:collapse;width:100%;font-variant-numeric:tabular-nums}
th{background:var(--bg);font-size:13px;font-weight:600;color:var(--muted);text-align:right;padding:10px 12px;white-space:nowrap}
td{padding:10px 12px;border-top:1px solid var(--line);white-space:nowrap;vertical-align:middle}
td.name{white-space:normal;min-width:230px;font-weight:600}
td.num,th.num{text-align:left;direction:ltr;unicode-bidi:isolate}
tr.neg td{background:var(--red-bg);color:var(--red)}
tr.pos td{background:var(--green-bg);color:var(--green);font-weight:600}
tr.tot td{font-weight:700;background:var(--bg);color:var(--ink)}
tr.dup td{color:var(--red);font-weight:600}
tr.dup.extra td{background:var(--red-bg)}
tr.dup.first td{border-top:2px solid var(--red)}
td.dec{white-space:normal;background:var(--surface)!important;color:var(--ink)!important;min-width:150px}
.pill{display:inline-block;padding:1px 10px;border-radius:99px;font-size:13px;font-weight:600}
.pill.red{background:var(--red);color:var(--surface)}.pill.green{background:var(--green);color:var(--surface)}.pill.grey{background:var(--line);color:var(--ink)}
.acts{display:flex;gap:6px}
.legend{display:flex;gap:16px;flex-wrap:wrap;font-size:14px}
.legend i{display:inline-block;width:14px;height:14px;border-radius:3px;margin-inline-end:6px;vertical-align:-2px}
.note{background:var(--amber-bg);color:var(--ink);border-radius:10px;padding:10px 14px;font-size:14.5px;max-width:95ch}
.bars{display:flex;flex-direction:column;gap:7px;padding:14px 16px}
.bar-row{display:grid;grid-template-columns:minmax(120px,230px) minmax(0,1fr) 90px;gap:10px;align-items:center;font-size:14px}
.bar-row .nm{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.bar-track{height:14px;background:var(--bg);border-radius:7px;position:relative;direction:rtl}
.bar-fill{position:absolute;inset-block:0;right:0;border-radius:7px}
.bar-fill.red{background:var(--red)}.bar-fill.green{background:var(--green)}
.bar-row .v{text-align:left;direction:ltr;font-weight:600;font-variant-numeric:tabular-nums}
.items{display:flex;flex-direction:column;gap:10px}
.item{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:12px 16px}
.item h3{margin:0 0 4px;font-size:16px}.item p{margin:2px 0;font-size:14.5px}.item .act{color:var(--muted)}
.overlay{position:fixed;inset:0;background:var(--overlay);display:flex;align-items:flex-start;justify-content:center;overflow:auto;z-index:50;padding:20px 16px}
.modal{background:var(--surface);border-radius:14px;width:min(640px,100%);padding:18px;display:flex;flex-direction:column;gap:14px}
.modal h2{margin:0;font-size:18px;display:flex;justify-content:space-between;align-items:center;gap:10px}
.grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px}
.toolbar{display:flex;flex-wrap:wrap;gap:10px;align-items:center}
.toast{position:fixed;bottom:calc(16px + env(safe-area-inset-bottom,0px));left:50%;transform:translateX(-50%);background:var(--ink);color:var(--surface);padding:10px 18px;border-radius:10px;z-index:80;max-width:90vw;font-size:15px}
@media (max-width:860px){
  .shell{grid-template-columns:minmax(0,1fr);gap:12px}
  aside{flex-direction:row;overflow-x:auto;position:static;align-items:center;padding:8px}
  aside .grp,aside hr{display:none}
  aside button.nav{white-space:nowrap}
  aside select{min-width:200px}
  .bar-row{grid-template-columns:100px minmax(0,1fr) 70px}
}
@media print{
  body{background:#fff}
  .band-acts,aside,#layer,.acts,.btn,.card-top .controls,.legend{display:none!important}
  .shell{display:block}
  .band{background:#fff!important;color:#000}
  tr.neg td,tr.pos td,tr.dup td,.kpi{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  .panel{break-inside:avoid}
}

.head-row{display:flex;flex-wrap:wrap;gap:10px 16px;align-items:flex-end;justify-content:space-between}
.head-row>div:first-child{min-width:0;flex:1 1 320px}
.vbar{display:flex;flex-wrap:wrap;gap:8px;align-items:center;font-size:13px;color:var(--muted)}
.sbar{display:inline-flex;gap:2px;padding:3px;background:var(--bg);border:1px solid var(--line);border-radius:12px;align-items:center;flex-wrap:wrap}
.sbar button{font:inherit;font-size:13.5px;font-weight:600;padding:6px 12px;border:0;border-radius:9px;background:transparent;color:var(--ink);cursor:pointer;display:inline-flex;gap:6px;align-items:center;white-space:nowrap}
.sbar button:hover{background:var(--surface)}
.sbar button.x{background:#17803F;color:#fff}
.sbar button.x:hover{background:#136B34}
.sbar svg{width:16px;height:16px;flex:none}
.sec-h{display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between}
.sec-h b{font-size:16px}
aside .sbar{background:var(--side-line);border-color:transparent;width:100%;justify-content:stretch}
aside .sbar button{color:var(--side-ink);flex:1;justify-content:center}
aside .sbar button:hover{background:var(--side)}
#printArea{display:none}
.fmin{width:76px;text-align:left;direction:ltr;padding:4px 6px}
table.fit{table-layout:auto;font-size:13.5px}
table.fit th{text-align:center;vertical-align:middle;white-space:normal;line-height:1.35;padding:8px 6px}
table.fit th:first-child{text-align:right}
table.fit.eq{table-layout:fixed}
table.fit.eq th{width:8.5%}
table.fit.eq.hasnote th:last-child{width:18%}
table.fit.eq td:last-child{white-space:normal}
table.fit.eq th:first-child{width:17%}
table.fit td{padding:8px 6px}
table.fit td.name{min-width:0;width:22%;line-height:1.35}
table.fit .acts{flex-wrap:wrap;gap:4px;max-width:132px}
table.fit .btn.small{padding:2px 8px;font-size:12.5px}
table.fit td.num,table.fit th.num{text-align:center}
.panel>.scroll{overflow-x:auto}
@media print{
  @page{size:A4 landscape;margin:10mm}
  body.printing .band,body.printing .shell,body.printing #layer{display:none!important}
  body.printing #printArea{display:block;color:#000}
  #printArea h1{font-size:20px;margin:0 0 2px}#printArea h2{font-size:16px;margin:16px 0 4px}#printArea p{margin:2px 0;font-size:12px;color:#444}
  #printArea table{font-size:11.5px}#printArea td,#printArea th{white-space:normal;padding:5px 8px}
  #printArea tr{break-inside:avoid}
}
.item label{cursor:pointer}

/* هوية منظومة التحصيل */
.band{background:linear-gradient(90deg,#FFB066,#F7922F 55%,#F28A22);color:#fff;border-bottom:3px solid #24344F}
.band h1,.band p{text-shadow:0 1px 2px rgba(90,40,0,.35)}
.emblem{width:76px;height:54px;background:#fff;border-radius:10px;padding:3px}
.emblem img{width:100%;height:100%;object-fit:contain}
.band .btn{background:rgba(255,255,255,.14);border-color:#2F4A78;color:#fff;text-shadow:0 1px 1px rgba(90,40,0,.4)}
.band .btn:hover{background:rgba(255,255,255,.3)}
.band .btn.green{background:linear-gradient(135deg,#2E9E55,#17703A);border-color:#17703A}
aside{background:linear-gradient(180deg,#2B3B58,#1F2C44)}
aside .grp{color:#F6A95A;font-size:13px}
aside button.nav{font-weight:600}
aside button.nav[aria-current="page"]{background:linear-gradient(90deg,#FFA64D,#F5891F);color:#fff}
.card-top::before,.panel::before{content:"";display:block;height:4px;background:linear-gradient(90deg,#1D4FA8,#7A5AC8,#D64545,#F7922F)}
.head h2,.panel-h b{color:#8A3D0C;border-inline-start:6px solid;border-image:linear-gradient(#F7922F,#1D4FA8) 1;padding-inline-start:10px}
:root[data-theme="dark"] .head h2,:root[data-theme="dark"] .panel-h b{color:#F6B27A}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .head h2,:root:not([data-theme="light"]) .panel-h b{color:#F6B27A}}
th{background:#2A2E38;color:#fff;border-bottom:2px solid #F7922F}
th,td.num,th.num{text-align:center}
th:first-child{text-align:right}
body.locked .band,body.locked .shell{display:none}
.lock{position:fixed;inset:0;z-index:70;display:grid;place-items:center;background:linear-gradient(160deg,#2B3B58,#1F2C44);padding:16px}
.lock .modal{width:min(360px,100%);align-items:stretch;text-align:center}
.lock img{width:120px;margin:auto;background:#fff;border-radius:10px}
.show{position:fixed;inset:0;z-index:60;background:var(--bg);display:flex;flex-direction:column;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
.show-h{background:linear-gradient(90deg,#FFB066,#F28A22);color:#fff;border-bottom:4px solid #24344F;padding:14px 24px;font-size:clamp(20px,3vw,32px);font-weight:700}
.show-b{flex:1;overflow:auto;padding:24px;display:flex;flex-direction:column;gap:18px;width:min(1200px,100%);margin:auto;font-size:clamp(15px,1.6vw,20px)}
.show-b .kpi .n{font-size:clamp(30px,5vw,56px)}
.show-f{display:flex;gap:10px;justify-content:center;align-items:center;padding:12px;background:#1F2C44;color:#fff;flex-wrap:wrap}
/* المظهر الفاتح: برتقالي متدرج، بطاقات بيضاء، وأزرق للتمييز */
body{font-size:16px}
h1,h2,h3,.kpi .n,.panel-h b,aside button.nav,.btn{font-family:'Cairo','Tajawal',Tahoma,sans-serif}
.btn{font-size:14px}
.band{background:linear-gradient(120deg,#F58220,#FA8F3A 55%,#FF9F5C);border-bottom:4px solid #1E4E9C;box-shadow:0 6px 18px rgba(30,40,70,.14)}
.band .btn{border-color:transparent;background:rgba(255,255,255,.18);border-radius:12px}
.band .btn.green{background:linear-gradient(135deg,#2E9E55,#17703A)}
aside{background:var(--surface);color:var(--ink);box-shadow:0 8px 26px rgba(30,40,70,.09);border-radius:18px}
aside .grp{color:#1E4E9C}
aside button.nav{color:var(--ink);border-radius:12px}
aside button.nav:hover{background:var(--blue-bg)}
aside button.nav[aria-current="page"]{background:linear-gradient(90deg,#FF9A52,#F58220);color:#fff;box-shadow:0 6px 14px rgba(245,130,32,.32)}
.panel,.card-top,.item,.hello{border-radius:18px;box-shadow:0 8px 26px rgba(30,40,70,.07)}
.head h2,.panel-h b{color:#C4621C}
th{background:#1E3A6E;border-bottom-color:#F58220}
.hello{background:var(--surface);border:1px solid var(--line);border-inline-start:6px solid #1E4E9C;padding:18px 24px;display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between;align-items:center}
.hello h2{margin:0;font-size:25px;font-weight:800;color:#C4621C}
.hello p{margin:2px 0 0;color:var(--muted)}
.when{display:flex;flex-direction:column;font-size:14px;color:var(--muted)}
.when b{color:#D9701F;font-size:18px}
.phase h3{display:flex;justify-content:space-between;gap:10px;align-items:center;color:#1E4E9C;font-size:18px}
.task{display:flex;gap:12px;padding:12px 0;border-top:1px solid var(--line)}
.task>input{width:22px;height:22px;flex:none;margin-top:3px;accent-color:#1E4E9C}
.task>div{flex:1;min-width:0}
.task label{font-weight:700;cursor:pointer}
.task p{margin:2px 0;color:var(--muted)}
.task .proof{color:var(--blue);font-size:14.5px}
.task.done label{color:var(--green)}
.tn{width:min(360px,100%);font-size:14px;padding:5px 10px}
:root[data-theme="dark"] .phase h3{color:#8DB4FF}
:root[data-theme="dark"] aside .grp{color:#8DB4FF}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .phase h3,:root:not([data-theme="light"]) aside .grp{color:#8DB4FF}}

/* القائمة تمتد لأسفل الشاشة */
.shell{align-items:stretch;min-height:calc(100vh - 100px)}
aside{align-self:start;height:calc(100vh - 24px - env(safe-area-inset-top,0px) - env(safe-area-inset-bottom,0px));overflow-y:auto}
main{align-self:start}
.acts.wrap{flex-wrap:wrap;margin-bottom:4px}
.task>.acts{flex:none;align-items:flex-start}
.grid2.one{grid-template-columns:1fr}
@media (max-width:860px){
  .shell{min-height:0;align-items:start}
  aside{height:auto;min-height:0;max-height:none}
  .task{flex-wrap:wrap}
  .task>.acts{width:100%;padding-inline-start:34px}
}

/* تدرج برتقالي إلى بني، والأزرق للقائمة */
.band,.show-h{background:linear-gradient(135deg,#D98350 0%,#B46D4B 32%,#8C5245 68%,#A36859 100%);color:#fff}
.hello{border-inline-start-color:#B46D4B}
.hello h2,.head h2,.panel-h b,.when b{color:#9C5A45}
.hello h2{background:linear-gradient(90deg,#8C5245,#D98350);-webkit-background-clip:text;background-clip:text;color:transparent}
.head h2,.panel-h b{border-image:linear-gradient(#D98350,#8C5245) 1}
.btn.primary{background:linear-gradient(135deg,#C9774B,#8C5245);border-color:transparent;color:#fff}
th{border-bottom-color:#D98350}
.card-top::before,.panel::before{background:linear-gradient(90deg,#8C5245,#D98350,#1E4E9C)}
aside button.nav[aria-current="page"],aside button.nav:active{background:linear-gradient(135deg,#2F6BC4,#1E3A6E);color:#fff;box-shadow:0 6px 14px rgba(30,78,156,.32)}
aside button.nav[aria-current="page"] .count{background:#fff;color:#1E3A6E}
aside .grp{font-family:'Cairo','Tajawal',Tahoma,sans-serif;font-size:19px;font-weight:800;color:#9C5A45;padding:12px 10px 6px;border-bottom:2px solid #D9835055;margin-bottom:4px}
:root[data-theme="dark"] :is(.head h2,.panel-h b,.when b,aside .grp){color:#E9A878}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) :is(.head h2,.panel-h b,.when b,aside .grp){color:#E9A878}}
:root[data-theme="dark"] aside .grp{color:#E9A878}

/* ألوان دافئة في كامل الصفحة بدل الأبيض */
:root{--bg:#FBE3D2; --surface:#FFF3EA; --line:#EFC7AC; --muted:#6B4A3C; --page:linear-gradient(160deg,#FDE4D1,#F9D3BA 55%,#EFC3AE); --card:linear-gradient(160deg,#FFF6EF,#FFE9DA)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0F131A;--surface:#1A202B;--line:#2B3342;--muted:#A0A8B6;--page:#0F131A; --card:#1A202B}}
:root[data-theme="dark"]{--bg:#0F131A;--surface:#1A202B;--line:#2B3342;--muted:#A0A8B6;--page:#0F131A; --card:#1A202B}
body{background:var(--page) fixed var(--bg)}
.band,.show-h{background:linear-gradient(135deg,#F58220 0%,#FF9A56 45%,#C0724D 100%)}
aside{background:linear-gradient(165deg,#D98350 0%,#B46D4B 35%,#8C5245 70%,#A36859 100%);color:#fff}
aside button.nav{color:#fff}
aside button.nav:hover{background:rgba(255,255,255,.18)}
aside .grp,:root[data-theme] aside .grp,:root:not([data-theme]) aside .grp{color:#fff;border-bottom-color:rgba(255,255,255,.4)}
.panel,.card-top,.item,.hello,.kpi.plain,.modal,.show{background:var(--card)}
.panel-h{background:linear-gradient(90deg,rgba(217,131,80,.28),rgba(255,154,86,.10))}
.item h3{color:var(--ink)}
.note{background:linear-gradient(90deg,#F7C9A5,#FBD9BF);color:#3A2014}
.kpi{box-shadow:0 8px 22px rgba(140,82,69,.18);border:1px solid var(--line)}
.bar-track{background:var(--line)}
tbody tr:nth-child(even):not(.neg):not(.pos) td{background:rgba(217,131,80,.10)}

/* قائمة جانبية فاتحة */
aside{background:linear-gradient(165deg,#FFF8F3,#FDEBDD 55%,#F8DCC9);color:#4A2A1E;border:1px solid #EFC7AC}
aside button.nav{color:#4A2A1E}
aside button.nav:hover{background:rgba(217,131,80,.18)}
aside .grp,:root[data-theme] aside .grp,:root:not([data-theme]) aside .grp{color:#9C5A45;border-bottom-color:#D9835066}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) aside{background:#1A202B;color:#E9ECF1;border-color:#2B3342}:root:not([data-theme="light"]) aside button.nav{color:#E9ECF1}:root:not([data-theme="light"]) aside .grp{color:#E9A878}}
:root[data-theme="dark"] aside{background:#1A202B;color:#E9ECF1;border-color:#2B3342}
:root[data-theme="dark"] aside button.nav{color:#E9ECF1}
:root[data-theme="dark"] aside .grp{color:#E9A878}
aside button.nav[aria-current="page"],:root[data-theme="dark"] aside button.nav[aria-current="page"]{color:#fff}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) aside button.nav[aria-current="page"]{color:#fff}}

/* القائمة لاصقة في أقصى يمين الشاشة */
@media (min-width:861px){
  .band-in,.shell{max-width:none}
  .shell.gut{grid-template-columns:250px minmax(0,1fr);margin:0;padding-block:0;padding-right:env(safe-area-inset-right,0px);padding-left:max(16px,env(safe-area-inset-left,0px));min-height:calc(100vh - 90px)}
  .shell>main{padding-block:16px}
  .shell>aside{top:0;height:100vh;border-radius:18px 0 0 18px;border-right:0}
}

#regBody td,#regBody th{padding:8px 6px;font-size:14px;text-align:center}#regBody td.name{min-width:130px;text-align:right}#regBody td[style]{min-width:90px!important}#regBody .acts{flex-direction:column}

aside button.nav[aria-current="page"]:hover{background:linear-gradient(135deg,#2F6BC4,#1E3A6E);color:#fff}
</style>
<div class="band"><div class="band-in gut">
  <div class="brand"><div class="emblem"><img src="data:image/png;base64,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" alt="شعار صندوق التأمين الصحي العام"></div>
    <div><h1>منظومة جرد الفروع</h1><p id="bandSub">صندوق التأمين الصحي العام</p></div></div>
  <div class="band-acts" id="bandActs"></div>
</div></div>
<div class="shell gut"><aside id="side" aria-label="الأقسام"></aside><main id="main"></main></div>
<div id="layer"></div>
<div class="toast" id="toast" role="status" hidden></div>
<div id="over"></div>
<input type="file" id="xl" accept=".xlsx,.xls,.csv" hidden>
<input type="file" id="bk" accept=".json,application/json" hidden>
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script>
document.getElementById('seed')?.remove();
const SRC=document.body.innerHTML;
const CATS=[
 ['assets','الأصول الثابتة','سجل الأصول الثابتة، أرقام الترميز، محاضر الاستلام والتسليم'],
 ['store','الموجودات والمستهلكات','أذونات الإضافة والصرف، بطاقات الصنف، آخر جرد']];
const PHASES=[
 ['١. قبل الجرد',[['p1','قرار لجنة الجرد لكل فرع','اسم الرئيس والأعضاء ومدة العمل.','رقم القرار وتاريخه'],['p3','تحديد تاريخ الجرد','يوم واحد للفروع كلها، وسجله في «الإعدادات».','']]],
 ['٢. الجرد الميداني',[['f1','الجرد طابقاً طابقاً','من «الجرد الميداني»: أضف المبنى وعدد طوابقه، ثم سجّل أصول وقرطاسية كل طابق.','كشف كل طابق بتوقيع مسؤوله']]],
 ['٣. التقرير',[['m1','مراجعة الفروقات والإفادات','النقص والزيادة تظهر تلقائياً في «الفروقات».',''],['r1','توقيع الكشوف ورفع التقرير والتوصيات','من «التقارير والملخصات».','']]]];
const LIB=[
 ['assets','أصول غير مرقمة','ترقيم جميع الأصول وإنشاء سجل موحد بين الفروع'],
 ['assets','أصول مسجلة في السجل وغير موجودة','طلب إفادة من مسؤول القسم، ثم تحقيق أو شطب بقرار معتمد'],
 ['assets','أصول موجودة وغير مسجلة','إضافتها إلى السجل بعد التأكد من مصدرها'],
 ['assets','أصول تالفة لم يُتخذ بشأنها إجراء','عرضها على لجنة الإتلاف والاستبعاد بعد الاعتماد'],
 ['assets','أصول تحتاج صيانة','تقدير تكلفة الصيانة ومقارنتها بقيمة الأصل قبل القرار'],
 ['store','أصناف راكدة في المخزن','مراجعة الحاجة إليها ونقلها أو التصرف فيها'],
 ['store','غياب بطاقات الصنف أو تأخر القيد','مسك بطاقة لكل صنف وقيد الحركة في يومها']];
const ORD=['الأول','الثاني','الثالث','الرابع','الخامس','السادس','السابع','الثامن','التاسع','العاشر','الحادي عشر','الثاني عشر'];
const ASSET_T=['مكاتب','طاولات','كراسي','خزائن وأدراج','طابعات','أجهزة حاسوب','مكيفات','جهاز باركود','ماكينة مسح ضوئي','ثلاجات','شاشات','هواتف'];
const STORE_T=['قرطاسية','أوراق تصوير','أحبار طابعات','مستلزمات تنظيف'];
const COND=['جيد','متوسط','سيئ','تالف'];
const $=s=>document.querySelector(s);
const esc=v=>String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,7);
const fmt=n=>(Math.round(n*1000)/1000).toLocaleString('en-US');
const num=v=>{if(v===''||v==null)return null;const n=Number(String(v).replace(/[٠-٩]/g,d=>'٠١٢٣٤٥٦٧٨٩'.indexOf(d)).replace(/٫/g,'.').replace(/[,٬\s]/g,''));return isFinite(n)?n:null};
const DEF={branches:[{id:'west',name:'فرع المنطقة الغربية'},{id:'mid',name:'فرع المنطقة الوسطى'},{id:'east',name:'فرع المنطقة الشرقية'}],year:'2026',cutoff:'',committee:{}};
let docs={},db=null,dl=null,mode='loading';
const state={bld:'',fi:0,view:'dash',b:'west',c:'assets',q:'',toast:''};
const meta=()=>Object.assign({},DEF,docs.meta||{});
const phases=()=>(docs.plan&&docs.plan.phases)||PHASES.map(([title,l],i)=>({id:'ph'+i,title,tasks:l.map(([id,t,how,proof])=>({id,t,how,proof}))}));
const allTasks=()=>phases().flatMap(p=>p.tasks);
const pct=n=>allTasks().length?n/allTasks().length*100:0;
const branches=()=>meta().branches;
const bname=id=>(branches().find(b=>b.id===id)||{name:id}).name;
const cname=id=>(CATS.find(c=>c[0]===id)||[0,'أخرى'])[1];
const rows=(b,c)=>(docs['r_'+b+'_'+c]||{}).rows||[];
const allRows=b=>CATS.flatMap(c=>rows(b,c[0]).map(r=>Object.assign({b,c:c[0]},r)));
const FF=(bd,fl)=>`<form id="ff" class="bars"><b>بيانات الصنف</b><div class="grid2"><label class="f">النوع<select id="ff_c" name="c"><option value="assets">الأصول الثابتة</option><option value="store">الموجودات والمستهلكات</option></select></label><label class="f">رقم الأصل<input id="ff_code" name="code"></label><label class="f">اسم الأصل ووصفه<input id="ff_name" name="name"></label><label class="f">المبنى<input id="ff_bld" name="bld" value="${esc(bd.name)}" readonly></label><label class="f">الطابق<input id="ff_fl" name="fl" value="${esc(fl.name)}" readonly></label><label class="f">القسم / الإدارة<input id="ff_dept" name="dept"></label><label class="f">العدد الدفتري (حسب السجل)<input id="ff_book" name="book" inputmode="numeric"></label><label class="f">العدد الفعلي<input id="ff_actual" name="actual" inputmode="numeric"></label><label class="f">الحالة الفعلية<select id="ff_cond" name="cond">${COND.map(x=>`<option>${x}</option>`).join('')}</select></label><label class="f">قابل للاستخدام (عدد)<input id="ff_usable" name="usable" inputmode="numeric"></label><label class="f">يحتاج صيانة (عدد)<input id="ff_maint" name="maint" inputmode="numeric"></label><label class="f">تالف (عدد)<input id="ff_bad" name="bad" inputmode="numeric"></label><label class="f">التوصية والملاحظات<input id="ff_note" name="note"></label></div><div class="toolbar"><button class="btn primary">حفظ الصنف</button></div></form>`;
const BF=()=>`<form id="bf" class="card-top"><b>بيانات المبنى</b><div class="grid2"><label class="f">الفرع${bsel('b',state.b)}</label><label class="f">اسم المبنى (مثال: المبنى الرئيسي)<input id="bf_name" name="name"></label><label class="f">عدد الطوابق<input id="bf_n" name="n" value="3" inputmode="numeric"></label><label class="f">هل فيه طابق أرضي؟<select id="bf_g" name="g"><option>لا</option><option>نعم</option></select></label></div><div class="toolbar"><button class="btn primary">بدء الجرد</button></div></form>`;
function addBuilding(v){const n=num(v.n);if(!v.name.trim()||!n||n<1||n>12){toast('اكتب اسم المبنى وعدد طوابق من 1 إلى 12');return false}const names=[...(v.g==='نعم'?['الطابق الأرضي']:[]),...Array.from({length:n},(_,i)=>'الطابق '+ORD[i])];const x={id:'s'+uid(),b:state.b,name:v.name.trim(),floors:names.map(name=>({name}))};state.bld=x.id;state.fi=0;return saveSites([...((docs.sites||{}).list||[]),x])}
function saveBF(f){addBuilding(Object.fromEntries(new FormData(f)))}
async function saveFF(f){const v=Object.fromEntries(new FormData(f));
 if(!v.name.trim()){toast('اكتب اسم الأصل ووصفه');return}
 for(const k of ['book','actual','usable','maint','bad'])if(v[k].trim()&&num(v[k])==null){toast('تأكد من الأرقام');return}
 const n={id:uid(),code:v.code,name:v.name.trim(),bld:v.bld,fl:v.fl,dept:v.dept,book:num(v.book)??0,actual:num(v.actual),cond:v.cond,usable:num(v.usable),maint:num(v.maint),bad:num(v.bad),note:v.note};
 if(n.actual!=null&&(n.usable!=null||n.maint!=null||n.bad!=null)&&(n.usable||0)+(n.maint||0)+(n.bad||0)!==n.actual){toast('مجموع (قابل للاستخدام + صيانة + تالف) لازم يساوي العدد الفعلي');return}
 if(await save('r_'+state.b+'_'+v.c,{rows:[...rows(state.b,v.c),n]}))toast('تم حفظ «'+n.name+'»')}
const types=()=>({assets:(docs.types||{}).assets||ASSET_T,store:(docs.types||{}).store||STORE_T});
const sites=b=>((docs.sites||{}).list||[]).filter(x=>x.b===b);
const saveSites=l=>save('sites',{list:l});
const finds=()=>(docs.findings||{}).list||[];
const tasks=b=>(docs['t_'+b]||{}).done||{};
const price=()=>1;
const vdiff=r=>r.actual==null?0:r.actual-(r.book||0);
const sm=(a,k)=>a.reduce((n,r)=>n+(r[k]||0),0);
function stats(b){const a=allRows(b),counted=a.filter(r=>r.actual!=null),d=counted.map(vdiff);
 return{n:a.length,counted:counted.length,book:sm(a,'book'),qty:sm(counted,'actual'),short:d.filter(x=>x<0).reduce((s,x)=>s-x,0),over:d.filter(x=>x>0).reduce((s,x)=>s+x,0),diffs:counted.filter(r=>r.actual!==(r.book||0)).length,usable:sm(a,'usable'),maint:sm(a,'maint'),bad:sm(a,'bad'),done:allTasks().filter(t=>tasks(b)[t.id]).length}}
function toast(t){state.toast=t;const el=$('#toast');el.textContent=t;el.hidden=false;clearTimeout(toast.t);toast.t=setTimeout(()=>el.hidden=true,3500)}
async function save(id,data){
 if(mode==='loading'){toast('انتظر حتى يكتمل تحميل البيانات');return false}
 const before=docs[id];docs[id]=data;render();
 try{if(db)await db.collection('jard').doc(id).set(data);else localStorage.setItem('jard',JSON.stringify(docs));return true}
 catch(e){docs[id]=before;render();toast('تعذر الحفظ، لم يُسجَّل التغيير. أعد المحاولة');return false}}
async function file(filename,data){
 if(!dl){if(window.claude){toast('التنزيل غير متاح في هذا العرض');return}
  const l=document.createElement('a');l.href=URL.createObjectURL(new Blob([data]));l.download=filename;document.body.appendChild(l);l.click();l.remove();setTimeout(()=>URL.revokeObjectURL(l.href),5000);return}
 try{await dl.save({filename,data})}catch(e){if(e.code!=='declined')toast('تعذر تنزيل الملف')}}
const NAV=[['dash','لوحة المتابعة'],['field','الجرد الميداني'],['reg','سجلات الجرد'],['find','الملاحظات والتوصيات'],['rep','التقارير والملخصات'],['set','الإعدادات والنسخ']];
function renderShell(){
 const m=meta();
 $('#bandSub').textContent='صندوق التأمين الصحي العام · جرد سنة '+m.year+(m.cutoff?' · تاريخ الجرد '+m.cutoff:'');
 $('#bandActs').innerHTML=`<span class="save-pill${mode==='db'?'':' warn'}"><span class="dot"></span>${mode==='db'?'الحفظ مفعّل':mode==='loading'?'جارٍ التحميل':'حفظ على هذا الجهاز فقط'}</span><button class="btn green" data-a="xlsx">تصدير Excel</button><button class="btn green" data-a="impx">استيراد Excel</button><button class="btn" data-a="pdf">طباعة PDF</button><button class="btn" data-a="show">عرض تقديمي</button><button class="btn" data-a="backup">حفظ البيانات</button><button class="btn" data-a="restore">فتح بيانات</button><button class="btn" data-a="html">تنزيل الأداة HTML</button><button class="btn" data-a="lock">🔒 قفل</button>`;
 const nd=branches().reduce((s,b)=>s+stats(b.id).diffs,0);
 $('#side').innerHTML=NAV.map(([k,t],i)=>(i===0?'<div class="grp">الأقسام</div>':k==='find'?'<div class="grp">التقارير</div>':'')+`<button class="nav" data-a="go" data-k="${k}"${state.view===k?' aria-current="page"':''}><span>${t}</span>${k==='diff'&&nd?`<span class="count">${nd}</span>`:''}</button>`).join('')}
const head=(t,s)=>`<div class="head"><h2>${t}</h2><p class="sub">${s}</p></div>`;
const bsel=(k,cur,all)=>`<select data-s="${k}" id="s_${k}">${branches().map(b=>`<option value="${esc(b.id)}"${b.id===cur?' selected':''}>${esc(b.name)}</option>`).join('')}</select>`;
const panel=(t,inner,act='')=>`<div class="panel"><div class="panel-h"><b>${t}</b>${act}</div>${inner}</div>`;
const table=(h,body,empty)=>body?`<div class="scroll"><table><thead><tr>${h.map(x=>`<th>${x}</th>`).join('')}</tr></thead><tbody>${body}</tbody></table></div>`:`<div class="bars">${empty}</div>`;
const bar=(n,p,t)=>`<div class="bar-row"><span class="nm">${n}</span><div class="bar-track"><div class="bar-fill green" style="width:${p}%"></div></div><span class="v">${t}</span></div>`;
const kpi=(c,t,n,d)=>`<div class="kpi ${c}"><div class="t">${t}</div><div class="n">${n}</div><div class="d">${d}</div></div>`;
function summaryTable(){
 return table(['الفرع','البنود','المجرود','العدد الفعلي','قابل للاستخدام','يحتاج صيانة','تالف'],branches().map(b=>{const s=stats(b.id);return `<tr><td class="name">${esc(b.name)}</td><td>${s.n}</td><td>${s.counted}</td><td class="num">${fmt(s.qty)}</td><td class="num">${fmt(s.usable)}</td><td class="num">${fmt(s.maint)}</td><td class="num">${fmt(s.bad)}</td></tr>`}).join(''),'')}
const clock=()=>new Date().toLocaleTimeString('ar-LY',{hour:'2-digit',minute:'2-digit'});
setInterval(()=>{const c=$('#clock');if(c)c.textContent=clock()},15000);
const VIEWS={
dash(){const S=branches().map(b=>stats(b.id)),t=k=>S.reduce((a,s)=>a+s[k],0),op=finds().filter(f=>f.status!=='منفذة').length;
  return `<div class="hello"><div><h2>مرحباً بك في لوحة متابعة الجرد</h2><p>جرد الأصول الثابتة والموجودات في فروع الصندوق. الأرقام بعدد القطع.</p></div><div class="when"><span>${new Date().toLocaleDateString('ar-LY',{weekday:'long',day:'numeric',month:'long',year:'numeric'})}</span><b id="clock">${clock()}</b></div></div>`+
  `<div class="cards">${kpi('blue','البنود المجرودة',t('counted')+' / '+t('n'),'من إجمالي البنود المسجلة')}${kpi('green','قابلة للاستخدام',fmt(t('usable')),'قطعة')}${kpi('blue','إجمالي العدد الفعلي',fmt(t('qty')),'قطعة')}${kpi('amber','تحتاج صيانة',fmt(t('maint')),'قطعة')}${kpi('red','تالفة',fmt(t('bad')),'قطعة')}${kpi('blue','توصيات مفتوحة',op,'لم تُنفذ بعد')}</div>`+
  (t('n')?'':`<div class="note">ابدأ من «الجرد الميداني»: اختر الفرع، أدخل بيانات المبنى وعدد طوابقه، ثم سجّل أصناف كل طابق.</div>`)+
  panel('مقارنة الفروع',summaryTable())},
  field(){const S=sites(state.b),bd=S.find(x=>x.id===state.bld)||S[0];
  const top=`<div class="card-top"><div class="controls"><label>الفرع${bsel('b',state.b)}</label>${S.length?`<label>المبنى<select id="s_bld" data-s="bld">${S.map(x=>`<option value="${esc(x.id)}"${bd&&x.id===bd.id?' selected':''}>${esc(x.name)}</option>`).join('')}</select></label>`:''}</div><div class="toolbar"><button class="btn primary" data-a="bldadd">إضافة مبنى</button>${bd?'<button class="btn danger" data-a="blddel">حذف المبنى</button>':''}</div></div>`;
  if(!bd)return head('الجرد الميداني','ابدأ ببيانات المبنى. بعدها تبدأ جرد الطابق الأول، ثم الثاني، وهكذا.')+BF();
  const fi=Math.min(state.fi,bd.floors.length-1),fl=bd.floors[fi],all=allRows(state.b),mine=r=>r.bld===bd.name&&r.fl===fl.name,R=all.filter(mine);
  const chips=(arr,c)=>arr.map(n=>state.tdel?`<button class="btn small danger" data-a="chip" data-c="${c}" data-n="${esc(n)}">✕ ${esc(n)}</button>`:`<button class="btn small" data-a="chip" data-c="${c}" data-n="${esc(n)}">${esc(n)}${R.some(r=>r.name===n&&r.c===c)?' ✓':''}</button>`).join('');
  return head('الجرد الميداني',esc(bname(state.b))+' · '+esc(bd.name)+'. سجّل كل طابق على حدة.')+top+
  `<div class="toolbar">${bd.floors.map((f,i)=>`<button class="btn${i===fi?' primary':''}" data-a="flsel" data-i="${i}">${esc(f.name)} (${all.filter(r=>r.bld===bd.name&&r.fl===f.name).length})${f.done?' ✔':''}</button>`).join('')}</div>`+
  panel(esc(bd.name)+' · '+esc(fl.name),`<div class="bars"><div class="toolbar"><button class="btn small primary" data-a="tyadd">إضافة صنف للقائمة</button><button class="btn small${state.tdel?' primary':' danger'}" data-a="tytog">${state.tdel?'تم الحذف':'حذف أصناف من القائمة'}</button><button class="btn small" data-a="tyreset">استرجاع القائمة الأصلية</button></div><b>${state.tdel?'اضغط على الصنف لحذفه من القائمة':'اضغط على الصنف ليُكتب اسمه في النموذج'}</b><b>أصول ثابتة</b><div class="toolbar">${chips(types().assets,'assets')}<button class="btn small primary" data-a="chip" data-c="assets" data-n="" ${state.tdel?'hidden':''}>أصل آخر</button></div><b>القرطاسية والمستهلكات</b><div class="toolbar">${chips(types().store,'store')}<button class="btn small primary" data-a="chip" data-c="store" data-n="" ${state.tdel?'hidden':''}>صنف آخر</button></div></div>`+FF(bd,fl)+
   table(['م','النوع','رقم الأصل','اسم الأصل ووصفه','القسم','دفتري','فعلي','الحالة','قابل للاستخدام','صيانة','تالف','الملاحظات',''],R.map((r,i)=>`<tr><td>${i+1}</td><td>${cname(r.c)}</td><td>${esc(r.code)}</td><td class="name">${esc(r.name)}</td><td>${esc(r.dept)}</td><td class="num">${fmt(r.book||0)}</td><td class="num">${r.actual==null?'—':fmt(r.actual)}</td><td>${esc(r.cond)}</td><td class="num">${r.usable??''}</td><td class="num">${r.maint??''}</td><td class="num">${r.bad??''}</td><td style="white-space:normal;min-width:120px">${esc(r.note)}</td><td><div class="acts"><button class="btn small" data-a="edit" data-c="${r.c}" data-id="${esc(r.id)}">تعديل</button><button class="btn small danger" data-a="del" data-c="${r.c}" data-id="${esc(r.id)}">حذف</button></div></td></tr>`).join(''),'لم تُسجَّل أصناف في هذا الطابق بعد.'),
   `<button class="btn green" data-a="fldone">${fl.done?'إلغاء علامة «تم جرد الطابق»':'تم جرد هذا الطابق'}</button>`)+
  `<div class="toolbar"><button class="btn" data-a="pdf">حفظ PDF</button><button class="btn green" data-a="flxlsx">تصدير Excel للطابق</button><button class="btn green" data-a="xlsx">تصدير Excel لكل البيانات</button></div>`+
  (fi<bd.floors.length-1?`<div class="toolbar"><button class="btn primary" data-a="flsel" data-i="${fi+1}">الانتقال إلى ${esc(bd.floors[fi+1].name)}</button></div>`:'')},
reg(){const c=CATS.find(x=>x[0]===state.c),m=meta();
  return head('سجلات الجرد','لكل أصل: رقمه ووصفه ومكانه، ثم العدد الدفتري والفعلي، وكم قطعة قابلة للاستخدام أو تحتاج صيانة أو تالفة.')+
  `<div class="card-top"><div class="controls"><label>الفرع${bsel('b',state.b)}</label><label>نوع الجرد<select id="s_c" data-s="c">${CATS.map(x=>`<option value="${x[0]}"${x[0]===state.c?' selected':''}>${x[1]} (${rows(state.b,x[0]).length})</option>`).join('')}</select></label><label>بحث<input id="q" value="${esc(state.q)}" placeholder="رقم أو وصف أو قسم"></label></div><div class="note">المستندات المطلوبة: ${c[2]}<br>تاريخ الجرد: ${esc(m.cutoff)||'غير محدد (من الإعدادات)'} · اللجنة: ${esc(m.committee[state.b])||'غير مسجلة (من الإعدادات)'}</div><div class="toolbar"><button class="btn primary" data-a="edit">إضافة أصل</button><button class="btn" data-a="imp">استيراد من Excel</button><button class="btn" data-a="tpl">تنزيل نموذج الإدخال</button></div></div>`+
  panel(esc(bname(state.b))+' · '+c[1],`<div id="regBody">${regTable()}</div>`)},
 find(){const L=finds();
  return head('الملاحظات والتوصيات','سجّل ما تلاحظه اللجنة، مع التوصية والمسؤول والمهلة.')+`<div class="toolbar"><button class="btn primary" data-a="find">إضافة ملاحظة</button></div>`+
  `<div class="items">${L.map(f=>`<div class="item"><h3>${esc(f.text)}</h3><p><span class="pill ${f.pri==='عالية'?'red':'grey'}">أولوية ${esc(f.pri)}</span> <span class="pill ${f.status==='منفذة'?'green':'grey'}">${esc(f.status)}</span> ${esc(bname(f.b))} · ${cname(f.c)}</p><p>التوصية: ${esc(f.rec)}</p><p class="act">المسؤول: ${esc(f.who)||'—'} · المهلة: ${esc(f.due)||'—'}</p><div class="acts"><button class="btn small" data-a="find" data-id="${esc(f.id)}">تعديل</button><button class="btn small danger" data-a="fdel" data-id="${esc(f.id)}">حذف</button></div></div>`).join('')||'<div class="item">لا توجد ملاحظات مسجلة بعد.</div>'}</div>`+
  panel('مقترحات جاهزة (ملاحظات شائعة، أضفها فقط إن ثبتت ميدانياً)',table(['الملاحظة المحتملة','التوصية',''],LIB.map((l,i)=>`<tr><td class="name">${l[1]}</td><td style="white-space:normal;min-width:220px">${l[2]}</td><td><button class="btn small" data-a="find" data-lib="${i}">استعمال</button></td></tr>`).join(''),''))},
 rep(){return head('التقارير والملخصات','تقرير كل فرع أو التقرير المجمع. يُنزَّل ملف PDF جاهز للطباعة.')+
  `<div class="card-top"><div class="toolbar"><button class="btn primary" data-a="rep">التقرير المجمع</button>${branches().map(b=>`<button class="btn" data-a="rep" data-b="${esc(b.id)}">${esc(b.name)}</button>`).join('')}<button class="btn green" data-a="xlsx">كل البيانات Excel</button></div></div>`+panel('الملخص التنفيذي',`<div class="bars">${branches().map(b=>`<div>${sentence(b)}</div>`).join('')}</div>`)+panel('المقارنة',summaryTable())},
 set(){const m=meta();
  return head('الإعدادات والنسخ','عدّل أسماء الفروع حسب قرار اللجنة، واحتفظ بنسخة احتياطية بعد كل يوم عمل.')+
  `<div class="card-top"><div class="controls"><label>سنة الجرد<input id="yr" data-s="year" value="${esc(m.year)}"></label><label>تاريخ الجرد<input id="co" type="date" data-s="cutoff" value="${esc(m.cutoff)}"></label></div><div class="controls">${m.branches.map(b=>`<label>اسم الفرع<input id="bn_${esc(b.id)}" data-s="bname" data-id="${esc(b.id)}" value="${esc(b.name)}"></label>`).join('')}</div><div class="controls">${m.branches.map(b=>`<label>رئيس وأعضاء لجنة ${esc(b.name)}<input id="cm_${esc(b.id)}" data-s="com2" data-id="${esc(b.id)}" value="${esc(m.committee[b.id]||'')}" placeholder="الأسماء"></label>`).join('')}</div><div class="toolbar"><button class="btn" data-a="addb">إضافة فرع</button><button class="btn" data-a="backup">تنزيل نسخة احتياطية</button><button class="btn" data-a="restore">استرجاع نسخة</button></div></div>`}};
const loc=r=>[r.bld,r.fl,r.dept].filter(Boolean).join(' · ');
function sentence(b){const s=stats(b.id);if(!s.n)return `<b>${esc(b.name)}:</b> لم تُدخل بياناته بعد.`;
 return `<b>${esc(b.name)}:</b> جُرد ${s.counted} من ${s.n} بنداً بإجمالي ${fmt(s.qty)} قطعة، منها ${fmt(s.usable)} قابلة للاستخدام و${fmt(s.maint)} تحتاج صيانة و${fmt(s.bad)} تالفة.${s.counted<s.n?' الجرد لم يكتمل.':''}`}
function regTable(){const q=state.q.trim();const a=rows(state.b,state.c).filter(r=>!q||(r.name+' '+r.code+' '+loc(r)).includes(q));
 return table(['م','رقم الأصل','اسم الأصل ووصفه','المكان','العدد الدفتري','العدد الفعلي','الحالة الفعلية','قابل للاستخدام','يحتاج صيانة','تالف','التوصية والملاحظات',''],a.map((r,i)=>`<tr><td>${i+1}</td><td>${esc(r.code)}</td><td class="name">${esc(r.name)}</td><td style="white-space:normal;min-width:120px">${esc(loc(r))}</td><td class="num">${fmt(r.book||0)}</td><td class="num">${r.actual==null?'<span class="pill grey">لم يُجرد</span>':fmt(r.actual)}</td><td>${esc(r.cond)}</td><td class="num">${r.usable==null?'':fmt(r.usable)}</td><td class="num">${r.maint==null?'':fmt(r.maint)}</td><td class="num">${r.bad==null?'':fmt(r.bad)}</td><td style="white-space:normal;min-width:160px">${esc(r.note)}</td><td><div class="acts"><button class="btn small" data-a="edit" data-id="${esc(r.id)}">تعديل</button><button class="btn small danger" data-a="del" data-id="${esc(r.id)}">حذف</button></div></td></tr>`).join(''),q?'لا توجد نتائج.':'لا توجد أصول بعد. أضف أصلاً أو استورد ملف Excel.')}
function render(){
 if(!branches().some(b=>b.id===state.b))state.b=branches()[0].id;
 renderShell();const f=document.activeElement&&document.activeElement.id;$('#main').innerHTML=VIEWS[state.view]();if(f&&!$('#layer').innerHTML){const e=document.getElementById(f);e&&e.focus()}}
let submit=null;
function close(){$('#layer').innerHTML='';submit=null}
function modal(title,fields,onSave,ok='حفظ'){
 submit=onSave;
 $('#layer').innerHTML=`<div class="overlay"><form class="modal" id="f"><h2>${title}<button type="button" class="btn small" data-a="close">إغلاق</button></h2><div class="grid2">${fields.map(([k,l,v,o])=>`<label class="f">${l}${o?`<select name="${k}">${o.map(([ov,ot])=>`<option value="${esc(ov)}"${ov===v?' selected':''}>${esc(ot)}</option>`).join('')}</select>`:`<input name="${k}" value="${esc(v)}">`}</label>`).join('')}</div><button class="btn primary">${ok}</button></form></div>`}
document.addEventListener('submit',async e=>{e.preventDefault();if(e.target.id==='lf'){if(await hash($('#pw').value)===meta().pin)unlock();else toast(mode==='loading'?'جارٍ التحميل، أعد المحاولة':'الرمز غير صحيح');return}if(e.target.id==='ff')return saveFF(e.target);if(e.target.id==='bf')return saveBF(e.target);if(!submit)return;const v=Object.fromEntries(new FormData(e.target));const fn=submit;if(await fn(v)!==false)close()});
function editRow(id,pre){const b=state.b,c=state.c,r=Object.assign({},pre||{},rows(b,c).find(x=>x.id===id)||{});
 modal((id?'تعديل أصل':'إضافة أصل')+' · '+cname(c),[['code','رقم الأصل',r.code],['name','اسم الأصل ووصفه',r.name],['bld','المبنى',r.bld],['fl','الطابق',r.fl],['dept','القسم / الإدارة',r.dept],['book','العدد الدفتري (حسب السجل)',r.book??''],['actual','العدد الفعلي (فارغ إن لم يُجرد)',r.actual??''],['cond','الحالة الفعلية',r.cond||COND[0],COND.map(x=>[x,x])],['usable','قابل للاستخدام (عدد)',r.usable??''],['maint','يحتاج صيانة (عدد)',r.maint??''],['bad','تالف (عدد)',r.bad??''],['note','التوصية والملاحظات',r.note]],async v=>{
  if(!v.name.trim()){toast('اكتب اسم الأصل ووصفه');return false}
  for(const k of ['book','actual','usable','maint','bad'])if(v[k].trim()&&num(v[k])==null){toast('تأكد من الأرقام');return false}
  const n={id:id||uid(),code:v.code,name:v.name.trim(),bld:v.bld,fl:v.fl,dept:v.dept,book:num(v.book)??0,actual:num(v.actual),cond:v.cond,usable:num(v.usable),maint:num(v.maint),bad:num(v.bad),note:v.note};
  if(n.actual!=null&&(n.usable!=null||n.maint!=null||n.bad!=null)&&(n.usable||0)+(n.maint||0)+(n.bad||0)!==n.actual){toast('مجموع (قابل للاستخدام + صيانة + تالف) لازم يساوي العدد الفعلي');return false}
  const L=rows(b,c);return save('r_'+b+'_'+c,{rows:id?L.map(x=>x.id===id?n:x):[...L,n]})})}
function editFind(id,lib){const f=finds().find(x=>x.id===id)||{},l=lib!=null?LIB[lib]:null;
 modal(id?'تعديل ملاحظة':'إضافة ملاحظة',[['b','الفرع',f.b||state.b,branches().map(b=>[b.id,b.name])],['c','المجال',f.c||(l?l[0]:'assets'),CATS.map(x=>[x[0],x[1]])],['text','الملاحظة',f.text||(l?l[1]:'')],['rec','التوصية',f.rec||(l?l[2]:'')],['pri','الأولوية',f.pri||'متوسطة',['عالية','متوسطة','منخفضة'].map(x=>[x,x])],['who','المسؤول عن التنفيذ',f.who],['due','المهلة',f.due],['status','الحالة',f.status||'مفتوحة',['مفتوحة','قيد التنفيذ','منفذة'].map(x=>[x,x])]],async v=>{
  if(!v.text.trim()){toast('اكتب الملاحظة');return false}
  const n=Object.assign({id:id||uid()},v);return save('findings',{list:id?finds().map(x=>x.id===id?n:x):[...finds(),n]})})}
const savePlan=list=>save('plan',{phases:list});
function editTask(tid,pid){const p=phases().find(p=>p.id===pid||p.tasks.some(t=>t.id===tid)),x=p.tasks.find(t=>t.id===tid)||{};
 modal(tid?'تعديل بند':'إضافة بند',[['t','البند',x.t],['how','طريقة التنفيذ',x.how],['proof','المطلوب إثباته',x.proof]],async v=>{
  if(!v.t.trim()){toast('اكتب البند');return false}
  const n={id:tid||'k'+uid(),t:v.t.trim(),how:v.how,proof:v.proof};
  return savePlan(phases().map(q=>q.id!==p.id?q:Object.assign({},q,{tasks:tid?q.tasks.map(t=>t.id===tid?n:t):[...q.tasks,n]})))});
 $('#f .grid2').classList.add('one')}
function editPhase(pid){const p=phases().find(p=>p.id===pid)||{};
 modal(pid?'تعديل المرحلة':'إضافة مرحلة',[['title','اسم المرحلة',p.title]],async v=>{
  if(!v.title.trim()){toast('اكتب اسم المرحلة');return false}
  return savePlan(pid?phases().map(q=>q.id===pid?Object.assign({},q,{title:v.title.trim()}):q):[...phases(),{id:'ph'+uid(),title:v.title.trim(),tasks:[]}])})}
function confirmDel(what,fn){modal('تأكيد الحذف',[],fn,'حذف');$('#f .grid2').textContent=what}
const COLS=['رقم الأصل','اسم الأصل ووصفه','المبنى','الطابق','القسم / الإدارة','العدد الدفتري','العدد الفعلي','الحالة الفعلية','قابل للاستخدام','يحتاج صيانة','تالف','التوصية والملاحظات'];
const toRow=r=>[r.code,r.name,r.bld,r.fl,r.dept,r.book,r.actual??'',r.cond,r.usable??'',r.maint??'',r.bad??'',r.note];
function book(sheets){if(!window.XLSX){toast('مكتبة Excel لم تُحمَّل، حدّث الصفحة');return null}
 const wb=XLSX.utils.book_new();for(const[n,a]of sheets){const ws=XLSX.utils.aoa_to_sheet(a);ws['!cols']=a[0].map(()=>({wch:20}));XLSX.utils.book_append_sheet(wb,ws,n.replace(/[\\\/?*\[\]:]/g,' ').slice(0,31))}
 wb.Workbook={Views:[{RTL:true}]};return XLSX.write(wb,{type:'array',bookType:'xlsx'})}
function exportAll(){const sum=[['الفرع','البنود','المجرود','العدد الفعلي','قابل للاستخدام','يحتاج صيانة','تالف'],...branches().map(b=>{const s=stats(b.id);return[b.name,s.n,s.counted,s.qty,s.usable,s.maint,s.bad]})];
 const sh=[['الملخص',sum],...branches().map((b,i)=>[(i+1)+' '+b.name,[['م','النوع',...COLS],...allRows(b.id).map((r,j)=>[j+1,cname(r.c),...toRow(r)])]]),['التوصيات',[['الفرع','المجال','الملاحظة','التوصية','الأولوية','المسؤول','المهلة','الحالة'],...finds().map(f=>[bname(f.b),cname(f.c),f.text,f.rec,f.pri,f.who,f.due,f.status])]]];
 const d=book(sh);d&&file('jard-'+meta().year+'.xlsx',d)}
async function report(bid){const bs=bid?branches().filter(b=>b.id===bid):branches(),m=meta();
 const tb=(h,r)=>r.length?`<table><tr>${h.map(x=>`<th>${x}</th>`).join('')}</tr>${r.map(a=>`<tr>${a.map(x=>`<td>${esc(x)}</td>`).join('')}</tr>`).join('')}</table>`:'<p>لا يوجد.</p>';
 const body=bs.map(b=>{const a=allRows(b.id),s=stats(b.id);return `<h2 data-new>${esc(b.name)}</h2><p>${sentence(b)}</p><p>لجنة الجرد: ${esc(m.committee[b.id])||'....................'}</p><h3>ملخص حسب نوع الجرد</h3>${tb(['النوع','البنود','المجرود','العدد الفعلي'],CATS.map(c=>{const r=rows(b.id,c[0]);return[c[1],r.length,r.filter(x=>x.actual!=null).length,fmt(sm(r,'actual'))]}).filter(x=>x[1]))}<h3>أصول تحتاج صيانة أو تالفة</h3>${tb(['الأصل','المكان','يحتاج صيانة','تالف','التوصية والملاحظات'],a.filter(r=>r.maint||r.bad).map(r=>[r.name,loc(r),r.maint||0,r.bad||0,r.note]))}<h3>الملاحظات والتوصيات</h3>${tb(['الملاحظة','التوصية','الأولوية','المسؤول','المهلة','الحالة'],finds().filter(f=>f.b===b.id).map(f=>[f.text,f.rec,f.pri,f.who,f.due,f.status]))}<p class="sig">توقيع رئيس اللجنة: ................ الأعضاء: ................ مدير الفرع: ................</p>`}).join('');
 const head=`<header><img src="${$('.emblem img').src}" alt=""><div><h1>صندوق التأمين الصحي العام</h1><p>${bid?'تقرير جرد فرع':'التقرير المجمع لجرد الفروع'} لسنة ${esc(m.year)}${m.cutoff?' · تاريخ الجرد '+esc(m.cutoff):''}</p></div></header>`;
 await makePdf(head,body,'report-'+(bid||'all')+'-'+m.year+'.pdf')}
let busy=false;
const pdfHead=sub=>`<header><img src="${$('.emblem img').src}" alt=""><div><h1>صندوق التأمين الصحي العام</h1><p>${sub} · سنة ${esc(meta().year)}${meta().cutoff?' · تاريخ الجرد '+esc(meta().cutoff):''}</p></div></header>`;
const ptable=(h,r)=>r.length?`<table><tr>${h.map(x=>`<th>${x}</th>`).join('')}</tr>${r.map(a=>`<tr>${a.map(x=>`<td>${esc(x)}</td>`).join('')}</tr>`).join('')}</table>`:'<p>لا يوجد.</p>';
const signs='<p class="sig">رئيس اللجنة: ................ الأعضاء: ................ مدير الفرع: ................</p>';
function printView(){const v=state.view,b=state.b,y=meta().year;
 if(v==='field'){const bd=sites(b).find(x=>x.id===state.bld)||sites(b)[0];if(!bd){toast('أضف مبنى أولاً');return}const fl=bd.floors[Math.min(state.fi,bd.floors.length-1)],r=allRows(b).filter(x=>x.bld===bd.name&&x.fl===fl.name),m=meta();return makePdf(pdfHead('كشف جرد '+esc(bd.name)+' · '+esc(fl.name)+' · '+esc(bname(b))),`<p>اسم الشركة: صندوق التأمين الصحي العام · الفرع: ${esc(bname(b))} · المبنى: ${esc(bd.name)} · الطابق: ${esc(fl.name)} · تاريخ الجرد: ${esc(m.cutoff)||'........'} · اللجنة: ${esc(m.committee[b])||'........'}</p>`+ptable(['م','النوع','رقم الأصل','اسم الأصل ووصفه','القسم','العدد','الحالة الفعلية','قابل للاستخدام','يحتاج صيانة','تالف','التوصية والملاحظات'],r.map((x,i)=>[i+1,cname(x.c),x.code,x.name,x.dept,x.actual==null?'':x.actual,x.cond,x.usable??'',x.maint??'',x.bad??'',x.note]))+signs,'floor-'+b+'-'+y+'.pdf')}
 if(v==='reg'){const r=rows(b,state.c),m=meta();return makePdf(pdfHead('كشف جرد '+cname(state.c)+' · '+esc(bname(b))),`<p>اسم الشركة: صندوق التأمين الصحي العام · الفرع: ${esc(bname(b))} · تاريخ الجرد: ${esc(m.cutoff)||'........'} · أعضاء اللجنة: ${esc(m.committee[b])||'........'}</p>`+ptable(['م','رقم الأصل','اسم الأصل ووصفه','المكان','العدد','الحالة الفعلية','قابل للاستخدام','يحتاج صيانة','تالف','التوصية والملاحظات'],r.map((x,i)=>[i+1,x.code,x.name,loc(x),x.actual==null?'':x.actual,x.cond,x.usable??'',x.maint??'',x.bad??'',x.note]))+signs,'register-'+b+'-'+state.c+'-'+y+'.pdf')}
 if(v==='find')return makePdf(pdfHead('الملاحظات والتوصيات'),ptable(['الفرع','المجال','الملاحظة','التوصية','الأولوية','المسؤول','المهلة','الحالة'],finds().map(f=>[bname(f.b),cname(f.c),f.text,f.rec,f.pri,f.who,f.due,f.status]))+signs,'findings-'+y+'.pdf');
 report()}
async function makePdf(head,body,name){
 if(busy)return;
 if(!window.html2canvas||!window.jspdf){toast('مكتبة PDF لم تُحمَّل، حدّث الصفحة');return}
 busy=true;toast('جارٍ إعداد ملف PDF…');
 const box=document.createElement('div');box.className='pdfbox';box.dir='rtl';
 box.innerHTML=`<style>.pdfbox{position:fixed;top:0;left:-20000px;width:1123px}.pg{width:1123px;height:794px;overflow:hidden;background:#fff;color:#111;padding:36px 40px;font:13px/1.7 'Tajawal',Tahoma,Arial,sans-serif;position:relative}.pg header{display:flex;gap:16px;align-items:center;border-bottom:6px solid;border-image:linear-gradient(90deg,#8C5245,#D98350) 1;padding-bottom:8px;margin-bottom:8px}.pg header img{height:64px}.pg h1{font-size:20px;margin:0}.pg h2{font-size:18px;color:#8C5245;margin:10px 0 4px}.pg h3{font-size:14px;margin:10px 0 4px}.pg p{margin:3px 0}.pg table{border-collapse:collapse;width:100%;table-layout:fixed;font-size:12px}.pg th,.pg td{border:1px solid #bbb;padding:4px 7px;text-align:right;white-space:normal;overflow-wrap:anywhere}.pg th{background:#1E3A6E;color:#fff;border-bottom:2px solid #F28A22}.pg .sig{margin-top:30px}.pg .no{position:absolute;bottom:10px;left:40px;color:#666;font-size:11px}</style>`;
 document.body.appendChild(box);
 try{
  await document.fonts.ready;
  const pages=[];let pg;
  const add=()=>{pg=document.createElement('div');pg.className='pg';box.appendChild(pg);pages.push(pg)};
  const over=()=>pg.scrollHeight>pg.clientHeight;
  const src=document.createElement('div');src.innerHTML=head+body;add();
  for(const t of src.querySelectorAll('table')){const rs=[...t.rows],w=[...rs[0].cells].map((_,i)=>{const L=rs.map(r=>r.cells[i].textContent.length);return Math.sqrt(Math.min(90,Math.max(5,L[0],...L)))});
   const sum=w.reduce((x,y)=>x+y,0);t.insertAdjacentHTML('afterbegin','<colgroup>'+w.map(x=>`<col style="width:${x/sum*100}%">`).join('')+'</colgroup>')}
  /* ينقل العناوين العالقة في آخر الصفحة مع محتواها */
  const turn=()=>{const c=[];let e=pg.lastElementChild;while(e&&/^H[23]$|^P$/.test(e.tagName)){c.unshift(e);e=e.previousElementSibling}
   if(!e)c.length=0;while(c.length&&c[0].tagName==='P')c.shift();add();c.forEach(x=>pg.appendChild(x))};
  for(const el of [...src.children]){
   if(el.hasAttribute('data-new')&&pg.querySelector('h2'))add();
   if(el.tagName==='TABLE'){
    const cols=el.querySelector('colgroup'),[h,...rs]=[...el.rows];let t;
    const start=()=>{t=document.createElement('table');t.appendChild(cols.cloneNode(true));t.appendChild(h.cloneNode(true));pg.appendChild(t)};
    start();
    for(const r of rs){t.appendChild(r);if(over()&&(t.rows.length>2||pg.children.length>1)){r.remove();if(t.rows.length===1)t.remove();turn();start();t.appendChild(r)}}
   }else{pg.appendChild(el);if(over()&&pg.children.length>1){el.remove();turn();pg.appendChild(el)}}
  }
  const doc=new window.jspdf.jsPDF({orientation:'landscape',unit:'mm',format:'a4',compress:true});
  for(let i=0;i<pages.length;i++){
   pages[i].insertAdjacentHTML('beforeend',`<div class="no">صفحة ${i+1} من ${pages.length}</div>`);
   const cv=await html2canvas(pages[i],{scale:2,backgroundColor:'#fff',logging:false});
   if(i)doc.addPage();doc.addImage(cv.toDataURL('image/jpeg',.9),'JPEG',0,0,297,210)}
  await file(name,doc.output('blob'));
 }catch(e){toast('تعذر إنشاء ملف PDF')}
 finally{box.remove();busy=false}}
let slide=0;
function slides(){
 const S=branches().map(b=>stats(b.id)),t=k=>S.reduce((a,s)=>a+s[k],0);
 const top=branches().flatMap(b=>allRows(b.id)).filter(r=>r.actual!=null&&vdiff(r)!==0).sort((x,y)=>Math.abs(vdiff(y))-Math.abs(vdiff(x))).slice(0,8);
 const open=finds().filter(f=>f.status!=='منفذة').sort((a,b)=>['عالية','متوسطة','منخفضة'].indexOf(a.pri)-['عالية','متوسطة','منخفضة'].indexOf(b.pri));
 const recs=[];for(let i=0;i<open.length;i+=5)recs.push(['التوصيات',open.slice(i,i+5).map(f=>`<div class="item"><h3>${esc(f.rec||f.text)}</h3><p>${esc(bname(f.b))} · أولوية ${esc(f.pri)} · المسؤول: ${esc(f.who)||'—'}</p></div>`).join('')]);
 return [['جرد فروع صندوق التأمين الصحي العام',`<h2>سنة ${esc(meta().year)}</h2><p>${meta().cutoff?'تاريخ الجرد '+esc(meta().cutoff):''}</p><div class="items">${branches().map(b=>`<div class="item">${esc(b.name)}</div>`).join('')}</div>`],
  ['الخلاصة',`<div class="cards">${kpi('blue','البنود المجرودة',t('counted')+' / '+t('n'),'')}${kpi('blue','العدد الفعلي',fmt(t('qty')),'قطعة')}${kpi('amber','تحتاج صيانة',fmt(t('maint')),'قطعة')}${kpi('red','تالفة',fmt(t('bad')),'قطعة')}</div>`+summaryTable()],
  ...branches().map((b,i)=>[esc(b.name),`<p>${sentence(b)}</p><div class="cards">${kpi('blue','المجرود',S[i].counted+' / '+S[i].n,'بند')}${kpi('blue','العدد الفعلي',fmt(S[i].qty),'قطعة')}${kpi('amber','تحتاج صيانة',fmt(S[i].maint),'قطعة')}${kpi('red','تالفة',fmt(S[i].bad),'قطعة')}</div>`]),
  ...(recs.length?recs:[['التوصيات','<p>لا توجد توصيات مفتوحة.</p>']])]}
function showSlide(n){const a=slides();slide=Math.max(0,Math.min(n,a.length-1));const[h,body]=a[slide];
 $('#over').innerHTML=`<div class="show" role="dialog" aria-label="العرض التقديمي"><div class="show-h">${h}</div><div class="show-b">${body}</div><div class="show-f"><button class="btn" data-a="prev">السابق</button><span>${slide+1} / ${a.length}</span><button class="btn primary" data-a="next">التالي</button><button class="btn" data-a="endshow">إنهاء العرض</button></div></div>`}
function endShow(){$('#over').innerHTML='';document.fullscreenElement&&document.exitFullscreen().catch(()=>{})}
document.addEventListener('keydown',e=>{if(!$('.show'))return;if(e.key==='ArrowLeft'||e.key===' '){e.preventDefault();showSlide(slide+1)}else if(e.key==='ArrowRight')showSlide(slide-1);else if(e.key==='Escape')endShow()});
async function hash(p){const d=await crypto.subtle.digest('SHA-256',new TextEncoder().encode('jard:'+p));return [...new Uint8Array(d)].map(x=>x.toString(16).padStart(2,'0')).join('')}
const flag=v=>{try{if(v===undefined)return localStorage.getItem('jardLock')==='1';localStorage.setItem('jardLock',v?'1':'0')}catch(e){return false}};
function lockScreen(){close();endShow();flag(true);document.body.classList.add('locked');
 $('#over').innerHTML=`<div class="lock"><form class="modal" id="lf"><img src="${$('.emblem img').src}" alt=""><h3>المنظومة مقفلة</h3><input id="pw" type="password" inputmode="numeric" aria-label="رمز الدخول" placeholder="رمز الدخول" autocomplete="off"><button class="btn primary">فتح</button></form></div>`;$('#pw').focus()}
function unlock(){flag(false);document.body.classList.remove('locked');$('#over').innerHTML=''}
function lock(){if(mode==='loading'){toast('انتظر حتى يكتمل تحميل البيانات');return}
 if(meta().pin){lockScreen();return}
 modal('تعيين رمز القفل',[['p1','رمز جديد (4 خانات على الأقل)',''],['p2','أعد كتابة الرمز','']],async v=>{
  if(v.p1.length<4||v.p1!==v.p2){toast('الرمز قصير أو غير متطابق');return false}
  if(!await save('meta',Object.assign(meta(),{pin:await hash(v.p1)})))return false;setTimeout(lockScreen)},'تعيين وقفل');
 $('#f').querySelectorAll('input').forEach(i=>i.type='password')}
function importPick(){modal('استيراد من Excel',[['b','الفرع',state.b,branches().map(b=>[b.id,b.name])],['c','نوع الجرد',state.c,CATS.map(x=>[x[0],x[1]])]],v=>{state.b=v.b;state.c=v.c;state.view='reg';close();render();$('#xl').click();return false},'اختيار الملف');
 $('#f').insertAdjacentHTML('beforeend','<button type="button" class="btn" data-a="tpl">تنزيل نموذج الإدخال</button>')}
document.addEventListener('click',e=>{const t=e.target.closest('[data-a]');if(!t)return;const{a,id,k,b,lib}=t.dataset;if(t.dataset.c)state.c=t.dataset.c;
 if(a==='go'){state.view=k;state.q='';render()}
 else if(a==='close')close();
 else if(a==='edit')editRow(id);
 else if(a==='del'){const br=state.b,c=state.c,r=rows(br,c).find(x=>x.id===id);confirmDel('سيُحذف البند: '+r.name,()=>save('r_'+br+'_'+c,{rows:rows(br,c).filter(x=>x.id!==id)}))}
 else if(a==='find')editFind(id,lib);
 else if(a==='fdel')confirmDel('ستُحذف هذه الملاحظة وتوصيتها.',()=>save('findings',{list:finds().filter(x=>x.id!==id)}));
 else if(a==='imp')$('#xl').click();
 else if(a==='tpl'){const d=book([['نموذج',[COLS]]]);d&&file('jard-template.xlsx',d)}
 else if(a==='xlsx')exportAll();
 else if(a==='rep')report(b);
 else if(a==='tadd')editTask(null,id);
 else if(a==='tedit')editTask(id);
 else if(a==='tdel'){const x=allTasks().find(t=>t.id===id);confirmDel('سيُحذف البند من خطة كل الفروع: '+x.t,()=>savePlan(phases().map(p=>Object.assign({},p,{tasks:p.tasks.filter(t=>t.id!==id)}))))}
 else if(a==='phadd')editPhase();
 else if(a==='phedit')editPhase(id);
 else if(a==='phdel'){const p=phases().find(p=>p.id===id);confirmDel('ستُحذف المرحلة «'+p.title+'» وعدد بنودها '+p.tasks.length+' من خطة كل الفروع.',()=>savePlan(phases().filter(q=>q.id!==id)))}
 else if(a==='planreset'){modal('استرجاع الخطة الأصلية',[],()=>{return save('plan',{phases:PHASES.map(([title,l],i)=>({id:'ph'+i,title,tasks:l.map(([id,t,how,proof])=>({id,t,how,proof}))}))})},'استرجاع');$('#f .grid2').textContent='ستُلغى تعديلاتك على بنود الخطة وترجع القائمة الأصلية.'}
 else if(a==='html')downloadTool();
 else if(a==='flsel'){state.fi=+t.dataset.i;render()}
 else if(a==='tyadd')modal('إضافة صنف للقائمة',[['c','النوع','assets',[['assets','الأصول الثابتة'],['store','القرطاسية والمستهلكات']]],['n','اسم الصنف','']],async v=>{const n=v.n.trim();if(!n){toast('اكتب اسم الصنف');return false}const T=types();if(T[v.c].includes(n)){toast('الصنف موجود في القائمة');return false}return save('types',Object.assign({},T,{[v.c]:[...T[v.c],n]}))},'إضافة');
 else if(a==='tytog'){state.tdel=!state.tdel;render()}
 else if(a==='tyreset')modal('استرجاع القائمة الأصلية',[],()=>save('types',{assets:ASSET_T,store:STORE_T}),'استرجاع');
 else if(a==='flxlsx'){const bd=sites(state.b).find(x=>x.id===state.bld)||sites(state.b)[0];if(!bd){toast('أضف مبنى أولاً');return}const fl=bd.floors[Math.min(state.fi,bd.floors.length-1)],R=allRows(state.b).filter(r=>r.bld===bd.name&&r.fl===fl.name);const d=book([[fl.name.slice(0,31),[['م','النوع',...COLS],...R.map((r,i)=>[i+1,cname(r.c),...toRow(r)])]]]);d&&file('floor-'+state.b+'-'+meta().year+'.xlsx',d)}
 else if(a==='chip'&&state.tdel){const T=types();save('types',Object.assign({},T,{[t.dataset.c]:T[t.dataset.c].filter(x=>x!==t.dataset.n)}))}
 else if(a==='chip'){const f=$('#ff');f.elements.c.value=t.dataset.c;f.elements.name.value=t.dataset.n;f.elements.actual.focus();f.scrollIntoView({block:'center'})}
 else if(false){const bd=sites(state.b).find(x=>x.id===state.bld)||sites(state.b)[0];editRow(null,{name:t.dataset.n,bld:bd.name,fl:bd.floors[Math.min(state.fi,bd.floors.length-1)].name})}
 else if(a==='fldone'){const bd=sites(state.b).find(x=>x.id===state.bld)||sites(state.b)[0],i=Math.min(state.fi,bd.floors.length-1);saveSites(((docs.sites||{}).list||[]).map(x=>x.id!==bd.id?x:Object.assign({},x,{floors:x.floors.map((f,j)=>j===i?Object.assign({},f,{done:!f.done}):f)})))}
 else if(a==='bldadd')modal('إضافة مبنى',[['name','اسم المبنى (مثال: المبنى الرئيسي)',''],['n','عدد الطوابق','3'],['g','هل فيه طابق أرضي؟','لا',[['لا','لا'],['نعم','نعم']]]],async v=>{const n=num(v.n);if(!v.name.trim()||!n||n<1||n>12){toast('اكتب اسم المبنى وعدد طوابق من 1 إلى 12');return false}const names=[...(v.g==='نعم'?['الطابق الأرضي']:[]),...Array.from({length:n},(_,i)=>'الطابق '+ORD[i])];const x={id:'s'+uid(),b:state.b,name:v.name.trim(),floors:names.map(name=>({name}))};state.bld=x.id;state.fi=0;return saveSites([...((docs.sites||{}).list||[]),x])},'إضافة');
 else if(a==='blddel'){const bd=sites(state.b).find(x=>x.id===state.bld)||sites(state.b)[0];confirmDel('سيُحذف المبنى «'+bd.name+'» وطوابقه من هذه الشاشة. الأصول المسجلة تبقى في «سجلات الجرد».',()=>saveSites(((docs.sites||{}).list||[]).filter(x=>x.id!==bd.id)))}
 else if(a==='impx')importPick();
 else if(a==='pdf')printView();
 else if(a==='show'){showSlide(0);document.documentElement.requestFullscreen?.().catch(()=>{})}
 else if(a==='next')showSlide(slide+1);
 else if(a==='prev')showSlide(slide-1);
 else if(a==='endshow')endShow();
 else if(a==='lock')lock();
 else if(a==='addb')modal('إضافة فرع',[['name','اسم الفرع','']],async v=>{if(!v.name.trim())return false;return save('meta',Object.assign(meta(),{branches:[...branches(),{id:'b'+uid(),name:v.name.trim()}]}))});
 else if(a==='backup')file('jard-backup-'+meta().year+'.json',JSON.stringify(docs));
 else if(a==='restore')$('#bk').click()});
document.addEventListener('input',e=>{if(e.target.id==='q'){state.q=e.target.value;$('#regBody').innerHTML=regTable()}});
document.addEventListener('change',e=>{const t=e.target,s=t.dataset.s;if(!s)return;
 if(s==='b'||s==='c'||s==='bld'){state.tdel=false;state[s]=t.value;if(s!=='c')state.fi=0;if(s==='b')state.bld='';render()}
 else if(s==='task'||s==='tnote'){const d=docs['t_'+state.b]||{};save('t_'+state.b,{done:Object.assign({},d.done,s==='task'?{[t.dataset.k]:t.checked}:{}),notes:Object.assign({},d.notes,s==='tnote'?{[t.dataset.k]:t.value}:{})})}
 else if(s==='com')save('meta',Object.assign(meta(),{committee:Object.assign({},meta().committee,{[state.b]:t.value})}));
 else if(s==='com2')save('meta',Object.assign(meta(),{committee:Object.assign({},meta().committee,{[t.dataset.id]:t.value})}));
 else if(s==='bname')save('meta',Object.assign(meta(),{branches:branches().map(x=>x.id===t.dataset.id?{id:x.id,name:t.value.trim()||x.name}:x)}));
 else save('meta',Object.assign(meta(),{[s]:t.value}))});
$('#xl').addEventListener('change',async e=>{const f=e.target.files[0];e.target.value='';if(!f)return;const br=state.b,c=state.c;
 try{const buf=await f.arrayBuffer();const wb=/\.csv$/i.test(f.name)?XLSX.read(new TextDecoder().decode(buf),{type:'string'}):XLSX.read(buf);
  const a=XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]],{header:1,defval:''});
  const h=(a[0]||[]).map(x=>String(x).trim()),ix=COLS.map(x=>h.indexOf(x));if(ix[6]<0)ix[6]=h.indexOf('العدد');
  if(ix[1]<0){toast('الملف لا يحتوي عمود «اسم الأصل ووصفه». استعمل نموذج الإدخال');return}
  const g=(r,i)=>ix[i]<0?'':r[ix[i]];
  const n=a.slice(1).filter(r=>String(g(r,1)).trim()).map(r=>({id:uid(),code:String(g(r,0)),name:String(g(r,1)).trim(),bld:String(g(r,2)),fl:String(g(r,3)),dept:String(g(r,4)),book:num(g(r,5))??0,actual:num(g(r,6)),cond:String(g(r,7))||COND[0],usable:num(g(r,8)),maint:num(g(r,9)),bad:num(g(r,10)),note:String(g(r,11))}));
  modal('استيراد ملف',[],()=>save('r_'+br+'_'+c,{rows:[...rows(br,c),...n]}),'إضافة البنود');$('#f .grid2').textContent='ستُضاف '+n.length+' بنداً إلى '+bname(br)+' · '+cname(c)}
 catch(err){toast('تعذرت قراءة الملف')}});
$('#bk').addEventListener('change',async e=>{const f=e.target.files[0];e.target.value='';if(!f)return;
 try{const d=JSON.parse(await f.text());const keys=Object.keys(d).filter(k=>/^(meta|plan|sites|types|findings|t_[\w-]+|r_[\w-]+)$/.test(k));if(!keys.length)throw 0;
  modal('استرجاع نسخة',[],async()=>{for(const k of keys)if(!await save(k,d[k]))return false;toast('تم الاسترجاع')},'استرجاع');$('#f .grid2').textContent='ستحل بيانات الملف محل البيانات الحالية في الأقسام الموجودة فيه.'}
 catch(err){toast('الملف ليس نسخة احتياطية صالحة')}});
function local(){mode='local';let d=null;try{d=JSON.parse(localStorage.getItem('jard'))}catch(e){}docs=d||Object.assign({},window.__SEED||{});render()}
/* نسخة مستقلة من الأداة مع بياناتها الحالية */
function downloadTool(){if(mode==='loading'){toast('انتظر حتى يكتمل تحميل البيانات');return}
 const body=SRC;
 const seed='<scr'+'ipt id="seed">window.__SEED='+JSON.stringify(docs).replace(/</g,'\\u003c')+'</scr'+'ipt>\n';
 file('jard-tool.html','<!doctype html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>body{margin:0}[hidden]{display:none!important}</style></head><body>'+seed+body+'</bo'+'dy></html>')}
render();
if(flag())lockScreen();
(async()=>{const c=window.claude;if(!c||!c.use){local();return}
 c.use('downloads').then(x=>dl=x);
 db=await c.use('db');if(!db){local();return}
 db.collection('jard').onSnapshot(s=>{docs={};s.docs.forEach(d=>docs[d.id]=d.data());if(!s.metadata.fromCache)mode='db';render()},()=>{mode='loading';render();toast('انقطع الاتصال بالبيانات. حدّث الصفحة')})})();
</script>
</body></html>
