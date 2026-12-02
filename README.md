<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>AgroData · Prototipo</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#f6f4ec;--surf:#fff;--ink:#1c2a1e;--mut:#5d6b5f;--line:#e0dccd;--g:#2f7d4a;--g2:#e3f1e6;--amb:#b7791f;--amb2:#fbf0d9;--red:#b3402f;--red2:#fbe3de;--blu:#2a6f9e;--blu2:#e1eff8;--hero:#17391f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#111a13;--surf:#1a261c;--ink:#e8f0e6;--mut:#a3b3a5;--line:#2c3b2f;--g:#6fcf8c;--g2:#1f3a26;--amb:#e8b44f;--amb2:#3a2f14;--red:#f08a78;--red2:#40201b;--blu:#7cc0ee;--blu2:#173041;--hero:#0c1f11}}
:root[data-theme="dark"]{--bg:#111a13;--surf:#1a261c;--ink:#e8f0e6;--mut:#a3b3a5;--line:#2c3b2f;--g:#6fcf8c;--g2:#1f3a26;--amb:#e8b44f;--amb2:#3a2f14;--red:#f08a78;--red2:#40201b;--blu:#7cc0ee;--blu2:#173041;--hero:#0c1f11}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 Inter,system-ui,-apple-system,sans-serif}
h1,h2,h3{font-family:Fraunces,Georgia,serif;line-height:1.15;margin:0}
.hid{display:none!important}
.top{background:var(--hero);color:#f2f7ee;position:sticky;top:0;z-index:5}
.top .w{display:flex;align-items:center;gap:12px;height:54px}
.top b{font-family:Fraunces,Georgia,serif;font-size:20px;margin-right:auto}
.top span{font-size:14px;opacity:.85}
.w{max-width:1040px;margin:0 auto;padding:0 18px}
.btn{font:inherit;font-weight:600;background:var(--g);color:#fff;border:0;border-radius:10px;padding:11px 18px;cursor:pointer}
.btn.s{background:transparent;color:inherit;border:1px solid currentColor;padding:6px 12px;font-size:13px}
.btn.l{background:var(--g2);color:var(--g)}
.auth{max-width:420px;margin:40px auto;padding:0 18px}
.auth .hero{text-align:center;margin-bottom:22px}
.auth h1{font-size:40px;color:var(--g)}
.auth p{color:var(--mut);margin:6px 0 0}
.card{background:var(--surf);border:1px solid var(--line);border-radius:16px;padding:20px}
.tabs{display:flex;gap:6px;margin-bottom:16px;background:var(--bg);padding:4px;border-radius:10px}
.tabs button{flex:1;font:inherit;font-weight:600;border:0;background:transparent;color:var(--mut);padding:8px;border-radius:8px;cursor:pointer}
.tabs button.on{background:var(--surf);color:var(--g)}
label{display:block;font-size:12px;font-weight:600;color:var(--mut);text-transform:uppercase;letter-spacing:.05em;margin:12px 0 4px}
input,select{width:100%;font:inherit;padding:10px 12px;border:1px solid var(--line);border-radius:9px;background:var(--bg);color:var(--ink)}
.auth .btn,.setup .btn{width:100%;margin-top:18px}
.err{color:var(--red);font-size:14px;min-height:20px;margin-top:8px}
.note{font-size:12px;color:var(--mut);text-align:center;margin-top:14px}
.setup{max-width:520px;margin:30px auto;padding:0 18px}
.setup h2{font-size:28px;margin-bottom:4px}
.setup p{color:var(--mut);margin:0 0 6px}
.main{padding:20px 0 50px}
.bar{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-bottom:16px}
.bar h2{font-size:26px;margin-right:auto}
.sim{font-size:12px;font-weight:600;background:var(--amb2);color:var(--amb);padding:5px 10px;border-radius:99px}
.cols{display:grid;gap:16px;grid-template-columns:1fr 1fr}
@media(max-width:820px){.cols{grid-template-columns:1fr}}
.card h3{font-size:19px;margin-bottom:12px;display:flex;align-items:center;gap:8px}
.big{font-family:Fraunces,Georgia,serif;font-size:34px}
.big small{font-family:Inter,sans-serif;font-size:14px;color:var(--mut)}
.pg{height:12px;background:var(--bg);border-radius:8px;overflow:hidden;display:flex;margin:12px 0 6px}
.pg i{display:block;height:100%;border-right:2px solid var(--surf)}
.pg i.d{background:var(--g)}.pg i.p{background:var(--g2)}.pg i.c{background:linear-gradient(90deg,var(--g) var(--f),var(--g2) var(--f))}
.st{width:100%;border-collapse:collapse;font-size:14px;margin-top:8px}
.st td,.st th{text-align:left;padding:6px 4px;border-bottom:1px solid var(--line)}
.st th{font-size:11px;text-transform:uppercase;color:var(--mut);letter-spacing:.05em}
.st tr.cur td{background:var(--g2);font-weight:600}
.days{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin-top:10px}
.days div{text-align:center;border:1px solid var(--line);border-radius:10px;padding:8px 2px;font-size:12px;color:var(--mut)}
.days div.w{background:var(--blu2);color:var(--blu);border-color:var(--blu);font-weight:600;max-width:none;padding:8px 2px}
.days b{display:block;font-size:18px}
.sub{font-size:13px;color:var(--mut);margin:0 0 12px}
.m{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.m div{background:var(--bg);border-radius:10px;padding:10px}
.m small{display:block;font-size:11px;text-transform:uppercase;letter-spacing:.05em;color:var(--mut);font-weight:600}
.m b{font-family:Fraunces,Georgia,serif;font-size:24px}
.est{margin-top:12px;padding:10px 12px;border-radius:10px;font-size:14px;border-left:4px solid}
.est.ok{background:var(--g2);border-color:var(--g)}.est.wn{background:var(--amb2);border-color:var(--amb)}.est.bd{background:var(--red2);border-color:var(--red)}
ul.rc{margin:10px 0 0;padding-left:18px;font-size:14px}
ul.rc li{margin-bottom:4px}
.src{font-size:12px;color:var(--mut);margin-top:10px}
.full{grid-column:1/-1}
</style>
</head>
<body>
<div class="top"><div class="w"><b>🌱 AgroData</b><span id="who"></span><button class="btn s hid" id="out">Salir</button></div></div>

<!-- AUTH -->
<div class="auth" id="vAuth">
  <div class="hero"><h1>AgroData</h1><p>Datos que cultivan decisiones</p></div>
  <div class="card">
    <div class="tabs"><button id="tL" class="on">Entrar</button><button id="tR">Registrarse</button></div>
    <div id="fName" class="hid"><label for="nm">Nombre</label><input id="nm" autocomplete="name"></div>
    <label for="em">Correo</label><input id="em" type="email" autocomplete="email">
    <label for="pw">Contraseña</label><input id="pw" type="password" autocomplete="current-password">
    <div class="err" id="err"></div>
    <button class="btn" id="go">Entrar</button>
    <div class="note">Prototipo académico: la cuenta se guarda solo en este navegador.</div>
  </div>
</div>

<!-- SETUP -->
<div class="setup hid" id="vSetup">
  <div class="card">
    <h2>Cuéntanos de tu finca</h2><p>Con esto calculamos el crecimiento, el riego y las recomendaciones.</p>
    <label for="pv">Provincia</label><select id="pv"></select>
    <label for="cp">Cultivo</label><select id="cp"></select>
    <label for="fd">Fecha de siembra</label><input id="fd" type="date">
    <div class="err" id="err2"></div>
    <button class="btn" id="save">Ver mi panel</button>
  </div>
</div>

<!-- DASH -->
<div class="main hid" id="vDash"><div class="w">
  <div class="bar"><h2 id="dT"></h2><span class="sim">Datos simulados</span><button class="btn s" id="ref" style="color:var(--g)">↻ Actualizar</button><button class="btn s" id="edit" style="color:var(--g)">Cambiar finca</button></div>
  <div class="cols">
    <div class="card full" id="cGrow"></div>
    <div class="card" id="cWater"></div>
    <div class="card" id="cRec"></div>
    <div class="card" id="cNasa"></div>
    <div class="card" id="cOn"></div>
  </div>
</div></div>

<script>
const $=i=>document.getElementById(i);
const mem={};
const S={get(k){try{return localStorage.getItem(k)}catch(e){return mem[k]||null}},set(k,v){try{localStorage.setItem(k,v)}catch(e){mem[k]=v}},del(k){try{localStorage.removeItem(k)}catch(e){delete mem[k]}}};
const J=k=>{try{return JSON.parse(S.get(k))}catch(e){return null}};
const PROV=["Azua","Bahoruco","Barahona","Dajabón","Distrito Nacional","Duarte","El Seibo","Elías Piña","Espaillat","Hato Mayor","Hermanas Mirabal","Independencia","La Altagracia","La Romana","La Vega","María Trinidad Sánchez","Monseñor Nouel","Monte Cristi","Monte Plata","Pedernales","Peravia","Puerto Plata","Samaná","San Cristóbal","San José de Ocoa","San Juan","San Pedro de Macorís","Sánchez Ramírez","Santiago","Santiago Rodríguez","Santo Domingo","Valverde"];
// cultivos: ciclo (días), rango óptimo de temperatura, etapas [nombre, día final, riegos/semana, mm por riego]
const CROPS={
"Maíz":{d:110,t:[21,30],s:[["Germinación",10,2,15],["Crecimiento vegetativo",45,2,25],["Floración",70,3,30],["Llenado de grano",100,2,25],["Maduración",110,1,10]]},
"Arroz":{d:120,t:[25,32],s:[["Establecimiento",15,4,20],["Macollamiento",50,5,25],["Espigamiento",85,5,30],["Maduración",120,2,10]]},
"Plátano":{d:300,t:[24,32],s:[["Establecimiento",60,2,20],["Crecimiento",180,3,25],["Floración",240,3,30],["Cosecha",300,2,20]]},
"Yuca":{d:270,t:[23,30],s:[["Brotación",30,2,15],["Desarrollo",150,1,20],["Engrosamiento de raíces",240,1,20],["Maduración",270,1,10]]},
"Habichuela":{d:75,t:[18,28],s:[["Germinación",8,2,12],["Vegetativa",30,2,18],["Floración",50,3,22],["Formación de vainas",75,2,15]]},
"Tomate":{d:110,t:[18,28],s:[["Trasplante",15,3,15],["Vegetativo",40,3,20],["Floración",65,4,25],["Fructificación",110,4,25]]}};
$("pv").innerHTML=PROV.map(p=>`<option${p==="Puerto Plata"?" selected":""}>${p}</option>`).join("");
$("cp").innerHTML=Object.keys(CROPS).map(c=>`<option>${c}</option>`).join("");
$("fd").value=new Date(Date.now()-25*864e5).toISOString().slice(0,10);

let mode="L",user=null,farm=null;
function show(v){["vAuth","vSetup","vDash"].forEach(x=>$(x).classList.toggle("hid",x!==v));$("out").classList.toggle("hid",v==="vAuth");$("who").textContent=v==="vAuth"?"":(user?user.name:"")}
function tab(m){mode=m;$("tL").classList.toggle("on",m==="L");$("tR").classList.toggle("on",m==="R");$("fName").classList.toggle("hid",m==="L");$("go").textContent=m==="L"?"Entrar":"Crear cuenta";$("err").textContent=""}
$("tL").onclick=()=>tab("L");$("tR").onclick=()=>tab("R");
async function hash(s){try{const b=await crypto.subtle.digest("SHA-256",new TextEncoder().encode(s));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,"0")).join("")}catch(e){return btoa(s)}}
$("go").onclick=async()=>{
  const em=$("em").value.trim().toLowerCase(),pw=$("pw").value,nm=$("nm").value.trim(),users=J("ad_users")||{};
  if(!/^\S+@\S+\.\S+$/.test(em))return $("err").textContent="Escribe un correo válido.";
  if(pw.length<6)return $("err").textContent="La contraseña debe tener al menos 6 caracteres.";
  const h=await hash(pw);
  if(mode==="R"){
    if(!nm)return $("err").textContent="Escribe tu nombre.";
    if(users[em])return $("err").textContent="Ese correo ya está registrado. Entra con tu cuenta.";
    users[em]={name:nm,h};S.set("ad_users",JSON.stringify(users));
  }else if(!users[em]||users[em].h!==h)return $("err").textContent="Correo o contraseña incorrectos.";
  user={email:em,name:users[em].name};S.set("ad_session",em);enter();
};
function enter(){farm=J("ad_farm_"+user.email);if(farm){show("vDash");render()}else show("vSetup")}
$("save").onclick=()=>{
  const f={pv:$("pv").value,cp:$("cp").value,fd:$("fd").value};
  if(!f.fd)return $("err2").textContent="Elige la fecha de siembra.";
  if(new Date(f.fd)>new Date(Date.now()+30*864e5))return $("err2").textContent="La fecha de siembra no puede ser tan lejana.";
  farm=f;S.set("ad_farm_"+user.email,JSON.stringify(f));$("err2").textContent="";show("vDash");render();
};
$("edit").onclick=()=>{$("pv").value=farm.pv;$("cp").value=farm.cp;$("fd").value=farm.fd;show("vSetup")};
$("out").onclick=()=>{S.del("ad_session");user=null;$("pw").value="";show("vAuth")};
$("ref").onclick=()=>render(true);

// datos simulados: cambian cada vez que se actualiza
function rnd(seed){let s=seed%2147483647;if(s<=0)s+=2147483646;return()=>(s=s*16807%2147483647)/2147483647}
function hs(t){let h=7;for(const c of t)h=(h*31+c.charCodeAt(0))%100003;return h}
let tick=0;
function env(pv){
  const r=rnd(hs(pv)*7+Math.floor(Date.now()/600000)+tick*13),r0=rnd(hs(pv)),base=27+r0()*5;
  const nasa={t:+(28.2+(r()-.5)*3).toFixed(1),sm:Math.round(25+r()*30),rad:+(4.8+r()*1.8).toFixed(1),pr:+(r()*5).toFixed(1)};
  const on={t:+(base+(r()-.5)*2.5).toFixed(1),hu:Math.round(58+r0()*25+(r()-.5)*8),vi:Math.round(6+r()*18),pl:Math.round(r()*95)};
  on.c=on.pl>70?"Lluvioso":on.pl>40?"Nublado con chubascos":on.t>31?"Soleado y caluroso":"Parcialmente nublado";
  return{nasa,on};
}
const fmt=d=>d.toLocaleDateString("es-DO",{day:"numeric",month:"short"});
function render(refresh){
  if(refresh)tick++;
  const c=CROPS[farm.cp],pl=new Date(farm.fd+"T12:00:00"),day=Math.floor((Date.now()-pl)/864e5);
  const e=env(farm.pv),now=new Date();
  const ei=c.s.findIndex(s=>day<s[1]),idx=ei<0?c.s.length-1:ei,done=day>=c.d,cur=c.s[idx];
  const harvest=new Date(pl.getTime()+c.d*864e5),left=Math.max(0,c.d-day);
  $("dT").textContent=`${farm.cp} · ${farm.pv}`;
  // crecimiento
  let prev=0,rows="",bar="";
  c.s.forEach((s,i)=>{
    const w=(s[1]-prev)/c.d*100,cls=i<idx||done?"d":i>idx?"p":"c",f=Math.min(100,Math.max(0,(day-prev)/(s[1]-prev)*100));
    bar+=`<i class="${cls}" style="width:${w}%;--f:${f}%"></i>`;
    rows+=`<tr class="${i===idx&&!done?"cur":""}"><td>${s[0]}</td><td>${fmt(new Date(pl.getTime()+prev*864e5))} – ${fmt(new Date(pl.getTime()+s[1]*864e5))}</td><td>${s[2]}× / sem</td><td>${s[3]} mm</td></tr>`;prev=s[1];
  });
  const pct=Math.min(100,Math.max(0,Math.round(day/c.d*100)));
  $("cGrow").innerHTML=`<h3>🌽 Crecimiento estimado de tu ${farm.cp.toLowerCase()}</h3>
  <div class="big">${day<0?"Aún no sembrado":done?"Lista para cosechar":"Día "+day}<small> ${done?"":"de "+c.d+" · "+pct+" % del ciclo"}</small></div>
  <div class="pg">${bar}</div>
  <p class="sub">Siembra: ${fmt(pl)} · Cosecha estimada: <b>${fmt(harvest)}</b> ${done?"":"(faltan "+left+" días)"} · Etapa actual: <b>${day<0?"—":cur[0]}</b>. Estimado con clima aceptable (${c.t[0]}–${c.t[1]} °C).</p>
  <table class="st"><tr><th>Etapa</th><th>Fechas</th><th>Riego</th><th>Por riego</th></tr>${rows}</table>`;
  // riego
  const n=done||day<0?0:cur[2],lluvia=e.on.pl>60,wd=new Set();for(let k=0;k<n;k++)wd.add(Math.floor(k*7/n));
  const dn=["Dom","Lun","Mar","Mié","Jue","Vie","Sáb"];let dh="";
  for(let k=0;k<7;k++){const d=new Date(now.getTime()+k*864e5),w=wd.has(k)&&!(k===0&&lluvia);dh+=`<div class="${w?"w":""}">${dn[d.getDay()]}<b>${d.getDate()}</b>${w?"💧 "+cur[3]+" mm":"—"}</div>`}
  $("cWater").innerHTML=`<h3>💧 Plan de riego</h3><div class="big">${n}<small> riegos por semana · ${n?cur[3]:0} mm cada uno</small></div><p class="sub">Para la etapa «${day<0?"previa a siembra":cur[0]}». Próximos 7 días:</p><div class="days">${dh}</div>${lluvia&&n?`<div class="est wn">Hoy hay ${e.on.pl} % de probabilidad de lluvia: se omite el riego de hoy.</div>`:""}`;
  // NASA
  const [tmn,tmx]=c.t,tN=e.nasa.t;
  const nEst=tN<tmn?["bd",`Más fría de lo ideal para ${farm.cp.toLowerCase()} (${tmn}–${tmx} °C): el crecimiento puede ser lento.`]:tN>tmx?["bd",`Más caliente de lo ideal (${tmn}–${tmx} °C): riesgo de estrés térmico.`]:["ok",`Temperatura dentro del rango óptimo (${tmn}–${tmx} °C) para ${farm.cp.toLowerCase()}.`];
  const smE=e.nasa.sm<35?"El suelo está seco a nivel regional.":e.nasa.sm>50?"El suelo está muy húmedo a nivel regional.":"Humedad de suelo regional adecuada.";
  $("cNasa").innerHTML=`<h3>🛰️ NASA · República Dominicana</h3><p class="sub">Satélites y modelos NASA POWER · estimación nacional</p>
  <div class="m"><div><small>Temperatura</small><b>${tN} °C</b></div><div><small>Humedad del suelo</small><b>${e.nasa.sm} %</b></div><div><small>Radiación solar</small><b>${e.nasa.rad}</b> kWh/m²</div><div><small>Precipitación</small><b>${e.nasa.pr}</b> mm/día</div></div>
  <div class="est ${nEst[0]}"><b>Estimación:</b> ${nEst[1]} ${smE}</div>
  <div class="src">Actualizado ${now.toLocaleTimeString("es-DO",{hour:"2-digit",minute:"2-digit"})}</div>`;
  // ONAMET
  const tO=e.on.t,oEst=tO>tmx?["bd",`${tO} °C en ${farm.pv}: calor por encima del rango de ${farm.cp.toLowerCase()}.`]:tO<tmn?["wn",`${tO} °C en ${farm.pv}: algo fría para el cultivo.`]:["ok",`${tO} °C en ${farm.pv}: condiciones aceptables para el cultivo.`];
  $("cOn").innerHTML=`<h3>🌦️ Meteorología Nacional · ${farm.pv}</h3><p class="sub">Pronóstico de ONAMET para tu provincia</p>
  <div class="m"><div><small>Clima</small><b style="font-size:17px">${e.on.c}</b></div><div><small>Temperatura</small><b>${tO} °C</b></div><div><small>Humedad</small><b>${e.on.hu} %</b></div><div><small>Viento</small><b>${e.on.vi}</b> km/h</div></div>
  <div class="est ${oEst[0]}"><b>Estimación:</b> ${oEst[1]} Probabilidad de lluvia: ${e.on.pl} %.</div>
  <div class="src">Actualizado ${now.toLocaleTimeString("es-DO",{hour:"2-digit",minute:"2-digit"})}</div>`;
  // recomendaciones
  const R=[];
  if(day<0)R.push("Todavía no sembraste: revisa que el suelo esté preparado antes de la fecha elegida.");
  if(done)R.push("El ciclo estimado terminó: revisa el punto de cosecha en campo.");
  if(!done&&day>=0){
    if(e.nasa.sm<35&&e.on.pl<40)R.push(`NASA indica suelo seco y ONAMET poca lluvia: no atrases el riego de ${cur[3]} mm.`);
    if(e.nasa.sm>50||e.on.pl>70)R.push("Hay mucha humedad o lluvia: omite un riego y revisa que el drenaje funcione.");
    if(tN>tmx||tO>tmx)R.push("Calor alto: riega temprano en la mañana o al atardecer para evitar pérdidas por evaporación.");
    if(tN<tmn||tO<tmn)R.push("Temperatura baja: evita fertilizar fuerte ahora, la planta absorbe poco.");
    if(e.on.vi>20)R.push(`Viento de ${e.on.vi} km/h: evita fumigar hoy y protege las plantas jóvenes.`);
    if(e.nasa.rad>6)R.push("Radiación solar alta: vigila el estrés hídrico al mediodía.");
    if(/Flor/.test(cur[0]))R.push("Estás en floración, la etapa más sensible: no dejes que el suelo se seque.");
  }
  if(!R.length)R.push("Condiciones favorables: sigue tu plan de riego sin cambios.");
  $("cRec").innerHTML=`<h3>✅ Recomendaciones de hoy</h3><p class="sub">Combinan NASA, ONAMET y la etapa de tu cultivo.</p><ul class="rc">${R.map(r=>`<li>${r}</li>`).join("")}</ul><div class="src">Apoyan tu criterio técnico; no lo reemplazan. En la versión final, los datos vendrán de las APIs de NASA y ONAMET y de sensores en campo.</div>`;
}
// sesión
const se=S.get("ad_session"),us=J("ad_users");
if(se&&us&&us[se]){user={email:se,name:us[se].name};enter()}else show("vAuth");
</script>
</body>
</html>
