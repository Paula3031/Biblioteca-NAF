# Biblioteca-NAF
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Mi biblioteca</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Public+Sans:wght@400;600;700&family=Zilla+Slab:wght@600;700&display=swap">
<style>
/* VOICE everyday tool, calm
   IDEA the date-due slip and its ink stamp inside a cloth-bound library book
   PICTURE the loan list itself, each return date a large stamp
   COLOUR white paper, burgundy bookcloth, stamp blue, yellow card for what needs attention
   TYPE Zilla Slab + Public Sans
   LAYOUT cloth band with title, tabs and figures; list below; phone stacks */
:root{color-scheme:light dark;--bg:light-dark(#fff,#1a1014);--ink:light-dark(#24121a,#f6eaee);--soft:light-dark(#6a525c,#c3a9b3);--line:light-dark(#e4d6dc,#47303a);--tint:light-dark(#faf3f6,#281920);--cloth:light-dark(#7a1431,#5a0f25);--stamp:light-dark(#2d3bb0,#a9b4ff);--late:light-dark(#b3131f,#ff9a94);--card:light-dark(#ffe28a,#5a4510)}
:root[data-theme=light]{color-scheme:light}
:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Public Sans",system-ui,sans-serif;overflow-x:clip}
h1,h2,h3{font-family:"Zilla Slab",Georgia,serif;line-height:1.1;margin:0}
p{margin:0}
[hidden]{display:none!important}
.w{max-width:1120px;margin:auto;padding-inline:max(16px,3vw)}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:3px solid var(--stamp);outline-offset:2px}
.b{min-height:44px;padding:8px 16px;border:1px solid var(--line);border-radius:6px;background:var(--bg);font-weight:600;text-decoration:none;display:inline-flex;align-items:center;justify-content:center;color:var(--ink)}
.b:hover{background:var(--tint)}
.b:disabled{opacity:.55;cursor:default}
.b.p{background:var(--cloth);border-color:var(--cloth);color:#fff}
.b.p:hover{filter:brightness(1.15)}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
header{background:var(--cloth);color:#fff;padding-top:28px}
header :focus-visible{outline-color:#ffe28a}
.top{display:flex;flex-wrap:wrap;gap:16px;align-items:center;justify-content:space-between}
h1{font-size:40px}
.acts{display:flex;gap:10px;flex-wrap:wrap}
header .b{background:transparent;color:#fff;border-color:#ffffff88}
header .b:hover{background:#ffffff22}
header .b.y{background:#ffe28a;border-color:#ffe28a;color:#24121a}
.figs{display:flex;flex-wrap:wrap;gap:6px 32px;margin:20px 0}
.figs b{font:700 26px "Zilla Slab",serif;margin-right:6px}
.tabs{display:flex;gap:4px}
.tabs button{border:0;background:transparent;color:#fff;font-weight:600;min-height:48px;padding:0 20px;border-radius:8px 8px 0 0}
.tabs [aria-selected=true]{background:var(--bg);color:var(--ink)}
</style>
<header><div class="w">
  <div class="top"><h1>Mi biblioteca</h1>
    <div class="acts"><button class="b y" data-a="prestar">Prestar un libro</button><button class="b" data-a="nuevo">Agregar libro</button></div></div>
  <div class="figs" id="figs"></div>
  <div class="tabs" role="tablist" aria-label="Secciones">
    <button role="tab" id="t-prestamos" data-tab="prestamos" aria-controls="lista" aria-selected="true">Préstamos</button>
    <button role="tab" id="t-inventario" data-tab="inventario" aria-controls="lista" aria-selected="false">Inventario</button></div>
</div></header>
<style>
main{padding-block:20px 80px}
.note{background:var(--card);border-radius:6px;padding:10px 14px;margin-bottom:16px;display:flex;flex-wrap:wrap;gap:8px 16px;align-items:center;justify-content:space-between}
.bar{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:8px}
.bar input{flex:1 1 240px}
.bar select{flex:0 1 190px}
input,select,textarea{width:100%;min-height:44px;padding:8px 12px;border:1px solid color-mix(in srgb,var(--soft) 65%,var(--bg));border-radius:6px;background:var(--bg);font-size:16px}
.loan{display:grid;grid-template-columns:104px minmax(0,1fr) auto;gap:20px;align-items:center;padding:16px 0;border-bottom:1px solid var(--line)}
.sello{border:3px double var(--stamp);color:var(--stamp);border-radius:6px;text-align:center;padding:6px 4px;font-family:"Zilla Slab",serif;font-weight:700;line-height:1.1}
.sello b{display:block;font-size:32px}
.sello span{font-size:14px}
.late .sello{color:var(--late);border-color:var(--late)}
.back .sello{color:var(--soft);border-color:var(--line)}
.loan h3,.book h3{font-size:21px}
.s{color:var(--soft);font-size:15px;overflow-wrap:anywhere}
.st{font-weight:700;color:var(--stamp)}
.late .st,.bad{color:var(--late);font-weight:700}
.back .st{color:var(--soft)}
.ra{display:flex;gap:8px;flex-wrap:wrap;justify-content:flex-end;max-width:280px}
.ra .b{padding:8px 12px;font-size:15px}
.book{display:grid;grid-template-columns:minmax(0,2.2fr) minmax(0,1.2fr) minmax(0,1.3fr) auto;gap:8px 20px;align-items:center;padding:14px 0;border-bottom:1px solid var(--line)}
.lk{border:0;background:none;padding:0;font:inherit;text-align:left;text-decoration:underline;text-decoration-color:var(--line);text-underline-offset:4px}
.empty{padding:48px 16px;text-align:center;background:var(--tint);border-radius:8px;margin-top:12px}
.empty h2{font-size:26px;margin-bottom:8px}
.empty .b{margin:16px 4px 0}
.foot{display:flex;flex-wrap:wrap;gap:10px;margin-top:20px}
@media(max-width:700px){
.loan{grid-template-columns:84px minmax(0,1fr);gap:14px}
.ra{grid-column:1/-1;justify-content:flex-start;max-width:none}
.book{grid-template-columns:minmax(0,1fr) auto}
.book>:first-child{grid-column:1/-1}
.book>:last-child{grid-column:1/-1;justify-self:start}
h1{font-size:34px}
.acts,.acts .b{flex:1 1 auto}
}
</style>
<main class="w">
  <div class="note" id="aviso" role="status" hidden></div>
  <div class="note" id="ejemplos" hidden><span>Los registros marcados “ejemplo” son de muestra.</span><button class="b" data-a="borrarEj">Borrar ejemplos</button></div>
  <div class="bar">
    <input id="q" type="search" aria-label="Buscar" placeholder="Buscar">
    <select id="f" aria-label="Filtrar"></select>
  </div>
  <div id="lista" role="tabpanel"><p class="empty">Cargando…</p></div>
  <div class="foot" id="foot" hidden><button class="b" data-a="importar">Pegar lista desde Excel</button><button class="b" data-a="copiar">Copiar inventario para Excel</button></div>
</main>
<style>
dialog{width:min(620px,calc(100vw - 24px));max-height:calc(100dvh - 24px);border:0;border-radius:10px;padding:0;background:var(--bg);color:var(--ink);overflow:auto}
dialog::backdrop{background:#1a0610aa}
dialog form,.ficha{padding:22px}
dialog h2{font-size:28px;margin-bottom:16px}
.g{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.g label,.full{display:block;font-weight:600;font-size:15px}
.g label>*{margin-top:4px;font-weight:400}
.full{grid-column:1/-1}
.end{display:flex;flex-wrap:wrap;gap:10px;justify-content:flex-end;margin-top:20px}
.end .l{margin-right:auto;color:var(--late)}
.err{color:var(--late);font-weight:600;margin-top:12px}
.pick{display:grid;gap:4px;margin-top:6px}
.pick button{text-align:left;min-height:44px;padding:8px 12px;border:1px solid var(--line);border-radius:6px;background:var(--bg);font-weight:400}
.pick button[aria-pressed=true]{background:var(--card);border-color:transparent;font-weight:600}
.due{background:var(--tint);border-radius:6px;padding:12px 14px}
.due b{color:var(--stamp);font:700 22px "Zilla Slab",serif;display:block}
dl{display:grid;grid-template-columns:max-content minmax(0,1fr);gap:8px 20px;margin:0 0 20px}
dt{color:var(--soft)}
dd{margin:0;overflow-wrap:anywhere}
.ficha li{margin-bottom:6px}
#toast{position:fixed;left:50%;bottom:20px;transform:translateX(-50%);background:var(--ink);color:var(--bg);border-radius:8px;padding:10px 16px;display:flex;gap:16px;align-items:center;max-width:calc(100vw - 24px);width:max-content}
#toast button{background:none;border:0;text-decoration:underline;font-weight:700;min-height:36px}
@media(max-width:460px){.g{grid-template-columns:minmax(0,1fr)}}
</style>
<dialog id="dlg" aria-label="Formulario"></dialog>
<div id="toast" role="status" hidden></div>
<style>
#entrar{position:fixed;inset:0;background:var(--cloth);display:grid;place-items:center;padding:16px;z-index:9}
#entrar form{background:var(--bg);padding:24px;border-radius:10px;width:min(380px,100%);display:grid;gap:12px}
#entrar h2{font-size:30px}
</style>
<div id="entrar"><form><h2>Mi biblioteca</h2><label for="clave">Clave</label><input id="clave" type="password" autocomplete="current-password"><p class="err" id="clave-e" role="alert" style="margin:0" hidden></p><button class="b p" type="submit">Entrar</button></form></div>
<script>
{
const oyentes={};let datos=null,clave='',turno=0,ultimo=0;
const pedir=(op,k,id,d)=>new Promise((ok,mal)=>{const t=++turno;google.script.run.withSuccessHandler(r=>{if(!r||r.error)return mal({mensaje:r?r.error:'Sin respuesta. Intenta de nuevo.',clave:r&&r.clave});if(t>ultimo){ultimo=t;datos=r;avisar()}ok()}).withFailureHandler(()=>mal({})).api(clave,op,k||'',id||'',d||null)});
const foto=k=>({docs:datos[k].map(o=>{const {id,_fila,...r}=o;return{id,data:()=>r}}),size:datos[k].length,metadata:{fromCache:false}});
const avisar=()=>Object.keys(oyentes).forEach(k=>oyentes[k](foto(k)));
const db={collection:k=>({
  add:o=>pedir('agregar',k,'',[o]),
  addMany:l=>pedir('agregar',k,'',l),
  doc:id=>({set:o=>pedir('poner',k,id,o),update:o=>pedir('cambiar',k,id,o),delete:()=>pedir('borrar',k,id)}),
  onSnapshot:f=>{oyentes[k]=f;f(foto(k))}})};
let abierto;const entrada=new Promise(r=>abierto=r);
window.claude={use:n=>n==='db'?entrada.then(()=>db):Promise.resolve(null)};
const caja=document.getElementById('entrar'),campo=document.getElementById('clave'),er=document.getElementById('clave-e'),bot=caja.querySelector('button');
const entrar=async()=>{clave=campo.value;if(!clave)return;bot.disabled=true;bot.textContent='Entrando…';er.hidden=true;
  try{await pedir('leer');try{localStorage.setItem('biblioteca-clave',clave)}catch{}caja.hidden=true;caja.style.display='none';abierto();setInterval(()=>{if(!document.hidden)pedir('leer').catch(()=>{})},60000)}
  catch(e){er.textContent=e.mensaje||'No hay conexión. Intenta de nuevo.';er.hidden=false;if(e.clave)try{localStorage.removeItem('biblioteca-clave')}catch{}}
  bot.disabled=false;bot.textContent='Entrar'};
caja.querySelector('form').addEventListener('submit',e=>{e.preventDefault();entrar()});
try{campo.value=localStorage.getItem('biblioteca-clave')||''}catch{}
if(campo.value)entrar();else campo.focus();
}
</script>
<script>
{
const $=id=>document.getElementById(id);
const esc=v=>String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const norm=v=>String(v??'').normalize('NFD').replace(/[̀-ͯ]/g,'').toLowerCase();
const ESTADOS=['Nuevo','Bueno','Regular','Dañado','Perdido'];
const MES=['ene','feb','mar','abr','may','jun','jul','ago','sep','oct','nov','dic'];
// ---------- fechas y días hábiles de Colombia
const iso=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const fecha=s=>{const [y,m,d]=String(s).split('-').map(Number);return new Date(y,m-1,d)};
const okF=s=>/^\d{4}-\d\d-\d\d$/.test(s||'');
const mas=(d,n)=>new Date(d.getFullYear(),d.getMonth(),d.getDate()+n);
const hoy=()=>iso(new Date());
const cacheF={};
const festivos=y=>{
  if(cacheF[y])return cacheF[y];
  const a=y%19,b=Math.floor(y/100),c=y%100,d=Math.floor(b/4),e=b%4,g=Math.floor((8*b+13)/25),h=(19*a+b-d-g+15)%30,i=Math.floor(c/4),k=c%4,l=(32+2*e+2*i-h-k)%7,m=Math.floor((a+11*h+22*l)/451);
  const pascua=new Date(y,Math.floor((h+l-7*m+114)/31)-1,(h+l-7*m+114)%31+1);
  const lunes=d=>mas(d,(8-d.getDay())%7);
  return cacheF[y]=new Set([
    ...[[1,1],[5,1],[7,20],[8,7],[12,8],[12,25]].map(([m,d])=>iso(new Date(y,m-1,d))),
    ...[[1,6],[3,19],[6,29],[8,15],[10,12],[11,1],[11,11]].map(([m,d])=>iso(lunes(new Date(y,m-1,d)))),
    ...[-3,-2,43,64,71].map(n=>iso(mas(pascua,n)))]);
};
const habil=d=>d.getDay()%6!==0&&!festivos(d.getFullYear()).has(iso(d));
const sumar=(s,n)=>{let d=fecha(s);while(n>0){d=mas(d,1);if(habil(d))n--}return iso(d)};
const entre=(a,b)=>{let d=fecha(a),n=0;const z=fecha(b);while(d<z&&n<3000){d=mas(d,1);if(habil(d))n++}return n};
const larga=s=>okF(s)?fecha(s).toLocaleDateString('es-CO',{weekday:'long',day:'numeric',month:'long',year:'numeric'}):'';
const corta=s=>okF(s)?fecha(s).getDate()+' '+MES[fecha(s).getMonth()]+' '+fecha(s).getFullYear():'';
const pl=(n,a,b)=>n+' '+(n===1?a:b);
// ---------- datos
let db=null,libros=[],prest=[],tab='prestamos',max=100,listo={},puede=true;
const filtros={prestamos:'activos',inventario:'todos'};
const OPC={prestamos:[['activos','Sin devolver'],['vencidos','Vencidos'],['devueltos','Devueltos'],['todos','Todos']],inventario:[['todos','Todos los libros'],['disponibles','Disponibles'],['prestados','Prestados'],['revisar','Dañados o perdidos']]};
const activos=id=>prest.filter(p=>p.libroId===id&&!p.devuelto);
const libres=b=>b.estado==='Perdido'?0:Math.max(0,(+b.ejemplares||1)-activos(b.id).length);
const vencido=p=>!p.devuelto&&p.limite<hoy();
const sinId=o=>{const {id,...r}=o;return r};
const libro=id=>libros.find(b=>b.id===id);
const nuevoCod=(n=0)=>'L-'+String(libros.reduce((m,b)=>Math.max(m,+(/^L-(\d+)$/.exec(b.codigo||'')||[])[1]||0),0)+1+n).padStart(3,'0');
const ej=o=>o.ejemplo?' (ejemplo)':'';
const wa=p=>{let n=String(p.celular||'').replace(/\D/g,'');if(n.length===10&&n[0]==='3')n='57'+n;if(n.length<10)return'';
  const t=`Hola, ${p.persona}. Te recuerdo que el libro “${p.titulo}” ${vencido(p)?'debía devolverse':'se debe devolver'} el ${larga(p.limite)}. ¡Gracias!`;
  return 'https://wa.me/'+n+'?text='+encodeURIComponent(t)};
const situacion=p=>{
  if(p.devuelto)return 'Devuelto el '+corta(p.devuelto);
  if(p.limite===hoy())return 'Se devuelve hoy';
  if(vencido(p)){const n=entre(p.limite,hoy());return n?'Vencido hace '+pl(n,'día hábil','días hábiles'):'Vencido'}
  const n=entre(hoy(),p.limite);return n?(n===1?'Falta ':'Faltan ')+pl(n,'día hábil','días hábiles'):'Vence pronto'};
// ---------- vista
const filaP=p=>{const d=okF(p.limite)?fecha(p.limite):null,w=p.devuelto?'':wa(p);
  return `<article class="loan ${p.devuelto?'back':vencido(p)?'late':''}"><div class="sello" aria-label="Devolver el ${esc(larga(p.limite))}"><b>${d?d.getDate():'–'}</b><span>${d?MES[d.getMonth()]+' '+d.getFullYear():''}</span></div>
  <div><h3>${esc(p.titulo)}</h3><p><strong>${esc(p.persona)}</strong>${ej(p)}, cel. ${esc(p.celular)}</p><p class="s"><span class="st">${esc(situacion(p))}</span>. Prestado el ${esc(corta(p.desde))}.${p.nota?' '+esc(p.nota):''}</p></div>
  <div class="ra">${p.devuelto?'':`<button class="b p" data-a="devolver" data-id="${esc(p.id)}">Devuelto</button><button class="b" data-a="renovar" data-id="${esc(p.id)}">Renovar</button>`}${w?`<a class="b" href="${esc(w)}" target="_blank" rel="noopener">WhatsApp</a>`:''}<button class="b" data-a="editarP" data-id="${esc(p.id)}">Editar</button></div></article>`};
const filaB=b=>{const n=libres(b),a=activos(b.id),t=+b.ejemplares||1;
  return `<article class="book"><div><h3><button class="lk" data-a="ficha" data-id="${esc(b.id)}">${esc(b.titulo)}</button></h3><p class="s">${esc(b.autor||'Sin autor')}${ej(b)}</p></div>
  <div><p class="${b.estado==='Dañado'||b.estado==='Perdido'?'bad':''}">${esc(b.estado||'Bueno')}</p><p class="s">${esc([b.codigo,b.ubicacion].filter(Boolean).join(', '))}</p></div>
  <div><p><strong>${b.estado==='Perdido'?'No disponible':n?(t>1?`${n} de ${t} disponibles`:'Disponible'):'Prestado'}</strong></p>${a.length?`<p class="s">Lo tiene ${esc(a.map(p=>p.persona).join(', '))}</p>`:''}</div>
  <button class="b" data-a="prestar" data-id="${esc(b.id)}" ${n?'':'disabled'}>Prestar</button></article>`};
const pintar=()=>{
  if(!listo.libros||!listo.prestamos)return;
  const act=prest.filter(p=>!p.devuelto),ven=act.filter(vencido).length,ej2=libros.reduce((s,b)=>s+(+b.ejemplares||1),0);
  $('figs').innerHTML=[[libros.length,libros.length===1?'título':'títulos'],[ej2,ej2===1?'ejemplar':'ejemplares'],[act.length,act.length===1?'préstamo activo':'préstamos activos'],[ven,ven===1?'vencido':'vencidos']].map(([n,t])=>`<span><b>${n}</b>${t}</span>`).join('');
  $('ejemplos').hidden=!puede||![...libros,...prest].some(o=>o.ejemplo);
  $('foot').hidden=tab!=='inventario';
  const q=norm($('q').value).split(/\s+/).filter(Boolean),f=filtros[tab],pasa=t=>{const n=norm(t);return q.every(x=>n.includes(x))};
  let L;
  if(tab==='prestamos'){
    L=prest.filter(p=>(f==='todos'||(f==='activos'&&!p.devuelto)||(f==='vencidos'&&vencido(p))||(f==='devueltos'&&p.devuelto))&&pasa([p.titulo,p.persona,p.celular,p.nota].join(' ')));
    L.sort((a,b)=>(!!a.devuelto-!!b.devuelto)||(a.devuelto?String(b.devuelto).localeCompare(a.devuelto):String(a.limite).localeCompare(b.limite)));
  }else{
    L=libros.filter(b=>(f==='todos'||(f==='disponibles'&&libres(b))||(f==='prestados'&&activos(b.id).length)||(f==='revisar'&&['Dañado','Perdido'].includes(b.estado)))&&pasa([b.titulo,b.autor,b.codigo,b.categoria,b.editorial,b.ubicacion].join(' ')));
    L.sort((a,b)=>String(a.titulo).localeCompare(String(b.titulo),'es'));
  }
  if(L.length)$('lista').innerHTML=L.slice(0,max).map(tab==='prestamos'?filaP:filaB).join('')+(L.length>max?`<p class="foot"><button class="b" data-a="mas">Mostrar más (${L.length-max})</button></p>`:'');
  else if(!libros.length)$('lista').innerHTML='<div class="empty"><h2>Aún no hay libros</h2><p>Agrega el primero o pega la lista que ya tengas en Excel.</p><button class="b p" data-a="nuevo">Agregar libro</button><button class="b" data-a="importar">Pegar desde Excel</button></div>';
  else $('lista').innerHTML=`<div class="empty"><h2>${q.length?'Sin resultados':tab==='prestamos'?'No hay préstamos aquí':'No hay libros aquí'}</h2><p>${q.length?'Prueba con otra palabra o cambia el filtro.':'Cambia el filtro para ver otros registros.'}</p></div>`;
};
const irA=t=>{tab=t;max=100;document.querySelectorAll('[data-tab]').forEach(b=>b.setAttribute('aria-selected',b.dataset.tab===t));
  $('f').innerHTML=OPC[t].map(([v,n])=>`<option value="${v}">${n}</option>`).join('');$('f').value=filtros[t];
  $('q').value='';$('q').placeholder=t==='prestamos'?'Buscar por persona, celular o libro':'Buscar por título, autor, código o categoría';$('lista').setAttribute('aria-labelledby','t-'+t);pintar()};
let tt;
const aviso=(m,undo)=>{clearTimeout(tt);const t=$('toast');t.textContent=m;if(undo){const b=document.createElement('button');b.textContent='Deshacer';b.onclick=()=>{t.hidden=true;guardar(undo)};t.append(b)}t.hidden=false;tt=setTimeout(()=>t.hidden=true,undo?9000:4000)};
const falla=e=>e?.mensaje?e.mensaje:e?.code==='quota_exceeded'?'La base de datos está llena. Borra registros antiguos e intenta de nuevo.':e?.code==='invalid_argument'?'No se pudo guardar. Es posible que no tengas permiso para editar.':'No se pudo guardar. Revisa la conexión e intenta de nuevo.';
const guardar=async fn=>{if(!db){aviso('Todavía no hay conexión con los datos.');return false}try{await fn();return true}catch(e){const er=$('dlg').open&&$('dlg').querySelector('.err');if(er){er.textContent=falla(e);er.hidden=false}else aviso(falla(e));return false}};
const col=n=>db.collection(n);
// ---------- formularios
const D=$('dlg');
const abrir=h=>{D.innerHTML=h;if(!D.open)D.showModal();D.scrollTop=0};
const cerrar=()=>D.close();
const val=id=>$(id).value.trim();
const enviar=fn=>{D.querySelector('form').onsubmit=async e=>{e.preventDefault();const b=D.querySelector('[type=submit]');if(b.disabled)return;b.disabled=true;try{await fn()}finally{b.disabled=false}}};
const error=m=>{const e=D.querySelector('.err');e.textContent=m;e.hidden=false};
const pie=(ok,borrar)=>`<p class="err" role="alert" hidden></p><div class="end">${borrar?`<button type="button" class="b l" id="x-borrar">${borrar}</button>`:''}<button type="button" class="b" data-a="cerrar">Cancelar</button><button type="submit" class="b p">${ok}</button></div>`;
const campo=(id,t,v,at='')=>`<label>${t}<input id="${id}" value="${esc(v)}" ${at}></label>`;
const selE=(id,v)=>`<select id="${id}">${ESTADOS.map(e=>`<option ${e===v?'selected':''}>${e}</option>`).join('')}</select>`;
const dosPasos=(fn)=>{const b=$('x-borrar');if(b)b.onclick=async()=>{if(!b.dataset.ok){b.dataset.ok=1;b.textContent='Sí, borrar';return}b.disabled=true;await fn();b.disabled=false}};

const formLibro=b=>{const n=!b;b=b||{estado:'Bueno',ejemplares:1,codigo:nuevoCod()};
  abrir(`<form novalidate><h2>${n?'Agregar libro':'Editar libro'}</h2><div class="g"><div class="full">${campo('l-tit','Título *',b.titulo)}</div>${campo('l-aut','Autor',b.autor)}${campo('l-cod','Código',b.codigo)}<label>Estado${selE('l-est',b.estado)}</label>${campo('l-ej','Ejemplares',b.ejemplares||1,'type="number" min="1" inputmode="numeric"')}${campo('l-cat','Categoría',b.categoria)}${campo('l-ubi','Ubicación',b.ubicacion,'placeholder="Estante 2"')}${campo('l-edi','Editorial',b.editorial)}${campo('l-ano','Año',b.anio,'inputmode="numeric"')}<label class="full">Notas<textarea id="l-not" rows="2">${esc(b.notas)}</textarea></label></div>${pie('Guardar',n?'':'Borrar libro')}</form>`);
  $('l-tit').focus();
  enviar(async()=>{const o={titulo:val('l-tit'),autor:val('l-aut'),codigo:val('l-cod'),estado:val('l-est'),ejemplares:Math.floor(+val('l-ej')),categoria:val('l-cat'),ubicacion:val('l-ubi'),editorial:val('l-edi'),anio:val('l-ano'),notas:val('l-not')};
    if(!o.titulo)return error('Escribe el título del libro.');
    if(!(o.ejemplares>=1))return error('Debe haber al menos un ejemplar.');
    const pr=n?0:activos(b.id).length;if(o.ejemplares<pr)return error('Hay '+pr+' ejemplares prestados; no puedes registrar menos.');
    const dup=o.codigo&&libros.find(x=>x.id!==b.id&&norm(x.codigo)===norm(o.codigo));if(dup)return error('El código ya lo tiene “'+dup.titulo+'”.');
    if(await guardar(()=>n?col('libros').add(o):col('libros').doc(b.id).set(o))){cerrar();if(n)irA('inventario');aviso('Libro guardado')}});
  dosPasos(async()=>{if(activos(b.id).length)return error('Este libro está prestado. Registra primero la devolución.');
    if(await guardar(()=>col('libros').doc(b.id).delete())){cerrar();aviso('Libro borrado',()=>col('libros').doc(b.id).set(sinId(b)))}});
};
const ficha=b=>{const h=prest.filter(p=>p.libroId===b.id).sort((x,y)=>String(y.desde).localeCompare(x.desde));
  abrir(`<div class="ficha"><h2>${esc(b.titulo)}</h2><dl>${[['Autor',b.autor],['Estado',b.estado],['Disponibles',libres(b)+' de '+(b.ejemplares||1)],['Código',b.codigo],['Ubicación',b.ubicacion],['Categoría',b.categoria],['Editorial',b.editorial],['Año',b.anio],['Notas',b.notas]].filter(r=>r[1]).map(([k,v])=>`<dt>${k}</dt><dd>${esc(v)}</dd>`).join('')}</dl><h3>Historial de préstamos</h3>${h.length?`<ul>${h.map(p=>`<li>${esc(p.persona)}, cel. ${esc(p.celular)}. Desde el ${esc(corta(p.desde))}. ${esc(situacion(p))}.</li>`).join('')}</ul>`:'<p class="s">Todavía no se ha prestado.</p>'}<div class="end"><button class="b" data-a="cerrar">Cerrar</button><button class="b" data-a="editarL" data-id="${esc(b.id)}">Editar</button><button class="b p" data-a="prestar" data-id="${esc(b.id)}" ${libres(b)?'':'disabled'}>Prestar</button></div></div>`)};

const formPrestamo=(p,bid)=>{const n=!p;let sel=n?bid:p.libroId;p=p||{desde:hoy(),dias:10,limite:sumar(hoy(),10)};
  const gente=[...new Map([...prest].map(x=>[x.persona,x.celular]))];
  abrir(`<form novalidate><h2>${n?'Prestar un libro':'Editar préstamo'}</h2><div class="g"><div class="full">${n?'<label for="p-b">Libro *</label><input id="p-b" type="search" autocomplete="off" placeholder="Busca por título, autor o código"><div class="pick" id="p-pick"></div>':esc(p.titulo)}</div>${campo('p-per','Quién lo tiene *',p.persona,'list="p-gente" autocomplete="off"')}${campo('p-cel','Celular *',p.celular,'type="tel" autocomplete="off"')}<datalist id="p-gente">${gente.map(g=>`<option value="${esc(g[0])}">`).join('')}</datalist>${campo('p-des','Fecha del préstamo',p.desde,'type="date"')}${campo('p-dia','Días hábiles',p.dias,'type="number" min="1" max="365" inputmode="numeric"')}${campo('p-lim','Fecha de devolución',p.limite,'type="date"')}<div class="due">Se devuelve el <b id="p-txt"></b></div><label class="full">Nota<input id="p-not" value="${esc(p.nota)}"></label></div>${pie(n?'Prestar':'Guardar',n?'':'Borrar préstamo')}</form>`);
  const txt=()=>{$('p-txt').textContent=larga(val('p-lim'))||'elige una fecha'};
  const calc=()=>{const d=+val('p-dia');if(okF(val('p-des'))&&d>=1&&d<=365)$('p-lim').value=sumar(val('p-des'),Math.floor(d));txt()};
  $('p-des').oninput=$('p-dia').oninput=calc;
  $('p-lim').oninput=()=>{if(okF(val('p-des'))&&val('p-lim')>val('p-des'))$('p-dia').value=Math.max(1,entre(val('p-des'),val('p-lim')));txt()};
  txt();
  $('p-per').onchange=()=>{const g=gente.find(g=>g[0]===val('p-per'));if(g&&!val('p-cel'))$('p-cel').value=g[1]||''};
  if(n){
    const pick=()=>{const q=norm($('p-b').value).split(/\s+/).filter(Boolean);
      const L=libros.filter(b=>libres(b)&&(sel&&!q.length?b.id===sel:q.every(x=>norm([b.titulo,b.autor,b.codigo].join(' ')).includes(x)))).sort((a,b)=>(b.id===sel)-(a.id===sel)||String(a.titulo).localeCompare(b.titulo,'es')).slice(0,4);
      $('p-pick').innerHTML=L.map(b=>`<button type="button" data-l="${esc(b.id)}" aria-pressed="${b.id===sel}">${esc(b.titulo)}${b.autor?', '+esc(b.autor):''}</button>`).join('')||'<p class="s">No hay libros disponibles con esa búsqueda.</p>'};
    $('p-b').oninput=()=>{sel=null;pick()};
    $('p-pick').onclick=e=>{const b=e.target.closest('[data-l]');if(b){sel=b.dataset.l;$('p-b').value='';pick();$('p-per').focus()}};
    pick();(sel?$('p-per'):$('p-b')).focus();
  }
  enviar(async()=>{const b=libro(sel);
    if(n&&!b)return error('Elige el libro de la lista.');
    if(n&&!libres(b))return error('Ese libro ya no está disponible.');
    const o={libroId:sel,titulo:n?b.titulo:p.titulo,persona:val('p-per'),celular:val('p-cel'),desde:val('p-des'),dias:Math.floor(+val('p-dia'))||1,limite:val('p-lim'),nota:val('p-not'),devuelto:p.devuelto||''};
    if(!o.persona)return error('Escribe el nombre de quien se lleva el libro.');
    if(o.celular.replace(/\D/g,'').length<7)return error('Escribe un número de celular válido.');
    if(!okF(o.desde)||!okF(o.limite)||o.limite<o.desde)return error('La devolución debe ser posterior al préstamo.');
    if(await guardar(()=>n?col('prestamos').add(o):col('prestamos').doc(p.id).set(o))){cerrar();if(n){filtros.prestamos='activos';irA('prestamos')}aviso(n?'Préstamo registrado. Se devuelve el '+corta(o.limite):'Préstamo guardado')}});
  dosPasos(async()=>{if(await guardar(()=>col('prestamos').doc(p.id).delete())){cerrar();aviso('Préstamo borrado',()=>col('prestamos').doc(p.id).set(sinId(p)))}});
};
const formDevolver=p=>{const b=libro(p.libroId);
  abrir(`<form novalidate><h2>Registrar devolución</h2><p style="margin-bottom:16px"><strong>${esc(p.titulo)}</strong>, lo tenía ${esc(p.persona)}.</p><div class="g">${campo('d-f','Fecha de devolución',hoy(),'type="date"')}${b?`<label>¿En qué estado quedó?${selE('d-e',b.estado||'Bueno')}</label>`:''}</div>${pie('Registrar')}</form>`);
  enviar(async()=>{const f=val('d-f');if(!okF(f)||f<p.desde)return error('La fecha no puede ser anterior al préstamo.');
    const e=b&&val('d-e'),cambia=b&&e!==b.estado;
    if(await guardar(async()=>{if(cambia)await col('libros').doc(b.id).update({estado:e});await col('prestamos').doc(p.id).update({devuelto:f})})){cerrar();aviso('Libro devuelto',async()=>{await col('prestamos').doc(p.id).update({devuelto:''});if(cambia)await col('libros').doc(b.id).update({estado:b.estado||'Bueno'})})}});
};
const formRenovar=p=>{const base=p.limite>hoy()?p.limite:hoy();
  abrir(`<form novalidate><h2>Renovar préstamo</h2><p style="margin-bottom:16px"><strong>${esc(p.titulo)}</strong>, lo tiene ${esc(p.persona)}. Se cuenta desde el ${esc(corta(base))}.</p><div class="g">${campo('r-d','Días hábiles adicionales',10,'type="number" min="1" max="365" inputmode="numeric"')}<div class="due">Nueva devolución <b id="r-t"></b></div></div>${pie('Renovar')}</form>`);
  const nd=()=>{const d=Math.floor(+val('r-d'));return d>=1&&d<=365?sumar(base,d):''};
  const c=()=>{$('r-t').textContent=larga(nd())||'indica los días'};$('r-d').oninput=c;c();
  enviar(async()=>{const l=nd();if(!l)return error('Indica entre 1 y 365 días.');
    if(await guardar(()=>col('prestamos').doc(p.id).update({limite:l,dias:entre(p.desde,l)}))){cerrar();aviso('Renovado hasta el '+corta(l),()=>col('prestamos').doc(p.id).update({limite:p.limite,dias:p.dias}))}});
};
const formImportar=()=>{
  abrir(`<form novalidate><h2>Pegar lista desde Excel</h2><p style="margin-bottom:12px">Copia las celdas con las columnas en este orden: <strong>Título, Autor, Estado, Ejemplares, Categoría, Ubicación, Editorial, Año</strong>. Solo el título es obligatorio.</p><label class="full" for="i-t">Lista</label><textarea id="i-t" rows="8" wrap="off"></textarea><p class="s" id="i-n">Aún no has pegado libros.</p>${pie('Agregar')}</form>`);
  const leer=()=>$('i-t').value.split(/\r?\n/).filter(x=>x.trim()).filter((x,i)=>i||norm(x.split('\t')[0]).trim()!=='titulo').filter(x=>x.split('\t')[0].trim());
  $('i-t').oninput=()=>{const n=leer().length;$('i-n').textContent=pl(n,'libro listo','libros listos')+' para agregar.'};
  enviar(async()=>{const L=leer();if(!L.length)return error('Pega al menos un libro.');
    const base=+nuevoCod().slice(2),lote=[];let i=0;
    const ok=await guardar(async()=>{for(;i<L.length;i++){const c=L[i].split('\t').map(x=>x.trim());
      lote.push({titulo:c[0],autor:c[1]||'',estado:ESTADOS.find(e=>norm(e)===norm(c[2]))||'Bueno',ejemplares:Math.max(1,Math.floor(+c[3])||1),categoria:c[4]||'',ubicacion:c[5]||'',editorial:c[6]||'',anio:c[7]||'',codigo:'L-'+String(base+i).padStart(3,'0'),notas:''});}
      $('i-n').textContent='Guardando…';await col('libros').addMany(lote)});
    if(ok){cerrar();irA('inventario');aviso(pl(L.length,'libro agregado','libros agregados'))}
    else if($('i-n'))$('i-n').textContent='No se confirmó el guardado. Revisa el inventario antes de repetir.'});
};
const copiar=async()=>{const limpio=v=>{v=String(v??'').replace(/[\t\r\n]+/g,' ');return /^[=+@-]/.test(v)?"'"+v:v};
  const t=[['Título','Autor','Estado','Ejemplares','Categoría','Ubicación','Editorial','Año','Código','Disponibles','Lo tiene'],...libros.map(b=>[b.titulo,b.autor,b.estado,b.ejemplares,b.categoria,b.ubicacion,b.editorial,b.anio,b.codigo,libres(b),activos(b.id).map(p=>p.persona+' '+p.celular).join('; ')])].map(r=>r.map(limpio).join('\t')).join('\n');
  try{await navigator.clipboard.writeText(t);aviso('Inventario copiado. Pégalo en Excel.')}catch{abrir('<div class="ficha"><h2>Copia esta lista</h2><textarea id="c-t" rows="10" readonly></textarea><div class="end"><button class="b" data-a="cerrar">Cerrar</button></div></div>');$('c-t').value=t;$('c-t').select()}};
const borrarEj=async btn=>{btn.disabled=true;
  await guardar(async()=>{for(const p of prest.filter(p=>p.ejemplo))await col('prestamos').doc(p.id).delete();
    const usados=new Set(prest.filter(p=>!p.ejemplo).map(p=>p.libroId));
    for(const b of libros.filter(b=>b.ejemplo)){if(usados.has(b.id)){const {ejemplo,...r}=sinId(b);await col('libros').doc(b.id).set(r)}else await col('libros').doc(b.id).delete()}});
  btn.disabled=false};
// ---------- eventos
document.addEventListener('click',e=>{
  const t=e.target.closest('[data-tab]');if(t)return irA(t.dataset.tab);
  const b=e.target.closest('[data-a]');if(!b)return;
  const id=b.dataset.id,a=b.dataset.a;
  if(a==='cerrar')return cerrar();
  if(a==='mas'){max+=100;return pintar()}
  if(!listo.libros||!listo.prestamos)return aviso('Espera un momento, los datos están cargando.');
  const p=prest.find(x=>x.id===id),l=libro(id);
  if(a==='nuevo')formLibro();
  else if(a==='prestar')libros.some(libres)?formPrestamo(null,id):aviso('Primero agrega un libro disponible.');
  else if(a==='importar')formImportar();
  else if(a==='copiar')copiar();
  else if(a==='borrarEj')borrarEj(b);
  else if(a==='ficha'&&l)ficha(l);
  else if(a==='editarL'&&l)formLibro(l);
  else if(a==='editarP'&&p)formPrestamo(p);
  else if(a==='devolver'&&p)formDevolver(p);
  else if(a==='renovar'&&p)formRenovar(p);
});
$('q').oninput=()=>{max=100;pintar()};
$('f').onchange=()=>{filtros[tab]=$('f').value;max=100;pintar()};
document.addEventListener('visibilitychange',()=>{if(!document.hidden)pintar()});
irA('prestamos');
// ---------- conexión
const nota=m=>{$('aviso').textContent=m;$('aviso').hidden=!m};
(async()=>{
  db=window.claude?.use?await window.claude.use('db'):null;
  if(!db){$('lista').innerHTML='<div class="empty"><h2>No se pueden abrir los datos</h2><p>Vuelve a cargar la página.</p></div>';return}
  const timer=setTimeout(()=>nota('Los datos tardan en responder. Lo que ves puede no estar actualizado.'),10000);
  const firme={};
  const oir=(n,set)=>col(n).onSnapshot(s=>{set(s.docs.map(d=>({...d.data(),id:d.id})));
    if(!s.metadata.fromCache){firme[n]=1;if(firme.libros&&firme.prestamos){clearTimeout(timer);if(puede)nota('')}}
    if(!s.metadata.fromCache||s.size)listo[n]=1;pintar()},
    ()=>{clearTimeout(timer);nota('Se perdió la conexión con los datos. Vuelve a abrir la página.')});
  oir('libros',v=>libros=v);oir('prestamos',v=>prest=v);
  const u=await window.claude.use('user');
  try{if(u&&await u.can('data.write')===false){puede=false;nota('Para ver y registrar datos, pide a la persona dueña acceso como Colaborador.');pintar()}}catch{}
})();
}
</script>
</body>
</html>
