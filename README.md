<!doctype html>
<html lang="az"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Görüş</title>
<!--
Firestore Rules:
rules_version='2'; service cloud.firestore{match /databases/{d}/documents{
 match /users/{u}{allow read:if request.auth!=null; allow write:if request.auth.uid==u;}
 match /calls/{c}{allow read,update:if request.auth.uid in [resource.data.from,resource.data.to]; allow create:if request.resource.data.from==request.auth.uid;}
 match /status/{u}{allow read:if request.auth!=null; allow write:if request.auth.uid==u;}
 match /chats/{c}{
  allow read,update:if request.auth.uid in resource.data.members;
  allow create:if request.auth.uid in request.resource.data.members;
  match /msgs/{m}{
   function member(){return request.auth.uid in get(/databases/$(d)/documents/chats/$(c)).data.members;}
   allow read:if member();
   allow create:if member() && request.resource.data.from==request.auth.uid;
   allow update:if member() && (resource.data.from==request.auth.uid || request.resource.data.diff(resource.data).affectedKeys().hasOnly(['hide']));
   allow delete:if resource.data.from==request.auth.uid;
  }}}}
-->
<style>
:root{--bg:#f3f6fb;--card:#fff;--ink:#17233c;--mute:#6b7690;--main:#3346c9;--mine:#dde3ff}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#101525;--card:#1a2136;--ink:#e8ecf8;--mute:#96a0bd;--main:#8796ff;--mine:#2b3670}}
*{box-sizing:border-box}html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--ink);font:16px system-ui,sans-serif}
#app{max-width:520px;height:100%;margin:auto;display:flex;flex-direction:column}
header,footer{display:flex;gap:8px;align-items:center;padding:10px;background:var(--card)}
h1{flex:1;font-size:18px;margin:0}small{display:block;color:var(--mute)}
main{flex:1;overflow:auto;padding:8px}
button,input{font:inherit;color:inherit;border:0;border-radius:10px;padding:10px;background:var(--bg)}
input{flex:1;min-width:0}
.row{display:block;width:100%;text-align:left;background:var(--card);margin-bottom:6px}
.msg{width:fit-content;max-width:82%;padding:8px 12px;margin:4px 0;border-radius:14px;background:var(--card);user-select:none;overflow-wrap:anywhere}
.me{margin-left:auto;background:var(--mine)}.blue{color:#1593ff}audio{max-width:220px}
dialog{border:0;border-radius:14px;background:var(--card);color:var(--ink);min-width:260px}
dialog button,dialog label{display:block;width:100%;margin-top:6px}
#call{position:fixed;inset:0;z-index:5;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;padding:16px}#call[hidden]{display:none}#rv{width:100%;max-height:55vh}#lv{width:120px}#cb{display:flex;flex-wrap:wrap;gap:8px;justify-content:center}
</style></head><body><div id="app"></div><dialog id="dlg"></dialog>
<script type="module">
const V='https://www.gstatic.com/firebasejs/10.12.2/firebase-';
const {initializeApp}=await import(V+'app.js');
const A=await import(V+'auth.js'), F=await import(V+'firestore.js');
// BURAYA Firebase layihənizin məlumatlarını yazın
const app=initializeApp({apiKey:"API_KEY",authDomain:"LAYIHE.firebaseapp.com",projectId:"LAYIHE",appId:"APP_ID"});
const auth=A.getAuth(app), db=F.getFirestore(app);
const $=s=>document.querySelector(s), root=$('#app'), dlg=$('#dlg');
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const digits=s=>String(s||'').replace(/\D/g,'');
let me,users={},contacts=[],chats=[],statuses=[],cur=null,msgs=[],stop=null,tab='chat';
const uref=id=>F.doc(db,'users',id);
const blocked=(a,b)=>users[a]?.blocked?.includes(b);

function menu(title,items){
  dlg.innerHTML=`<b>${esc(title)}</b>`;
  [...items,['Geri',()=>{}]].forEach(([t,f])=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>{dlg.close();f()};dlg.append(b)});
  dlg.showModal();
}

