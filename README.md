
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RTO SPIDER WEB EA</title>
<style>
*{box-sizing:border-box}
body{background:#050505;color:white;font-family:Arial,sans-serif;padding:14px;margin:0}
main{max-width:600px;margin:auto;background:#111;padding:16px;border-radius:16px}
h2,h3{text-align:center;color:#00e5ff}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:14px 0}
.item{background:#222;padding:14px 5px;border-radius:9px;text-align:center}
b{display:block;color:#00e5ff;font-size:22px;margin-top:8px}
button{border:0;border-radius:8px;padding:14px 6px;color:white;font-size:15px;font-weight:bold;cursor:pointer}
.green{background:#079b54}.red{background:#c62828}
.blue{background:#0878db}.orange{background:#b66b00}
.purple{background:#7139c6}
label{display:block;margin:12px 0}
input{width:100%;padding:10px;background:#222;color:white;border:1px solid #555;border-radius:7px;font-size:16px}
table{width:100%;text-align:center;border-spacing:5px}
</style>
</head>
<body>
<main>
<h2>🕷 RTO SPIDER WEB EA</h2>
<div id="home">
<p style="text-align:center;color:#00ff75">● عرض تجريبي</p>
<div class="grid">
<div class="item">رصيد الحساب<b>$0.00</b></div>
<div class="item">صافي الربح<b>$0.00</b></div>
<div class="item">BUY<b>00</b></div>
<div class="item">SELL<b>00</b></div>
<div class="item">اللوت الإجمالي<b>0.00</b></div>
<div class="item">الأوامر المعلقة<b>00</b></div>
<div class="item">ربح اليوم<b>$0.00</b></div>
<div class="item">ربح الأسبوع<b>$0.00</b></div>
</div>
<div class="grid">
<button class="green" onclick="demo()">▶ تشغيل</button>
<button class="red" onclick="demo()">■ إيقاف</button>
<button class="blue" onclick="demo()">📊 الصفقات</button>
<button class="orange" onclick="openSettings()">⚙ الإعدادات</button>
<button class="purple" onclick="demo()">📈 الإحصائيات</button>
<button class="blue" onclick="location.reload()">🔄 تحديث</button>
</div>
<p id="notice"></p>
</div>
<div id="settings" hidden>
<h3>⚙ إعدادات الشبكة</h3>
<label>عدد BUY<input id="buy" type="number" min="1" value="34"></label>
<label>عدد SELL<input id="sell" type="number" min="1" value="34"></label>
<label>المسافة بالنقاط<input id="distance" type="number" min="1" value="300"></label>
<h3>جدول اللوت</h3>
<table>
<thead><tr><th>المرحلة</th><th>العدد</th><th>اللوت</th></tr></thead>
<tbody id="tiers"></tbody>
</table>
<div class="grid">
<button class="green" onclick="saveSettings()">حفظ محلي</button>
<button class="blue" onclick="goHome()">رجوع</button>
</div>
<p id="message"></p>
</div>
</main>
<script>
const el=id=>document.getElementById(id);
const lots=[0.01,0.03,0.06,0.09,0.12,0.15,0.18,0.20];
el("tiers").innerHTML=lots.map((v,i)=>
`<tr><td>${i+1}</td><td><input type="number" min="1" value="${i===0?6:4}"></td><td><input type="number" min="0.01" step="0.01" value="${v.toFixed(2)}"></td></tr>`).join("");
const fields=Array.from(document.querySelectorAll("#settings input"));
try{
const saved=JSON.parse(localStorage.getItem("rto-panel"));
if(Array.isArray(saved)&&saved.length===fields.length)
fields.forEach((x,i)=>x.value=saved[i]);
}catch(e){}
function openSettings(){
el("home").hidden=true;
el("settings").hidden=false;
window.scrollTo(0,0);
}
function goHome(){
el("settings").hidden=true;
el("home").hidden=false;
window.scrollTo(0,0);
}
function saveSettings(){
if(fields.some(x=>!x.reportValidity()))return;
try{
localStorage.setItem("rto-panel",JSON.stringify(fields.map(x=>x.value)));
el("message").textContent="تم الحفظ محلياً";
}catch(e){el("message").textContent="تعذر الحفظ";}
}
function demo(){el("notice").textContent="هذا الزر تجريبي وغير مرتبط بالتداول."}
</script>
</body>
</html>
