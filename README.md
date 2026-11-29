<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>محل الهوم وير - كاشير</title>
<style>
body{font-family:Arial;background:#fff5f7;margin:0;padding:15px}
h1{text-align:center;color:#d81b60}
.card{background:#fff;border:1px solid #eee;border-radius:12px;padding:12px;margin-bottom:12px}
input,button{width:100%;padding:12px;margin:5px 0;border-radius:10px;border:1px solid #ddd;font-size:16px;box-sizing:border-box}
button{background:#d81b60;color:#fff;border:none;font-weight:bold;cursor:pointer}
button.sec{background:#333}
.item{display:flex;justify-content:space-between;padding:8px;border-bottom:1px solid #eee}
.hidden{display:none}
.total{font-size:22px;font-weight:bold;text-align:center}
</style>
</head>
<body>
<h1>👗 محل الهوم وير</h1>

<div id="login" class="card">
<h2>دخول المحل</h2>
<input id="pass" type="password" placeholder="اكتب رمز الدخول">
<button onclick="doLogin()">دخول</button>
<p>الرمز الافتراضي: 1234</p>
</div>

<div id="app" class="hidden">
<div class="card">
<h2>🛒 كاشير</h2>
<input id="pname" placeholder="اسم القطعة - مثال: بيجامة">
<input id="pprice" type="number" placeholder="السعر">
<button onclick="addToCart()">أضف للفاتورة +</button>
<div id="cart"></div>
<div class="total" id="total">الإجمالي: 0 جنيه</div>
<button onclick="sell()">بيع و طباعة الفاتورة ✅</button>
<button class="sec" onclick="clearCart()">مسح الفاتورة</button>
</div>

<div class="card">
<h2>📊 تقفيل اليوم</h2>
<div id="report">مبيعات اليوم: 0 جنيه<br>عدد الفواتير: 0</div>
<button onclick="resetDay()">تصفير تقفيل اليوم</button>
</div>

<div class="card">
<h2>🔑 تغيير الباسورد</h2>
<input id="newpass" type="password" placeholder="الباسورد الجديد">
<button onclick="changePass()">تغيير</button>
<button class="sec" onclick="logout()">خروج</button>
</div>
</div>

<script>
let cart=[]; let pass=localStorage.getItem('shop_pass')||'1234';
let sales=JSON.parse(localStorage.getItem('shop_sales')||'[]');
function doLogin(){ if(document.getElementById('pass').value==pass){ document.getElementById('login').classList.add('hidden'); document.getElementById('app').classList.remove('hidden'); updateReport(); } else