async function permissions(){
  try{await Notification.requestPermission()}catch{}
  try{(await navigator.mediaDevices.getUserMedia({audio:true,video:true})).getTracks().forEach(t=>t.stop())}catch{}
}
async function login(){
  const p=new A.GoogleAuthProvider();
  p.addScope('https://www.googleapis.com/auth/contacts.readonly');
  p.setCustomParameters({prompt:'select_account'});
  const r=await A.signInWithPopup(auth,p);
  sessionStorage.t=A.GoogleAuthProvider.credentialFromResult(r).accessToken;
  await permissions(); loadContacts();
}
async function loadContacts(){
  if(!sessionStorage.t)return;
  let page='';contacts=[];
  do{
    const r=await fetch('https://people.googleapis.com/v1/people/me/connections?personFields=names,phoneNumbers,emailAddresses&pageSize=1000&pageToken='+page,{headers:{Authorization:'Bearer '+sessionStorage.t}});
    if(!r.ok)break;
    const j=await r.json();
    (j.connections||[]).forEach(c=>contacts.push({name:c.names?.[0]?.displayName||'Adsız',phone:c.phoneNumbers?.[0]?.value||'',email:(c.emailAddresses?.[0]?.value||'').toLowerCase()}));
    page=j.nextPageToken||'';
  }while(page);
  if(!cur)home();
}

const other=c=>c.members.find(x=>x!==me.uid);
const title=c=>c.group||users[other(c)]?.name||'İstifadəçi';
function presence(id){
  const s=users[id]?.seen||0,m=Math.floor((Date.now()-s)/60000);
  if(m<2)return 'onlayn';
  return 'oflayn, son giriş '+(m<60?m+' dəq əvvəl':m<1440?Math.floor(m/60)+' saat əvvəl':Math.floor(m/1440)+' gün əvvəl');
}

function home(){
  cur=null;stop?.();stop=null;
  root.innerHTML=`<header><h1>Görüş</h1><button id="tc">Söhbətlər</button><button id="ts">Status</button><button id="dots" aria-label="Menyu">⋮</button></header>
  <header><input id="q" placeholder="Ad və ya nömrə axtar"></header><main id="list"></main>`;
  $('#tc').onclick=()=>{tab='chat';home()};
  $('#ts').onclick=()=>{tab='status';home()};
  $('#dots').onclick=()=>menu('Menyu',[['Yeni qrup yarat',newGroup],['Ayarlar',settings]]);
  $('#q').oninput=list;list();
}
function row(html,fn){const b=document.createElement('button');b.className='row';b.innerHTML=html;b.onclick=fn;$('#list').append(b)}
function list(){
  if(cur||!$('#list'))return;
  const q=$('#q').value.toLowerCase();$('#list').innerHTML='';
  if(tab==='status'){
    row('+ Status paylaş',()=>{const t=prompt('Statusunuz:');if(t)F.setDoc(F.doc(db,'status',me.uid),{text:t,t:Date.now()})});
    statuses.filter(s=>Date.now()-s.t<864e5&&!blocked(me.uid,s.id)&&!blocked(s.id,me.uid))
      .forEach(s=>row(`<b>${esc(users[s.id]?.name)}</b><small>${esc(s.text)}</small>`,()=>{}));
    return;
  }
  if(!q){chats.filter(c=>c.t).sort((a,b)=>b.t-a.t).forEach(c=>row(`<b>${esc(title(c))}</b><small>${esc(c.last)}</small>`,()=>open(c.id)));return}
  const hit=(n,p)=>n.toLowerCase().includes(q)||(digits(q)&&digits(p).includes(digits(q)));
  const shown=new Set();
  Object.values(users).filter(u=>u.id!==me.uid).forEach(u=>{
    const c=contacts.find(c=>c.email===u.email);
    if(hit(u.name,u.phone)||(c&&hit(c.name,c.phone))){shown.add(u.email);row(`<b>${esc(c?.name||u.name)}</b><small>${esc(u.phone)}</small>`,()=>direct(u.id))}
  });
  contacts.filter(c=>!shown.has(c.email)&&hit(c.name,c.phone)).forEach(c=>row(`<b>${esc(c.name)}</b><small>${esc(c.phone)} (proqramda yoxdur)</small>`,()=>{}));
}

