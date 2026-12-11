<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>OneTiers – Minecraft PvP Rankings</title>
<meta name="claude:search" content="OneTiers is a Minecraft PvP tier list website in the style of MCTiers. Browse rankings per kit (Vanilla, UHC, Pot, NethPot, SMP, Sword, Axe, Mace, Spear), open player profiles, log in with Discord DM verification, spend points in a shop and view tier statistics charts. Dark esports look.">
<style>
:root{--bg:#0b0b10;--p:#14141c;--p2:#1c1c27;--b:#2a2a3a;--t:#ececf4;--m:#8b8ba3;--a:#ff3b3b;--g:#f5c542;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:light){:root:not([data-theme="dark"]){--bg:#f3f3f8;--p:#fff;--p2:#ececf4;--b:#d6d6e4;--t:#15151f;--m:#63637a;color-scheme:light}}
:root[data-theme="dark"]{--bg:#0b0b10;--p:#14141c;--p2:#1c1c27;--b:#2a2a3a;--t:#ececf4;--m:#8b8ba3}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--t);font:15px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
button,input{font:inherit;color:inherit}button{cursor:pointer}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--p);border-bottom:1px solid var(--b);display:flex;align-items:center;gap:8px;padding:10px 16px;flex-wrap:wrap}
.logo{font-weight:800;font-size:20px;letter-spacing:.5px;margin-right:12px}.logo b{color:var(--a)}
nav{display:flex;gap:4px;flex:1}nav button,.btn{background:none;border:1px solid transparent;border-radius:8px;padding:7px 12px;color:var(--m)}
nav button.on,nav button:hover{background:var(--p2);color:var(--t)}
.btn{background:var(--a);color:#fff;border-color:transparent;font-weight:600}.btn.alt{background:var(--p2);color:var(--t);border-color:var(--b)}.btn:disabled{opacity:.45;cursor:default}
main{max-width:1100px;margin:0 auto;padding:16px}
.kits{display:flex;gap:6px;overflow-x:auto;padding-bottom:8px}
.kits button{white-space:nowrap;background:var(--p);border:1px solid var(--b);border-radius:10px;padding:8px 12px}
.kits button.on{border-color:var(--a);background:var(--p2)}
.ic{width:16px;height:16px;vertical-align:-3px;margin-right:4px;flex:none}
.bar{display:flex;gap:10px;margin:12px 0;flex-wrap:wrap}
input[type=text]{background:var(--p);border:1px solid var(--b);border-radius:8px;padding:9px 12px;min-width:220px}
.card{background:var(--p);border:1px solid var(--b);border-radius:12px;padding:14px}
.tw{overflow-x:auto}table{width:100%;border-collapse:separate;border-spacing:0 6px;min-width:620px}
th{text-align:left;color:var(--m);font-size:12px;text-transform:uppercase;padding:4px 10px}
td{background:var(--p);padding:10px;border-top:1px solid var(--b);border-bottom:1px solid var(--b)}
td:first-child{border-left:1px solid var(--b);border-radius:10px 0 0 10px;width:60px;font-weight:800}td:last-child{border-right:1px solid var(--b);border-radius:0 10px 10px 0;text-align:right}
tr.row{cursor:pointer}tr.row:hover td{background:var(--p2)}
.top1 td:first-child{color:#f5c542}.top2 td:first-child{color:#c0c7d1}.top3 td:first-child{color:#cd7f32}
.pl{display:flex;align-items:center;gap:10px}
.av{width:34px;height:34px;border-radius:8px;display:grid;place-items:center;font-weight:800;color:#fff;flex:none}
.ttl{font-size:11px;color:var(--m)}
.sk{border-radius:6px;flex:none;image-rendering:pixelated}
.reg{font-size:12px;font-weight:700;padding:3px 8px;border-radius:6px}
.EU{background:#1d6b3a;color:#fff}.NA{background:#8a3a1d;color:#fff}.AS{background:#5a2d8a;color:#fff}
.tg{display:inline-flex;align-items:center;gap:4px;margin:2px;padding:3px 7px;border-radius:7px;font-size:12px;font-weight:700;background:var(--p2);border:1px solid var(--b)}
.t1{color:#f5c542}.t2{color:#ff9d4a}.t3{color:#6cc8ff}.t4{color:#9aa8ff}.t5{color:#9a9ab0}
.g2{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:14px}
h2{margin:6px 0 12px}h3{margin:0 0 10px;font-size:15px}
.shop{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:12px}
.item{display:flex;flex-direction:column;gap:8px}.item .pr{color:var(--g);font-weight:800}
.ov{position:fixed;inset:0;background:#000a;display:none;align-items:center;justify-content:center;padding:16px;z-index:9}
.ov.on{display:flex}.md{width:min(560px,100%);max-height:90vh;overflow:auto;background:var(--p);border:1px solid var(--b);border-radius:14px;padding:20px}
.x{float:right;background:none;border:0;font-size:22px;color:var(--m)}
.m{color:var(--m)}.lst{display:flex;flex-direction:column;gap:6px;font-size:13px}
.lst div{display:flex;justify-content:space-between;gap:8px;background:var(--p2);border-radius:8px;padding:6px 10px}
#toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(20px + env(safe-area-inset-bottom,0px));background:var(--p2);border:1px solid var(--b);padding:10px 16px;border-radius:10px;display:none;z-index:20;max-width:90vw}
footer{text-align:center;color:var(--m);padding:24px;font-size:13px}
svg text{fill:var(--m);font-size:11px}
</style></head>
<body>
<header>
 <div class="logo">One<b>Tiers</b></div>
 <nav><button data-v="rank" class="on">Rankings</button><button data-v="stats">Statistics</button><button data-v="shop">Shop</button><button data-v="about">Discord</button></nav>
 <div id="me"></div>
</header>
<main id="app"></main>
<footer>© OneTiers 2026 · Not affiliated with Mojang or MCTiers · Server IP: play.onetiers.example</footer>

<div class="ov" id="ov"><div class="md" id="md"></div></div>
<div id="toast"></div>

<script>
const KITS=[["overall","Overall"],["diabed","DiaBed"],["bedcart","BedCart"],["ltcart","LT Cart"],["htcart","HT Cart"],["debuffspear","DebuffSpear"],["diaspear","DiaSpear"],["moneysmp","MoneySMP"],["nethuhc","Neth UHC"],["ironsword","Iron Sword"]];
const SH={diabed:"DBed",bedcart:"BCart",ltcart:"LTC",htcart:"HTC",debuffspear:"DbSp",diaspear:"DSp",moneysmp:"$SMP",nethuhc:"NUHC",ironsword:"Iron"};
const cart=(c,t)=>`<rect x="5" y="2" width="6" height="4" fill="${t}"/><path d="M2 6h12l-1.5 6h-9z" fill="${c}"/><circle cx="5" cy="13.5" r="1.5" fill="#ccc"/><circle cx="11" cy="13.5" r="1.5" fill="#ccc"/>`;
const spear=(c,x)=>`<path d="M2 14L11 5" stroke="#8b5a2b" stroke-width="2" stroke-linecap="round"/><polygon points="10,3 14,2 13,6" fill="${c}"/>${x||""}`;
const ICS={
 overall:'<path d="M4 2h8v4a4 4 0 0 1-8 0z" fill="#f5c542"/><path d="M2 3h2v2a2 2 0 0 1-2-2zM14 3h-2v2a2 2 0 0 0 2-2z" fill="#c99a1e"/><rect x="7" y="9" width="2" height="3" fill="#c99a1e"/><rect x="5" y="12" width="6" height="2" rx="1" fill="#f5c542"/>',
 diabed:'<rect x="1" y="7" width="14" height="4" rx="1" fill="#e5484d"/><rect x="1" y="5" width="5" height="3" rx="1" fill="#fff"/><rect x="1" y="11" width="2" height="3" fill="#4cc9f0"/><rect x="13" y="11" width="2" height="3" fill="#4cc9f0"/><rect x="6" y="7" width="9" height="1.5" fill="#4cc9f0"/>',
 bedcart:cart("#8b8ba3","#e5484d"),ltcart:cart("#6cc8ff","#ff9d4a"),htcart:cart("#f5c542","#ff9d4a"),
 debuffspear:spear("#b04cf0",'<circle cx="12" cy="11" r="2.5" fill="#b04cf0"/>'),diaspear:spear("#4cc9f0"),
 moneysmp:'<circle cx="8" cy="8" r="6.5" fill="#30a46c"/><text x="8" y="11.5" text-anchor="middle" style="fill:#fff;font-size:9px;font-weight:700">$</text>',
 nethuhc:'<path d="M8 14S2 10 2 6a3 3 0 0 1 6-1 3 3 0 0 1 6 1c0 4-6 8-6 8z" fill="#ff6a2b"/>',
 ironsword:'<path d="M14 2l-1 4-6 6-3-3 6-6z" fill="#d0d4da"/><path d="M3 9l4 4" stroke="#8b5a2b" stroke-width="2"/><path d="M2 14l3-3" stroke="#5a3a1a" stroke-width="2"/>',
 flame:'<path d="M8 1c1 3 4 4 4 8a4 4 0 0 1-8 0c0-2 1-3 2-4 0 2 1 2 1 1 0-2 0-3 1-5z" fill="#ff6a2b"/>',
 crown:'<path d="M1 12V4l4 4 3-5 3 5 4-4v8z" fill="#f5c542"/>',
 star:'<polygon points="8,1 10,6 15,6 11,9.5 12.5,15 8,11.5 3.5,15 5,9.5 1,6 6,6" fill="#b585ff"/>'};
const ic=id=>`<svg class="ic" viewBox="0 0 16 16" aria-hidden="true">${ICS[id]||""}</svg>`;
const KN=id=>KITS.find(k=>k[0]===id)[1];
const bd=k=>ICS[k]?ic(k):k;
const SKIN=["#f1c27d","#e0ac69","#c68642","#8d5524","#ffdbac"],HAIR=["#2b1b10","#5a3a1a","#d9b44a","#222","#a33a1a","#7a7a8c"],EYE=["#3e63dd","#30a46c","#5a3a1a","#4cc9f0"];
function skin(p,s){let h=0;for(const c of p.n)h=(h*31+c.charCodeAt(0))>>>0;const r=rng(h),pk=a=>a[Math.floor(r()*a.length)];
 const sk=pk(SKIN),hr=pk(HAIR),ey=pk(EYE);let o="";const px=(x,y,c)=>o+=`<rect x="${x}" y="${y}" width="1" height="1" fill="${c}"/>`;
 for(let y=0;y<8;y++)for(let x=0;x<8;x++){let c=sk;if(y===0||(y===1&&(x<2||x>5||r()<.5)))c=hr;else if(y<4&&(x===0||x===7)&&r()<.7)c=hr;px(x,y,c)}
 px(1,4,"#fff");px(2,4,ey);px(5,4,ey);px(6,4,"#fff");px(3,5,"#0002");px(4,5,"#0002");px(3,6,"#7a4a3a");px(4,6,"#7a4a3a");
 return `<svg class="sk" width="${s}" height="${s}" viewBox="0 0 8 8" shape-rendering="crispEdges" aria-hidden="true">${o}</svg>`}
const T=["HT1","LT1","HT2","LT2","HT3","LT3","HT4","LT4","HT5","LT5"],PTS=[60,45,30,20,10,6,4,3,2,1];
const tc=i=>"t"+(Math.floor(i/2)+1);
const NAMES="Marlowe,Kryptic,ZeroPing,Vexa,Nightfall,Cobalt,Axiom,Rift,Sable,Quartz,Helix,Onyx,Blaze,Frostbyte,Nova,Drift,Wraith,Zephyr,Ember,Cipher,Tundra,Pulse,Ghoul,Mirage,Static,Venom,Lunar,Rogue,Talon,Orbit".split(",");
const TESTERS=["Aegis","Brutus","Cleo","Dray","Elio","Fenrir"];
const MO=["Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov"];
function rng(s){return()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
const R=rng(7),COL=["#e5484d","#3e63dd","#30a46c","#8e4ec6","#f76b15","#12a594","#d6409f"];
const P=NAMES.map((n,i)=>{const k={},h=[];KITS.slice(1).forEach(([id])=>{if(R()<.65){const t=Math.min(9,Math.floor(Math.pow(R(),1.6)*10));k[id]=t;h.push({m:Math.floor(R()*10),kit:id,t,by:TESTERS[Math.floor(R()*6)]})}});h.sort((a,b)=>a.m-b.m);
 return{n,c:COL[i%7],r:["EU","NA","AS"][Math.floor(R()*3)],k,h,title:""}}).filter(p=>Object.keys(p.k).length);
P.forEach(p=>p.pts=Object.values(p.k).reduce((s,t)=>s+PTS[t],0));
P.sort((a,b)=>b.pts-a.pts);P.forEach((p,i)=>p.title=["Combat Master","Combat Ace","Combat Specialist","Combat Cadet","Combat Novice"][Math.min(4,Math.floor(i/6))]);

/* ---------- state ---------- */
let S={u:null,pts:0,own:[],col:null,badge:null,nick:null},view="rank",kit="overall",q="";
try{const s=localStorage.getItem("ot");if(s)S=JSON.parse(s)}catch(e){}
const save=()=>{try{localStorage.setItem("ot",JSON.stringify(S))}catch(e){}};
const $=s=>document.querySelector(s);
const toast=m=>{const t=$("#toast");t.textContent=m;t.style.display="block";clearTimeout(toast.i);toast.i=setTimeout(()=>t.style.display="none",4500)};
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const kp=(p,id)=>id==="overall"?p.pts:(p.k[id]!=null?PTS[p.k[id]]:-1);
const kitIcon=id=>ic(id);

/* ---------- header ---------- */
function head(){const m=$("#me");
 m.innerHTML=S.u?`<span style="color:${S.col||"inherit"};font-weight:700">${S.badge?bd(S.badge):""}${esc(S.nick||S.u)}</span> <span class="m">· ${S.pts} pts</span> <button class="btn alt" id="lo">Log out</button>`:`<button class="btn" id="li">Log in with Discord</button>`;
 if(S.u)$("#lo").onclick=()=>{S.u=null;save();head();render()};else $("#li").onclick=login}
document.querySelectorAll("nav button").forEach(b=>b.onclick=()=>{view=b.dataset.v;document.querySelectorAll("nav button").forEach(x=>x.classList.toggle("on",x===b));render()});

/* ---------- views ---------- */
function render(){const a=$("#app");({rank:rankV,stats:statsV,shop:shopV,about:aboutV})[view](a)}
function rankV(a){
 const list=P.filter(p=>kp(p,kit)>=0&&p.n.toLowerCase().includes(q)).sort((x,y)=>kp(y,kit)-kp(x,kit));
 a.innerHTML=`<div class="kits">${KITS.map(k=>`<button data-k="${k[0]}" class="${k[0]===kit?"on":""}">${ic(k[0])}${k[1]}</button>`).join("")}</div>
 <div class="bar"><input type="text" id="q" placeholder="Search player…" value="${esc(q)}"></div>
 <div class="tw"><table><tr><th>#</th><th>Player</th><th>Region</th><th>Tiers</th><th style="text-align:right">Points</th></tr>
 ${list.map((p,i)=>`<tr class="row ${i<3?"top"+(i+1):""}" data-p="${p.n}"><td>${i+1}.</td>
 <td><div class="pl">${skin(p,i<3?46:34)}<div><b>${esc(p.n)}</b><div class="ttl">${p.title} · ${p.pts} pts</div></div></div></td>
 <td><span class="reg ${p.r}">${p.r}</span></td>
 <td>${kit==="overall"?Object.entries(p.k).map(([id,t])=>`<span class="tg ${tc(t)}" title="${id}">${kitIcon(id)} ${T[t]}</span>`).join(""):`<span class="tg ${tc(p.k[kit])}">${kitIcon(kit)} ${T[p.k[kit]]}</span>`}</td>
 <td>${kp(p,kit)}</td></tr>`).join("")||`<tr><td colspan="5">No players found.</td></tr>`}</table></div>`;
 a.querySelectorAll("[data-k]").forEach(b=>b.onclick=()=>{kit=b.dataset.k;rankV(a)});
 a.querySelectorAll(".row").forEach(r=>r.onclick=()=>profile(r.dataset.p));
 $("#q").oninput=e=>{q=e.target.value.toLowerCase();const f=e.target.selectionStart;rankV(a);const n=$("#q");n.focus();n.setSelectionRange(f,f)}}

function profile(n){const p=P.find(x=>x.n===n);
 const mine=S.u&&S.u.toLowerCase()===n.toLowerCase();
 $("#md").innerHTML=`<button class="x" onclick="closeM()">×</button>
 <div class="pl">${skin(p,64)}<div><h2 style="margin:0">${esc(p.n)}</h2><div class="ttl">${p.title} · <span class="reg ${p.r}">${p.r}</span> · ${p.pts} pts · #${P.indexOf(p)+1} overall</div></div></div>
 <h3 style="margin-top:16px">Tiers</h3><div>${Object.entries(p.k).map(([id,t])=>`<span class="tg ${tc(t)}">${kitIcon(id)}${KN(id)} ${T[t]}</span>`).join("")}</div>
 <h3 style="margin-top:16px">Test history</h3><div class="lst">${p.h.map(e=>`<div><span>${kitIcon(e.kit)}${KN(e.kit)} → <b class="${tc(e.t)}">${T[e.t]}</b></span><span class="m">tested by ${e.by} · ${MO[e.m]}</span></div>`).join("")}</div>
 <h3 style="margin-top:16px">Points progress</h3>${line(cum(p),240,90)}`;
 $("#ov").classList.add("on")}
const closeM=()=>$("#ov").classList.remove("on");
$("#ov").onclick=e=>{if(e.target.id==="ov")closeM()};
function cum(p){let s=0;return MO.map((_,m)=>{p.h.filter(e=>e.m===m).forEach(e=>s+=PTS[e.t]);return s})}

/* ---------- charts ---------- */
function line(d,w=420,h=140,lab=MO){const mx=Math.max(...d,1),pad=24,x=i=>pad+i*(w-pad-8)/(d.length-1),y=v=>h-18-(v/mx)*(h-34);
 return`<svg viewBox="0 0 ${w} ${h}" width="100%" role="img"><polyline fill="none" stroke="var(--a)" stroke-width="2.5" points="${d.map((v,i)=>x(i)+","+y(v)).join(" ")}"/>${d.map((v,i)=>`<circle cx="${x(i)}" cy="${y(v)}" r="3" fill="var(--a)"/>`).join("")}${lab.map((l,i)=>i%2?"":`<text x="${x(i)}" y="${h-4}" text-anchor="middle">${l}</text>`).join("")}<text x="2" y="12">${mx}</text></svg>`}
function bars(d,w=420,h=150){const mx=Math.max(...d.map(x=>x[1]),1),bw=(w-20)/d.length;
 return`<svg viewBox="0 0 ${w} ${h}" width="100%" role="img">${d.map((x,i)=>{const bh=x[1]/mx*(h-40);return`<rect x="${10+i*bw+3}" y="${h-22-bh}" width="${bw-6}" height="${bh}" rx="3" fill="${x[2]||"var(--a)"}"/><text x="${10+i*bw+bw/2}" y="${h-8}" text-anchor="middle">${x[0]}</text><text x="${10+i*bw+bw/2}" y="${h-26-bh}" text-anchor="middle">${x[1]}</text>`}).join("")}</svg>`}
function statsV(a){
 const all=P.flatMap(p=>p.h.map(e=>({...e,p:p.n})));
 const dist=T.map((t,i)=>[t,P.reduce((s,p)=>s+Object.values(p.k).filter(v=>v===i).length,0),["#f5c542","#f5c542","#ff9d4a","#ff9d4a","#6cc8ff","#6cc8ff","#9aa8ff","#9aa8ff","#9a9ab0","#9a9ab0"][i]]);
 const perM=MO.map((_,m)=>all.filter(e=>e.m===m).length);
 const tests=TESTERS.map(t=>[t,all.filter(e=>e.by===t).length]).sort((x,y)=>y[1]-x[1]);
 const perKit=KITS.slice(1).map(([id])=>[SH[id],P.filter(p=>p.k[id]!=null).length]);
 const hi=all.filter(e=>e.t<=1).length;
 a.innerHTML=`<h2>Statistics</h2><div class="g2" style="margin-bottom:14px">
 <div class="card"><div class="m">Ranked players</div><h2 style="margin:0">${P.length}</h2></div>
 <div class="card"><div class="m">Tests completed</div><h2 style="margin:0">${all.length}</h2></div>
 <div class="card"><div class="m">Tier 1 results</div><h2 style="margin:0">${hi}</h2></div></div>
 <div class="g2">
 <div class="card"><h3>Tiers gained per month</h3>${line(perM)}</div>
 <div class="card"><h3>Tier distribution</h3>${bars(dist)}</div>
 <div class="card"><h3>Tests by tester</h3>${bars(tests.map(t=>[t[0],t[1],"#3e63dd"]))}</div>
 <div class="card"><h3>Players per kit</h3>${bars(perKit.map(t=>[t[0],t[1],"#30a46c"]))}</div>
 <div class="card"><h3>Latest tests</h3><div class="lst">${all.sort((x,y)=>y.m-x.m).slice(0,8).map(e=>`<div><span><b>${esc(e.p)}</b> ${kitIcon(e.kit)} <span class="${tc(e.t)}">${T[e.t]}</span></span><span class="m">by ${e.by}</span></div>`).join("")}</div></div>
 <div class="card"><h3>Top 3 per tester</h3><div class="lst">${TESTERS.map(t=>`<div><b>${t}</b><span class="m">${all.filter(e=>e.by===t).slice(0,3).map(e=>e.p).join(", ")}</span></div>`).join("")}</div></div></div>`}

const ITEMS=[["Name color: Crimson",80,"col","#ff5a5f"],["Name color: Aqua",80,"col","#3ee0d0"],["Name color: Gold",120,"col","#f5c542"],["Name color: Violet",120,"col","#b585ff"],["Badge: Flame",150,"badge","flame"],["Badge: Crown",300,"badge","crown"],["Badge: Star",220,"badge","star"],["Custom nickname",200,"nick",""]];
function shopV(a){
 a.innerHTML=`<h2>Points Shop</h2><p class="m">Earn points from your tier results and spend them on profile cosmetics.${S.u?` You have <b style="color:var(--g)">${S.pts} pts</b>.`:" Log in to start shopping."}</p>
 <div class="shop">${ITEMS.map((it,i)=>{const own=S.own.includes(i);return`<div class="card item"><b>${it[0]}</b><span class="pr">${it[1]} pts</span>
 <button class="btn ${own?"alt":""}" data-i="${i}" ${S.u?"":"disabled"}>${own?(isOn(it)?"Equipped":"Equip"):"Buy"}</button></div>`}).join("")}</div>
 ${S.u?`<p class="m" style="margin-top:14px"><button class="btn alt" id="gift">+50 demo points</button> Demo only – real points come from your verified tier results.</p>`:""}`;
 a.querySelectorAll("[data-i]").forEach(b=>b.onclick=()=>buy(+b.dataset.i));
 if(S.u)$("#gift").onclick=()=>{S.pts+=50;save();head();shopV(a)}}
const isOn=it=>it[2]==="col"?S.col===it[3]:it[2]==="badge"?S.badge===it[3]:false;
function buy(i){const it=ITEMS[i];
 if(!S.own.includes(i)){if(S.pts<it[1])return toast("Not enough points.");S.pts-=it[1];S.own.push(i)}
 if(it[2]==="col")S.col=it[3];if(it[2]==="badge")S.badge=it[3];
 if(it[2]==="nick"){const n=prompt?null:null;nickDialog();return}
 save();head();shopV($("#app"))}
function nickDialog(){$("#md").innerHTML=`<button class="x" onclick="closeM()">×</button><h2>Custom nickname</h2><p class="m">Shown on the site instead of your Discord name (3–16 characters).</p><input type="text" id="nk" maxlength="16" value="${esc(S.nick||S.u)}"> <button class="btn" id="nks">Save</button>`;
 $("#ov").classList.add("on");$("#nks").onclick=()=>{const v=$("#nk").value.trim();if(v.length<3)return toast("Too short.");S.nick=v;save();closeM();head();shopV($("#app"))}}

function aboutV(a){a.innerHTML=`<h2>Get tested</h2><div class="g2"><div class="card"><h3>How it works</h3><ol class="m"><li>Join our Discord server.</li><li>Open a ticket in the kit you want to be tested in.</li><li>A tester schedules a match on the server.</li><li>The bot posts your tier and your profile updates.</li></ol></div>
 <div class="card"><h3>Join the community</h3><p class="m">Server IP: <b>play.onetiers.example</b></p><button class="btn" onclick="toast('Add your Discord invite link here.')">Join Discord</button></div></div>`}

/* ---------- login (Discord DM verification) ---------- */
function login(){
 $("#md").innerHTML=`<button class="x" onclick="closeM()">×</button><h2>Log in with Discord</h2>
 <p class="m">Enter your Discord username. Our bot will send you a one-time code in a direct message.</p>
 <input type="text" id="du" placeholder="discord_username"> <button class="btn" id="go">Send code</button>
 <p class="m" style="font-size:12px">Make sure you joined our Discord server and allow DMs from server members.</p>`;
 $("#ov").classList.add("on");
 $("#go").onclick=()=>{const u=$("#du").value.trim();if(u.length<2)return toast("Enter your Discord username.");
  const code=String(Math.floor(100000+Math.random()*900000));
  $("#md").innerHTML=`<button class="x" onclick="closeM()">×</button><h2>Check your DMs</h2><p class="m">The bot sent a 6-digit code to <b>${esc(u)}</b>. It expires in 5 minutes.</p>
  <input type="text" id="cd" maxlength="6" inputmode="numeric" placeholder="123456"> <button class="btn" id="vf">Verify</button>
  <p class="m" style="font-size:12px;margin-top:12px">Demo mode: no real bot is connected yet, so the code is <b>${code}</b>.</p>`;
  $("#vf").onclick=()=>{if($("#cd").value.trim()!==code)return toast("Wrong code.");
   S.u=u;S.pts=S.pts||120;save();closeM();head();render();toast("Verified – welcome, "+u+"!")}}}

head();render();
</script>
</body></html>
