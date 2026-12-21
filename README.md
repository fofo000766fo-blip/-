<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>مهمة إنقاذ الكوكب | فاطمه شوعان الريثي</title>
<style>
*{box-sizing:border-box}body{margin:0;padding:16px;min-height:100vh;display:grid;place-items:center;background:linear-gradient(145deg,#123b50,#1b786c);font-family:Tahoma,Arial;color:#173b3a}
.app{width:min(680px,100%);background:#f4fff7;border:5px solid #b9efce;border-radius:28px;overflow:hidden;box-shadow:0 18px 55px #062b2b99}
header{text-align:center;padding:24px 14px;background:linear-gradient(135deg,#167b68,#51b78a);color:white}
header .icon{font-size:43px}h1{font-size:clamp(25px,6vw,36px);margin:7px 0}header p{margin:5px 0}
.by{font-size:14px;line-height:1.9;background:#ffffff24;border:1px solid #ffffff55;border-radius:14px;padding:7px;margin:13px auto 0;max-width:420px}
main{padding:18px}.stats{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;margin-bottom:15px}.tag{background:#d9f5e4;border-radius:20px;padding:9px 13px;font-weight:bold}
.card{background:white;border:2px solid #c9ead7;border-radius:22px;padding:21px;text-align:center}h2{margin:5px 0 14px}.scene{font-size:55px;margin:7px}.question{font-size:19px;line-height:1.8;margin:12px 0 18px}.answers{display:grid;grid-template-columns:1fr 1fr;gap:10px}
button{font:inherit;font-weight:bold;border:0;border-radius:14px;padding:14px;cursor:pointer}.choice{background:#e5f7eb;color:#174c3c;border:2px solid #c1e6d0}.choice:hover{background:#c9f0d8}.primary{background:#16866c;color:white;box-shadow:0 5px 0 #0d5c4c}.primary:hover{filter:brightness(1.08)}button:disabled{opacity:.78;cursor:default}.feedback{min-height:32px;font-weight:bold;margin:14px 0}.hidden{display:none}.note{font-size:13px;color:#66847b;text-align:center;margin:14px 0 0}
@media(max-width:460px){.answers{grid-template-columns:1fr}.card{padding:16px}.question{font-size:18px}}
</style></head>
<body><div class="app">
<header><div class="icon">🌍 🌱 ♻️</div><h1>مهمة إنقاذ الكوكب</h1><p>اختاري التصرف الصحيح واجمعي نقاط حماية البيئة!</p>
<div class="by">إعداد الطالبة: فاطمه شوعان الريثي<br>الصف: ثاني/5</div></header>
<main>
<div class="stats"><div class="tag">🌟 النقاط: <span id="score">0</span></div><div class="tag">🚩 المهمة: <span id="num">1</span> / 6</div></div>
<section class="card" id="intro"><div class="scene">🌳</div><h2>الكوكب يحتاج مساعدتك!</h2><p class="question">أمامك 6 مواقف بيئية. اختاري الحل الأفضل في كل موقف لتحافظي على الطبيعة.</p><button class="primary" onclick="start()">ابدئي المهمة ▶</button></section>
<section class="card hidden" id="play"><div class="scene" id="scene">🌲</div><h2 id="title">المهمة الأولى</h2><p class="question" id="q"></p><div class="answers" id="answers"></div><div class="feedback" id="feedback" aria-live="polite"></div><button class="primary hidden" id="next" onclick="advance()">كمّلي ←</button></section>
<section class="card hidden" id="end"><div class="scene">🏅🌎</div><h2>أنقذتِ الكوكب!</h2><p class="question" id="result"></p><button class="primary" onclick="again()">إعادة اللعب ↻</button></section>
<p class="note">لعبة توعوية تفاعلية عن حماية البيئة والاستدامة</p>
</main></div>
<script>
const data=[
["🌲","وجدتِ ورقة مرمية في الحديقة، ماذا تفعلين؟",["أتركها مكانها","أضعها في سلة النفايات","أرمي المزيد"],1],
["💧","لاحظتِ صنبور ماء مفتوحاً دون استخدام، ما التصرف الصحيح؟",["أغلقه","أتركه مفتوحاً","أزيد تدفق الماء"],0],
["♻️","لديك علبة قابلة لإعادة التدوير، ماذا تفعلين؟",["أرميها في الشارع","أحرقها","أضعها في حاوية التدوير المناسبة"],2],
["💡","خرجتِ من غرفة، ماذا تفعلين بالمصباح؟",["أتركه مضاءً","أطفئه","أشغل كل المصابيح"],1],
["🌳","كيف نساعد الأشجار على الاستمرار؟",["نقطّع أغصانها","نرمي النفايات حولها","نعتني بها ولا نؤذيها"],2],
["🛍️","ما الخيار الأفضل لتقليل الأكياس البلاستيكية؟",["استخدام حقيبة قابلة لإعادة الاستخدام","أخذ أكياس أكثر","رمي الأكياس في البحر"],0]
];
let i=0,score=0,locked=false;
const $=id=>document.getElementById(id);
function start(){$("intro").classList.add("hidden");$("play").classList.remove("hidden");show()}
function show(){locked=false;const d=data[i];$("num").textContent=i+1;$("scene").textContent=d[0];$("title").textContent="المهمة "+(i+1);$("q").textContent=d[1];$("feedback").textContent="";$("next").classList.add("hidden");$("answers").innerHTML="";
d[2].forEach((a,n)=>{let b=document.createElement("button");b.className="choice";b.textContent=a;b.onclick=()=>answer(n);$("answers").appendChild(b)})}
function answer(n){if(locked)return;locked=true;const d=data[i];[...$("answers").children].forEach((b,k)=>{b.disabled=true;if(k===d[3])b.style.background="#bcebd0"});if(n===d[3]){score+=10;$("feedback").textContent="إجابة صحيحة! +10 نقاط ⭐";$("feedback").style.color="#16804c"}else{$("feedback").textContent="مو مشكلة! الإجابة الصحيحة: "+d[2][d[3]];$("feedback").style.color="#a34d57"}$("score").textContent=score;$("next").textContent=i===data.length-1?"عرض النتيجة 🏆":"المهمة التالية ←";$("next").classList.remove("hidden")}
function advance(){if(!locked)return;if(i<data.length-1){i++;show()}else{$("play").classList.add("hidden");$("end").classList.remove("hidden");$("result").textContent="أحسنتِ! حصلتِ على "+score+" من 60 نقطة! "+(score>=50?"أداء رائع، حامية كوكب متميزة!":"أحسنتِ المحاولة، أعيدي اللعب لتحققي نتيجة أعلى!")}}
function again(){i=0;score=0;$("score").textContent="0";$("num").textContent="1";$("end").classList.add("hidden");$("intro").classList.remove("hidden")}
</script></body></html>