async function direct(id){
  const cid=[me.uid,id].sort().join('_'),members=[me.uid,id];
  await F.setDoc(F.doc(db,'chats',cid),{members:members.sort()},{merge:true});
  open(cid,{id:cid,members});
}
function newGroup(){
  dlg.innerHTML='<b>Yeni qrup</b><input id="gn" placeholder="Qrupun adı">'+Object.values(users).filter(u=>u.id!==me.uid&&!blocked(u.id,me.uid)).map(u=>`<label><input type="checkbox" value="${esc(u.id)}"> ${esc(u.name)}</label>`).join('')+'<button id="ok">Yarat</button><button id="no">Geri</button>';
  dlg.showModal();$('#no').onclick=()=>dlg.close();
  $('#ok').onclick=()=>{
    const name=$('#gn').value.trim(),m=[...dlg.querySelectorAll(':checked')].map(i=>i.value);
    if(!name||!m.length)return;
    F.addDoc(F.collection(db,'chats'),{group:name,members:[me.uid,...m],t:Date.now(),last:'Qrup yaradıldı'});dlg.close();
  };
}
function settings(){
  const u=users[me.uid];
  menu(`${u.name} | ${u.email} | ${u.phone||'nömrə yoxdur'}`,[['Nömrəni dəyiş',askPhone],['Hesabdan çıx',()=>A.signOut(auth)]]);
}
function askPhone(){const p=prompt('Telefon nömrəniz:',users[me.uid]?.phone||'');if(p!==null)F.updateDoc(uref(me.uid),{phone:p})}

