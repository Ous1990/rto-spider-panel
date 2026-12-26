
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RTO SPIDER WEB EA</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:14px;background:#050505;color:white;font-family:Arial,sans-serif}
main{max-width:600px;margin:auto;background:#101010;border:1px solid #333;border-radius:15px;padding:16px}
h2,h3{text-align:center;color:#00e5ff}
.status{text-align:center;color:#00ff75;background:#17251d;padding:12px;border-radius:9px}
.grid,.buttons{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px}
.item{background:#202020;border:1px solid #383838;border-radius:9px;padding:14px 6px;text-align:center}
.value{display:block;font-size:22px;color:#00e5ff;margin-top:8px}
button{border:0;border-radius:8px;padding:14px 6px;color:white;font-weight:bold;font-size:15px;cursor:pointer}
.blue{background:#0878db}.green{background:#079b54}.red{background:#c62828}
.orange{background:#b66b00}.purple{background:#7139c6}
label{display:block;margin:12px 0}
input{width:100%;padding:10px;background:#222;color:white;border:1px solid #555;border-radius:7px;font-size:16px}
table{width:100%;border-collapse:collapse;text-align:center}
td,th{padding:5px}
small{color:#aaa}
[hidden]{display:none!important}
</style>
</head>
<body>
<main>
<h2>🕷 RTO SPIDER WEB EA</h2>
<section id="home">
<div class="status">● DEMO — عرض تجريبي</div>
<div class="grid">
<div class="item">رصيد الحساب<span class="value">$0.00</span></div>
<div class="item">صافي الربح<span class="value">$0.00</span></div>
<div class="item">BUY<span class="value">00</span></div>
<div class="item">SELL<span class="value">00</span></div>
<div class="item">اللوت الإجمالي<span class="value">0.00</span></div>
<div class="item">الأوامر المعلقة<span class="value">00</span></div>
<div class="item">ربح اليوم<span class="value">$0.00</span></div>
<div class="item">ربح الأسبوع<span class="value">$0.00</span></div>
</div>
<div class="buttons">
<button class="green" onclick="demo()">▶ تشغيل</button>
<button class="red" onclick="demo()">■ إيقاف</button>
<button class="blue" onclick="demo()">📊 الصفقات</button>
<button class="orange" onclick="page('settings')">⚙ الإعدادات</button>
<button class="purple" onclick="demo()">📈 الإحصائيات</button>
<button class="blue" onclick="location.reload()">🔄 تحديث</button>
</div>
</section>
<section id="settings" hidden>
<h3>⚙ إعدادات الشبكة</h3>
<form id="form">
<label>عدد أوامر BUY
<input id="buy" type="number" min="1" required></label>
<label>عدد أوامر SELL
<input id="sell" type="number" min="1" required></label>
<label>المسافة بين الأوامر بالنقاط
<input id="distance" type="number" min="1" required></label>
<h3>جدول اللوت</h3>
<table>
<thead><tr><th>المرحلة</th><th>العدد</th><th>اللوت</th></tr></thead>
<tbody id="tiers"></tbody>
</table>
<p id="total"></p>
<small>هذا الجدول مشترك للشراء والبيع في نسخة العرض.</small>
<div class="buttons">
<button class="green" type="submit">حفظ</button>
<button class="blue" type="button" onclick="page('home')">رجوع</button>
</div>
</form>
</section>
<p id="msg" role="status"></p>
</main>
<script>
const $=id=>document.getElementById(id);
const defaults={
 buy:34,sell:34,distance:300,
 counts:[6,4,4,4,4,4,4,4],
 lots:[0.01,0.03,0.06,0.09,0.12,0.15,0.18,0.20]
};
let data=defaults;
try{data=JSON.parse(localStorage.getItem('rto-settings'))||defaults}catch(e){}
function page(name){
 $('home').hidden=name!=='home';
 $('settings').hidden=name!=='settings';
 $('msg').textContent='';
 if(name==='settings')load();
}
function load(){
 ['buy','sell','distance'].forEach(k=>$(k).value=data[k]);
 $('tiers').innerHTML=data.counts.map((n,i)=>
 `<tr><td>${i+1}</td><td><input aria-label="عدد المرحلة ${i+1}" class="count" type="number" min="1" required value="${n}"></td><td><input aria-label="لوت المرحلة ${i+1}" class="lot" type="number" min="0.01" step="0.01" required value="${data.lots[i]}"></td></tr>`
 ).join('');
 update();
}
function values(cls){return Array.from(document.querySelectorAll('.'+cls),el=>Number(el.value))}
function update(){
 const n=values('count').reduce((a,b)=>a+b,0);
 $('total').textContent='مجموع مستويات اللوت لكل اتجاه: '+n;
}
$('tiers').addEventListener('input',update);
$('form').onsubmit=e=>{
 e.preventDefault();
 const next={buy:+$('buy').value,sell:+$('sell').value,distance:+$('distance').value,counts:values('count'),lots:values('lot')};
 const n=next.counts.reduce((a,b)=>a+b,0);
 if(n!==next.buy||n!==next.sell){
 $('msg').textContent='في هذا الجدول المشترك يجب أن يساوي مجموع المراحل عدد الأوامر لكل اتجاه.';
 return;
 }
 try{
 localStorage.setItem('rto-settings',JSON.stringify(next));
 data=next;page('home');$('msg').textContent='تم حفظ الإعدادات محلياً.';
 }catch(e){$('msg').textContent='تعذر الحفظ على هذا الجهاز.'}
};
function demo(){$('msg').textContent='هذا الزر تجريبي وغير مرتبط بالتداول.'}
</script>
</body>
</html>
