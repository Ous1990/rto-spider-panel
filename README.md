
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RTO SPIDER WEB EA</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:14px;background:#050505;color:white;font-family:Arial,sans-serif}
main{max-width:600px;margin:auto;background:#101010;border:1px solid #333;border-radius:16px;padding:16px}
h2,h3{text-align:center;color:#00e5ff}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:14px 0}
.item{background:#202020;border:1px solid #383838;border-radius:9px;padding:14px 6px;text-align:center}
.value{display:block;color:#00e5ff;font-size:22px;margin-top:8px}
button,.btn{display:block;border:0;border-radius:8px;padding:14px 6px;color:white;font-size:15px;font-weight:bold;text-align:center;text-decoration:none;cursor:pointer}
.blue{background:#0878db}.green{background:#079b54}
.red{background:#c62828}.orange{background:#b66b00}
.purple{background:#7139c6}
label{display:block;margin:12px 0}
input{width:100%;padding:10px;background:#222;color:white;border:1px solid #555;border-radius:7px;font-size:16px}
table{width:100%;border-collapse:collapse;text-align:center}
td,th{padding:5px}
small{color:#aaa}
section{display:none}
section:target{display:block}
#home{display:block}
section:target ~ #home{display:none}
</style>
</head>
<body>
<main>
<h2>🕷 RTO SPIDER WEB EA</h2>

<section id="settings">
<h3>⚙ إعدادات الشبكة</h3>
<form id="settingsForm">
<label>عدد أوامر BUY
<input id="buy" type="number" min="1" value="34" required></label>
<label>عدد أوامر SELL
<input id="sell" type="number" min="1" value="34" required></label>
<label>المسافة بالنقاط
<input id="distance" type="number" min="1" value="300" required></label>
<h3>جدول اللوت المشترك</h3>
<table>
<thead><tr><th>المرحلة</th><th>العدد</th><th>اللوت</th></tr></thead>
<tbody>
<tr><td>1</td><td><input class="count" type="number" min="1" value="6" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.01" required></td></tr>
<tr><td>2</td><td><input class="count" type="number" min="1" value="4" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.03" required></td></tr>
<tr><td>3</td><td><input class="count" type="number" min="1" value="4" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.06" required></td></tr>
<tr><td>4</td><td><input class="count" type="number" min="1" value="4" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.09" required></td></tr>
<tr><td>5</td><td><input class="count" type="number" min="1" value="4" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.12" required></td></tr>
<tr><td>6</td><td><input class="count" type="number" min="1" value="4" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.15" required></td></tr>
<tr><td>7</td><td><input class="count" type="number" min="1" value="4" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.18" required></td></tr>
<tr><td>8</td><td><input class="count" type="number" min="1" value="4" required></td><td><input class="lot" type="number" min="0.01" step="0.01" value="0.20" required></td></tr>
</tbody>
</table>
<p id="total"></p>
<small>مجموع المراحل يجب أن يساوي عدد الأوامر لكل اتجاه.</small>
<div class="grid">
<button class="green" type="submit">حفظ</button>
<a class="btn blue" href="#home">رجوع</a>
</div>
<p id="message" role="status"></p>
</form>
</section>

<section id="home">
<p style="text-align:center;color:#00ff75">● عرض تجريبي</p>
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
<div class="grid">
<button class="green" onclick="demo()">▶ تشغيل</button>
<button class="red" onclick="demo()">■ إيقاف</button>
<button class="blue" onclick="demo()">📊 الصفقات</button>
<a class="btn orange" href="#settings">⚙ الإعدادات</a>
<button class="purple" onclick="demo()">📈 الإحصائيات</button>
<button class="blue" onclick="location.reload()">🔄 تحديث</button>
</div>
<p id="demoMsg"></p>
</section>
</main>
<script>
const form=document.getElementById("settingsForm");
const counts=Array.from(document.querySelectorAll(".count"));
const lots=Array.from(document.querySelectorAll(".lot"));
const fields=["buy","sell","distance"].map(id=>document.getElementById(id));
const msg=document.getElementById("message");
function update(){
 const n=counts.reduce((a,b)=>a+Number(b.value),0);
 document.getElementById("total").textContent="مجموع الأوامر لكل اتجاه: "+n;
}
try{
 const d=JSON.parse(localStorage.getItem("rto-settings"));
 if(d && d.fields.length===3 && d.counts.length===8 && d.lots.length===8){
 fields.forEach((x,i)=>x.value=d.fields[i]);
 counts.forEach((x,i)=>x.value=d.counts[i]);
 lots.forEach((x,i)=>x.value=d.lots[i]);
 }
}catch(e){}
update();
form.addEventListener("input",update);
form.addEventListener("submit",e=>{
 e.preventDefault();
 const n=counts.reduce((a,b)=>a+Number(b.value),0);
 if(n!==Number(fields[0].value)||n!==Number(fields[1].value)){
 msg.textContent="راجع عدد الأوامر ومجموع المراحل.";
 return;
 }
 try{
 localStorage.setItem("rto-settings",JSON.stringify({
 fields:fields.map(x=>x.value),
 counts:counts.map(x=>x.value),
 lots:lots.map(x=>x.value)
 }));
 msg.textContent="تم حفظ الإعدادات محلياً.";
 }catch(e){msg.textContent="تعذر الحفظ على هذا الجهاز.";}
});
function demo(){
 document.getElementById("demoMsg").textContent="هذا الزر تجريبي وغير مرتبط بالتداول.";
}
</script>
</body>
</html>