function open(id,fallback){
  stop?.();msgs=[];cur=chats.find(c=>c.id===id)||fallback;
  root.innerHTML=`<header><button id="back" aria-label="Geri">‹</button><h1><span id="nm"></span><small id="pr"></small></h1><button id="vc" aria-label="Səsli zəng">📞</button><button id="vv" aria-label="Görüntülü zəng">🎥</button><button id="dots" aria-label="Menyu">⋮</button></header><main id="list"></main>
  <footer><input id="in" placeholder="Mesaj"><button id="trash" hidden aria-label="Sil">🗑</button><button id="mic" aria-label="Səs yaz">🎤</button><button id="send">Göndər</button></footer>`;
  $('#back').onclick=home;
  $('#vc').hidden=$('#vv').hidden=!!cur.group;
  $('#vc').onclick=()=>startCall(other(cur),false);
  $('#vv').onclick=()=>startCall(other(cur),true);
  $('#dots').onclick=()=>{
    if(cur.group)return;
    const o=other(cur),is=blocked(me.uid,o);
    menu(title(cur),[[is?'Blokdan çıxar':'Bloka at',()=>F.updateDoc(uref(me.uid),{blocked:(is?F.arrayRemove:F.arrayUnion)(o)})]]);
  };
  $('#send').onclick=()=>{const t=$('#in').value.trim();if(t){send({text:t});$('#in').value=''}};
  $('#in').onkeydown=e=>{if(e.key==='Enter')$('#send').click()};
  voice();
  stop=F.onSnapshot(F.query(F.collection(db,'chats',id,'msgs'),F.orderBy('t')),{includeMetadataChanges:true},s=>{
    msgs=s.docs.map(d=>({id:d.id,pending:d.metadata.hasPendingWrites,...d.data()}));
    draw();markRead();
  });
}
const markRead=()=>{if(cur&&!document.hidden&&msgs.at(-1)?.t>(cur.read?.[me.uid]||0))F.updateDoc(F.doc(db,'chats',cur.id),{['read.'+me.uid]:Date.now()})};
function send(data){
  const lost=!cur.group&&(blocked(other(cur),me.uid)||blocked(me.uid,other(cur)));
  F.addDoc(F.collection(db,'chats',cur.id,'msgs'),{...data,from:me.uid,t:Date.now(),lost,hide:[]});
  if(!lost)F.updateDoc(F.doc(db,'chats',cur.id),{t:Date.now(),last:data.text||'Səsli mesaj'});
}
function ticks(m){
  if(m.lost||m.pending)return '✓';
  const seen=cur.members.filter(x=>x!==me.uid).every(x=>(cur.read?.[x]||0)>=m.t);
  return seen?'<span class="blue">✓✓</span>':'✓✓✓';
}
function draw(){
  if(!cur)return;
  $('#nm').textContent=title(cur);
  $('#pr').textContent=cur.group?cur.members.length+' üzv':presence(other(cur));
  const box=$('#list');box.innerHTML='';
  msgs.filter(m=>!m.hide?.includes(me.uid)&&(!m.lost||m.from===me.uid)).forEach(m=>{
    const d=document.createElement('div'),mine=m.from===me.uid;let timer;
    d.className='msg'+(mine?' me':'');
    d.innerHTML=(cur.group&&!mine?`<small>${esc(users[m.from]?.name)}</small>`:'')+(m.audio?`<audio controls src="${esc(m.audio)}"></audio>`:esc(m.text))+`<small>${new Date(m.t).toLocaleTimeString('az',{hour:'2-digit',minute:'2-digit'})}${m.edited?' redaktə edilib':''} ${mine?ticks(m):''}</small>`;
    d.onpointerdown=()=>timer=setTimeout(()=>actions(m),500);
    d.onpointerup=d.onpointerleave=d.onpointercancel=()=>clearTimeout(timer);
    d.oncontextmenu=e=>{e.preventDefault();clearTimeout(timer);actions(m)};
    box.append(d);
  });
  box.scrollTop=box.scrollHeight;
}
function actions(m){
  const ref=F.doc(db,'chats',cur.id,'msgs',m.id),mine=m.from===me.uid;
  const del=()=>menu('Mesajı sil',[['Məndən sil',()=>F.updateDoc(ref,{hide:F.arrayUnion(me.uid)})],...(mine?[['Hərkəsdən sil',async()=>{
    await F.deleteDoc(ref);
    if(m===msgs.at(-1))F.updateDoc(F.doc(db,'chats',cur.id),{last:'Mesaj silindi'});
  }]]:[])]);
  menu('Mesaj',[['Sil',del],
    ...(mine&&!m.audio?[['Redaktə et',()=>{const t=prompt('Mesaj:',m.text);if(t?.trim()){F.updateDoc(ref,{text:t,edited:true});if(m===msgs.at(-1)&&!m.lost)F.updateDoc(F.doc(db,'chats',cur.id),{last:t})}}]]:[]),
    ['Yönləndir',()=>menu('Kimə?',chats.map(c=>[title(c),()=>{open(c.id);send(m.audio?{audio:m.audio}:{text:m.text})}]))],
    ...(m.text?[['Kopyala',()=>navigator.clipboard.writeText(m.text)]]:[])]);
}
function voice(){
  const mic=$('#mic'),bin=$('#trash');let rec,down=false;
  mic.style.touchAction='none';
  mic.onpointerdown=async e=>{
    down=true;mic.setPointerCapture(e.pointerId);
    const s=await navigator.mediaDevices.getUserMedia({audio:true});
    const end=()=>s.getTracks().forEach(t=>t.stop());
    if(!down)return end();
    const parts=[];rec=new MediaRecorder(s,{audioBitsPerSecond:24000});
    rec.ondataavailable=x=>parts.push(x.data);
    const chat=cur.id,r=rec;
    rec.onstop=()=>{end();if(r.cancel||cur?.id!==chat)return;const f=new FileReader();f.onload=()=>f.result.length<900000?send({audio:f.result}):alert('Səs çox uzundur');f.readAsDataURL(new Blob(parts,{type:r.mimeType}))};
    rec.start();bin.hidden=false;mic.textContent='⏺';
  };
  const up=e=>{
    down=false;if(rec?.state!=='recording')return;
    const b=bin.getBoundingClientRect();
    rec.cancel=e.type==='pointercancel'||(e.clientX>=b.left&&e.clientX<=b.right&&e.clientY>=b.top&&e.clientY<=b.bottom);
    rec.stop();bin.hidden=true;mic.textContent='🎤';
  };
  mic.onpointerup=mic.onpointercancel=up;
}

