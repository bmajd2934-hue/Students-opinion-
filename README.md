<!DOCTYPE html><html lang="ar" dir="rtl"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>رأي الطلبة – استطلاع رأي</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#0a1730;--card:#10244a;--ln:#27407a;--tx:#fff;--mut:#9fb0d3;--red:#e02b2b;--blue:#1d8bff;--grn:#19c37d;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 20% 0,#16336b,var(--bg) 60%);color:var(--tx);font-family:Cairo,Tahoma,sans-serif;min-height:100vh;line-height:1.7}
.w{max-width:720px;margin:0 auto;padding:20px 16px}
.tags{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:22px}.tag{padding:5px 14px;border-radius:7px;font-weight:700;font-size:14px;background:var(--card);border:1px solid var(--ln);color:#fff;text-decoration:none}.tag.r{background:var(--red);border-color:var(--red)}
h1{font-size:clamp(30px,8vw,48px);font-weight:900;margin:0 0 4px}h1 b{color:var(--red)}
.sub{color:var(--mut);margin:0 0 20px}
.q{font-size:clamp(20px,5vw,28px);font-weight:700;line-height:2;background:var(--card);border:1px solid var(--ln);border-radius:14px;padding:18px}
.q mark{background:var(--red);color:#fff;padding:0 8px;border-radius:5px}
.btns{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin:22px 0}
.b{font:inherit;font-size:30px;font-weight:900;color:#fff;padding:20px;border-radius:14px;background:var(--card);border:3px solid;cursor:pointer;transition:.2s}
.b.y{border-color:var(--grn)}.b.n{border-color:var(--red)}.b:hover{transform:translateY(-3px)}.b.sel{background:#1b3a78}
.bar{height:34px;border-radius:8px;background:#0006;overflow:hidden;display:flex;margin:6px 0}
.bar i{display:block;height:100%;transition:width .5s;font-style:normal;font-weight:700;font-size:14px;padding:4px 10px;white-space:nowrap}
.bar .y{background:var(--grn)}.bar .n{background:var(--red)}
.tot{color:var(--mut);font-size:14px}
h2{font-size:20px;margin:28px 0 8px}
textarea,input,select{font:inherit;width:100%;padding:11px;border-radius:9px;border:1px solid var(--ln);background:var(--card);color:var(--tx);margin:4px 0}
.send{font:inherit;background:var(--blue);color:#fff;border:0;border-radius:9px;padding:11px 22px;font-weight:700;cursor:pointer}
#cm{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:20px;padding:14px 4px}
.c{position:relative;min-height:140px;padding:26px 14px 14px;color:#2a2a2a;background:#fff59d;box-shadow:0 6px 14px #0006;transform:rotate(-2deg);transition:.2s;word-break:break-word;font-size:15px}
.c:nth-child(4n+2){background:#f8bbd0;transform:rotate(2.5deg)}.c:nth-child(4n+3){background:#c5e1a5;transform:rotate(-1deg)}.c:nth-child(4n){background:#b3e5fc;transform:rotate(1.5deg)}
.c:hover{transform:rotate(0) scale(1.05);z-index:2}
.c::before{content:"";position:absolute;top:-9px;left:50%;width:64px;height:20px;margin-left:-32px;background:#ffffffaa;box-shadow:0 1px 3px #0004;transform:rotate(-3deg)}
.c small{display:block;color:#555;font-weight:700;margin-bottom:6px}
body.cv #vb,body.cv #res,body.cv .q{display:none}
.act{margin-top:10px;display:flex;gap:8px}.act button{font:inherit;font-size:12px;border:0;background:#0002;border-radius:5px;padding:2px 9px;cursor:pointer;color:#222}
select{cursor:pointer}.note{color:var(--mut);font-size:13px;margin-top:6px}
</style>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
</head><body><div class="w">
<div class="tags"><span class="tag">رأي الطلبة</span><span class="tag r">استطلاع رأي</span></div>
<h1>رأي <b>الطلبة</b></h1><p class="sub">شاركنا رأيك بحرّية، فصوتك يُحتسب.</p>
<div class="q">هل أنت مع أو ضد تعطيل الدوام الرسمي لمدة <mark>10 أيام</mark> لحين التأكد من عدم وجود المرض في المدارس والحفاظ على أرواح الطلبة؟</div>
<div class="tags" style="margin-top:18px"><a class="tag" href="#vote">التصويت</a><a class="tag" href="#comments">تعليقات الطلبة</a></div>
<div class="btns" id="vb"><button class="b y" id="by">مع</button><button class="b n" id="bn">ضد</button></div>
<div id="res"></div><div class="note" id="st"></div>
<div id="cf"><h2>شاركنا رأيك في التعليقات</h2>
<input id="nm" maxlength="40" placeholder="الاسم (يظهر الاسم الأول فقط)">
<select id="rl"><option>طالب</option><option>مدرس</option><option>مدير</option><option>معاون</option><option>مشرف</option><option>ولي أمر</option><option>موظف</option></select>
<textarea id="tx" rows="3" maxlength="300" placeholder="اكتب تعليقك…"></textarea>
<button class="send" id="sd">إرسال التعليق</button></div>
<h2>تعليقات الطلبة</h2><div id="cm"></div>
</div>
<script>
// ضع إعدادات مشروع Firebase هنا (Project settings > Your apps > Web)
const CFG={apiKey:"PUT_API_KEY",authDomain:"PROJECT.firebaseapp.com",projectId:"PROJECT_ID"};
const $=s=>document.querySelector(s);let V={},C=[],mine=null,db=null,AU=null;const ME=()=>AU;
const fn=s=>{const w=s.trim().split(/\s+/).filter(Boolean);if(!w.length)return"";return(["عبد","أبو","ابو","ابن"].includes(w[0])&&w[1])?w[0]+" "+w[1]:w[0]};
function cardOf(c){const d=document.createElement("div");d.className="c";const s=document.createElement("small");s.append(document.createTextNode(c.n||"مجهول"));
if(c.r){const r=document.createElement("span");r.style.cssText="font-size:11px;font-weight:400";r.textContent=" ("+c.r+")";s.append(r)}
const p=document.createElement("div");p.textContent=c.t;d.append(s,p);
if(db&&c.u&&c.u===ME()){const a=document.createElement("div");a.className="act";[["تعديل",()=>{const t=prompt("عدّل تعليقك",c.t);if(t&&t.trim())db.collection("comments").doc(c.id).update({t:t.trim()}).catch(()=>{})}],["حذف",()=>{if(confirm("حذف التعليق؟"))db.collection("comments").doc(c.id).delete().catch(()=>{})}]].forEach(([l,f])=>{const b=document.createElement("button");b.textContent=l;b.onclick=f;a.append(b)});d.append(a)}
return d}
function render(){const y=Object.values(V).filter(x=>x=="y").length,n=Object.values(V).filter(x=>x=="n").length,t=y+n,p=t?Math.round(y/t*100):0;
$("#res").innerHTML=t?`<div class="bar"><i class="y" style="width:${p}%">مع ${p}%</i><i class="n" style="width:${100-p}%">ضد ${100-p}%</i></div><div class="tot">إجمالي الأصوات: ${t} (مع ${y} – ضد ${n})</div>`:'<div class="tot">لا توجد أصوات بعد</div>';
$("#by").classList.toggle("sel",mine=="y");$("#bn").classList.toggle("sel",mine=="n");
$("#cm").replaceChildren(...C.map(cardOf))}
function route(){document.body.classList.toggle("cv",location.hash=="#comments")}addEventListener("hashchange",route);route();
async function vote(v){if(mine||!AU)return;mine=v;V[AU]=v;render();try{await db.collection("votes").doc(AU).set({v})}catch(e){}}
$("#by").onclick=()=>vote("y");$("#bn").onclick=()=>vote("n");
$("#sd").onclick=async()=>{const t=$("#tx").value.trim();if(!t||!AU)return;const c={t,n:fn($("#nm").value)||"مجهول",r:$("#rl").value,u:AU,ts:Date.now()};$("#tx").value="";
try{await db.collection("comments").add(c)}catch(e){$("#st").textContent="تعذّر الإرسال."}}
try{firebase.initializeApp(CFG);db=firebase.firestore();
firebase.auth().signInAnonymously().then(c=>{AU=c.user.uid;
db.collection("votes").onSnapshot(s=>{V={};s.forEach(x=>V[x.id]=x.data().v);mine=V[AU]||null;render()});
db.collection("comments").orderBy("ts","desc").limit(100).onSnapshot(s=>{C=s.docs.map(x=>({id:x.id,...x.data()}));render()})}).catch(()=>{$("#st").textContent="فعّل الدخول المجهول (Anonymous) في Firebase."})}catch(e){$("#st").textContent="أضف إعدادات Firebase في الملف."}
render();
</script></body></html>
