<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width, initial-scale=1">
<title>RTO SPIDER WEB EA</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;background:#090b10;color:#fff;
  font-family:Arial,sans-serif;padding:16px
}
main{max-width:520px;margin:auto}
h1{text-align:center;color:#f6c453;font-size:24px}
p{color:#aab4c4}
.panel{
  background:#151923;border:1px solid #303746;
  border-radius:16px;padding:16px;margin:14px 0
}
button{
  width:100%;border:0;border-radius:12px;
  padding:15px;font-size:17px;font-weight:bold;
  color:white;margin:6px 0;cursor:pointer
}
.orange{background:#e88919}
.green{background:#138a55}
.red{background:#c43e4c}
.blue{background:#2463c9}
.gray{background:#41495a}
.stats{
  display:grid;grid-template-columns:1fr 1fr;gap:10px
}
.stat{
  background:#202633;border-radius:12px;
  padding:14px;text-align:center
}
.buy{color:#40e68b}
.sell{color:#ff6376}
strong{display:block;font-size:24px;margin:8px}
label{display:block;margin:12px 0 5px}
input{
  width:100%;background:#242b39;color:white;
  border:1px solid #495367;border-radius:8px;
  padding:10px;font-size:17px
}
[hidden]{display:none!important}
#msg{text-align:center;color:#63e5a0}
</style>
</head>
<body>
<main>
<h1>RTO SPIDER WEB EA</h1>

<section id="home">
  <div class="panel">
    <p>وضع اللوحة: تجريبي</p>
    <div class="stats">
      <div class="stat buy">
        BUY<strong id="buyCount">34</strong>
      </div>
      <div class="stat sell">
        SELL<strong id="sellCount">34</strong>
      </div>
    </div>
    <p>المسافة: <span id="distance">300</span> نقطة</p>
  </div>
  <details style="grid-column:1/-1">
  <summary class="orange"
    style="padding:14px;border-radius:8px;cursor:pointer">
    ⚙ الإعدادات
  </summary>
  <p>عدد BUY: 34</p>
  <p>عدد SELL: 34</p>
  <p>المسافة: 300 نقطة</p>
</details>
    onclick="showSettings()">⚙ الإعدادات</button>
</section>

<section id="settings" hidden>
  <div class="panel">
    <h2>إعدادات الشبكة</h2>
    <form id="config">
      <label>عدد BUY</label>
      <input id="b" type="number" min="1" value="34" required>
      <label>عدد SELL</label>
      <input id="s" type="number" min="1" value="34" required>
      <label>المسافة بالنقاط</label>
      <input id="d" type="number" min="1" value="300" required>
      <h3>مستويات اللوت</h3>
      <div id="tiers"></div>
      <button class="green" type="submit">حفظ الإعدادات</button>
    </form>
    <button class="gray" type="button"
      onclick="showHome()">العودة للوحة</button>
  </div>
</section>
<p id="msg" role="status"></p>
</main>
<script>
const $=id=>document.getElementById(id);
const counts=[6,4,4,4,4,4,4,4];
const lots=[0.01,0.03,0.06,0.09,0.12,0.15,0.18,0.20];
const key="rto_spider_settings_v1";

counts.forEach((n,i)=>{
  const div=document.createElement("div");
  div.className="panel";
  div.innerHTML=`
    <label>المستوى ${i+1} - عدد الصفقات</label>
    <input id="n${i}" type="number" min="0"
      value="${n}" required>
    <label>حجم اللوت</label>
    <input id="l${i}" type="number" min="0.01"
      step="0.01" value="${lots[i]}" required>`;
  $("tiers").appendChild(div);
});

function showSettings(){
  $("home").hidden=true;
  $("settings").hidden=false;
  $("msg").textContent="";
  window.scrollTo(0,0);
}
function showHome(){
  $("settings").hidden=true;
  $("home").hidden=false;
  window.scrollTo(0,0);
}
function display(v){
  $("b").value=v.b;
  $("s").value=v.s;
  $("d").value=v.d;
  $("buyCount").textContent=v.b;
  $("sellCount").textContent=v.s;
  $("distance").textContent=v.d;
  v.tiers.forEach((t,i)=>{
    $("n"+i).value=t.n;
    $("l"+i).value=t.l;
  });
}
try{
  const saved=JSON.parse(localStorage.getItem(key));
  if(saved && saved.tiers.length===8) display(saved);
}catch(e){}

$("config").addEventListener("submit",e=>{
  e.preventDefault();
  const v={
    b:Number($("b").value),
    s:Number($("s").value),
    d:Number($("d").value),
    tiers:counts.map((_,i)=>({
      n:Number($("n"+i).value),
      l:Number($("l"+i).value)
    }))
  };
  display(v);
  showHome();
  try{
    localStorage.setItem(key,JSON.stringify(v));
    $("msg").textContent="تم حفظ الإعدادات ✓";
  }catch(e){
    $("msg").textContent="تعذر الحفظ الدائم على هذا الجهاز";
  }
});
</script>
</body>
</html>