let call=null;
const ov=document.createElement('div');ov.id='call';ov.hidden=true;document.body.append(ov);
function button(text,fn){const b=document.createElement('button');b.textContent=text;b.onclick=()=>fn(b);$('#cb').append(b)}
function show(c,id,text){
  ov.innerHTML=`<b>${esc(users[id]?.name)}</b><small id="cs">${text}</small><video id="rv" autoplay playsinline></video><video id="lv" autoplay playsinline muted></video><div id="cb"></div>`;
  $('#rv').hidden=$('#lv').hidden=!c.video;ov.hidden=false;
}
function controls(c){
  $('#cb').innerHTML='';
  const toggle=(track,on,off)=>button(on,b=>{track.enabled=!track.enabled;b.textContent=track.enabled?on:off});
  toggle(c.stream.getAudioTracks()[0],'🎤 Səsi bağla','🔇 Səsi aç');
  if(c.video)toggle(c.stream.getVideoTracks()[0],'📷 Görüntünü bağla','🚫 Görüntünü aç');
  button('Zəngi bitir',()=>hang());
}
async function media(c){
  const stream=await navigator.mediaDevices.getUserMedia({audio:true,video:c.video});
  if(c!==call){stream.getTracks().forEach(t=>t.stop());throw 0}
  c.stream=stream;c.pc=new RTCPeerConnection({iceServers:[{urls:'stun:stun.l.google.com:19302'}]});
  stream.getTracks().forEach(t=>c.pc.addTrack(t,stream));
  c.pc.ontrack=e=>$('#rv').srcObject=e.streams[0];
  c.pc.onconnectionstatechange=()=>{if(c===call&&c.pc.connectionState==='failed'){alert('Bağlantı alınmadı');hang()}};
  $('#lv').srcObject=stream;controls(c);
}
const gathered=pc=>new Promise(done=>{
  if(pc.iceGatheringState==='complete')return done();
  pc.onicegatheringstatechange=()=>pc.iceGatheringState==='complete'&&done();
  setTimeout(done,4000);
});
function follow(c){
  c.off=F.onSnapshot(c.ref,async s=>{
    const d=s.data();
    if(c!==call)return;
    if(!d||d.status==='ended')return hang(false);
    if(d.answer&&d.from===me.uid&&!c.connected){c.connected=true;await c.pc.setRemoteDescription(JSON.parse(d.answer));$('#cs').textContent='Danışıq'}
  });
}
async function startCall(id,video){
  if(call)return;
  if(blocked(id,me.uid)||blocked(me.uid,id))return alert('Zəng mümkün deyil');
  const c=call={video,ref:F.doc(F.collection(db,'calls'))};
  show(c,id,'Zəng edilir…');button('Ləğv et',()=>hang());
  try{
    await media(c);
    await c.pc.setLocalDescription(await c.pc.createOffer());await gathered(c.pc);
    if(c!==call)return;
    await F.setDoc(c.ref,{from:me.uid,to:id,video,offer:JSON.stringify(c.pc.localDescription),status:'ringing',t:Date.now()});
    if(c!==call)return F.updateDoc(c.ref,{status:'ended'});
    follow(c);c.timer=setTimeout(()=>{if(c===call&&!c.connected)hang()},45000);
  }catch{if(c===call){alert('Zəng başlamadı. Mikrofon və kamera icazəsini yoxlayın.');hang()}}
}
function incoming(d){
  const ref=F.doc(db,'calls',d.id);
  if(call?.ref.id===d.id||Date.now()-d.t>45000)return;
  if(call||blocked(me.uid,d.from))return F.updateDoc(ref,{status:'ended'});
  const c=call={video:d.video,ref};
  show(c,d.from,d.video?'Görüntülü zəng gəlir':'Səsli zəng gəlir');
  button('Cavabla',async b=>{
    b.disabled=true;c.connected=true;
    try{
      await media(c);
      await c.pc.setRemoteDescription(JSON.parse(d.offer));
      await c.pc.setLocalDescription(await c.pc.createAnswer());await gathered(c.pc);
      if(c!==call)return;
      await F.updateDoc(ref,{answer:JSON.stringify(c.pc.localDescription),status:'active'});
      $('#cs').textContent='Danışıq';
    }catch{if(c===call){alert('Zəngə qoşulmaq olmadı');hang()}}
  });
  button('Rədd et',()=>hang());
  follow(c);
  if(window.Notification?.permission==='granted'&&document.hidden)new Notification('Zəng gəlir');
}
function hang(tell=true){
  const c=call;if(!c)return;call=null;
  c.off?.();clearTimeout(c.timer);c.stream?.getTracks().forEach(t=>t.stop());c.pc?.close();ov.hidden=true;
  if(tell)F.updateDoc(c.ref,{status:'ended'}).catch(()=>{});
}

let subs=[];
A.onAuthStateChanged(auth,async u=>{
  hang();subs.forEach(f=>f());subs=[];me=u;
  if(!u){stop?.();cur=null;root.innerHTML='<main><h1>Görüş</h1><p>Dostlarınızla yazışmaq üçün daxil olun.</p><button id="go">Google ilə daxil ol</button></main>';$('#go').onclick=()=>{
    if(app.options.apiKey==='API_KEY')return alert('Firebase açarları yazılmayıb: koddakı API_KEY, LAYIHE və APP_ID yerlərini doldurun.');
    login().catch(e=>alert('Giriş alınmadı: '+(e.code||e.message)));
  };return}
  await F.setDoc(uref(u.uid),{name:u.displayName,email:u.email.toLowerCase(),seen:Date.now()},{merge:true});
  const watch=(q,fn)=>subs.push(F.onSnapshot(q,s=>{fn(s.docs.map(d=>({id:d.id,...d.data()})));cur?draw():list()}));
  watch(F.collection(db,'users'),a=>users=Object.fromEntries(a.map(x=>[x.id,x])));
  watch(F.collection(db,'status'),a=>statuses=a);
  let first=true;
  watch(F.query(F.collection(db,'chats'),F.where('members','array-contains',u.uid)),a=>{
    if(!first&&Notification?.permission==='granted'&&document.hidden&&a.some(c=>c.t>(chats.find(o=>o.id===c.id)?.t||0)))new Notification('Yeni mesaj');
    first=false;chats=a;if(cur){cur=a.find(c=>c.id===cur.id)||cur;markRead()}
  });
  watch(F.query(F.collection(db,'calls'),F.where('to','==',u.uid),F.where('status','==','ringing')),a=>a.forEach(incoming));
  home();loadContacts();
});
setInterval(()=>{if(me&&!document.hidden){F.updateDoc(uref(me.uid),{seen:Date.now()});if(cur)draw()}},45000);
</script></body></html>
