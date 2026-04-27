<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>abo wanous 3d</title>

<style>
body {
  margin:0;
  font-family: Arial;
  background:#0a0a0f;
  color:white;
  text-align:center;
}

/* Header */
.header img { width:90px; }
.header { padding:20px; }

/* Countdown */
.timer {
  background:red;
  padding:10px;
  font-weight:bold;
}

/* Products */
.product {
  background:#1e1e2c;
  margin:15px;
  padding:15px;
  border-radius:15px;
  display:inline-block;
  width:230px;
  position:relative;
}

.product img { width:100%; border-radius:10px; }

.old-price {
  text-decoration: line-through;
  color: gray;
}

.new-price {
  color:#00e676;
  font-size:18px;
  font-weight:bold;
}

/* Badge */
.badge {
  position:absolute;
  top:10px;
  left:10px;
  background:gold;
  color:black;
  padding:5px;
  border-radius:5px;
  font-size:12px;
}

/* Quantity */
.qty {
  display:flex;
  justify-content:center;
  gap:10px;
  margin-top:10px;
}

.qty button {
  padding:5px 10px;
}

/* Button */
.buy-btn {
  margin-top:10px;
  padding:10px;
  width:100%;
  background:#25D366;
  border:none;
  border-radius:10px;
  color:white;
  cursor:pointer;
}

/* Form */
.form {
  margin-top:30px;
}

.form input {
  width:80%;
  padding:10px;
  margin:5px;
  border-radius:10px;
  border:none;
}

/* WhatsApp */
.whatsapp {
  position:fixed;
  bottom:20px;
  right:20px;
  background:#25D366;
  padding:15px;
  border-radius:50%;
}
</style>
</head>

<body>

<!-- Header -->
<div class="header">
  <img src="logo.png">
  <h1>abo wanous 3d</h1>
</div>

<!-- Timer -->
<div class="timer">
⏳ العرض ينتهي خلال: <span id="countdown"></span>
</div>

<!-- Products -->

<div class="product">
  <span class="badge">الأكثر مبيعاً</span>
  <img src="visa.jpg">
  <h3>السماعة الفيزا</h3>
  <div class="old-price">3000 جنيه</div>
  <div class="new-price">2600 جنيه</div>

  <div class="qty">
    <button onclick="changeQty('p1', -1)">-</button>
    <span id="p1">1</span>
    <button onclick="changeQty('p1', 1)">+</button>
  </div>

  <button class="buy-btn" onclick="selectProduct('السماعة الفيزا',2600,'p1')">شراء</button>
</div>

<div class="product">
  <img src="card.jpg">
  <h3>الفيزا المعدلة</h3>
  <div class="new-price">3100 جنيه</div>

  <div class="qty">
    <button onclick="changeQty('p2', -1)">-</button>
    <span id="p2">1</span>
    <button onclick="changeQty('p2', 1)">+</button>
  </div>

  <button class="buy-btn" onclick="selectProduct('الفيزا المعدلة',3100,'p2')">شراء</button>
</div>

<div class="product">
  <img src="mini.jpg">
  <h3>السماعة الميني المعدلة</h3>
  <div class="new-price">3500 جنيه</div>

  <div class="qty">
    <button onclick="changeQty('p3', -1)">-</button>
    <span id="p3">1</span>
    <button onclick="changeQty('p3', 1)">+</button>
  </div>

  <button class="buy-btn" onclick="selectProduct('السماعة الميني',3500,'p3')">شراء</button>
</div>

<div class="product">
  <img src="camera.jpg">
  <h3>كاميرا 4K</h3>
  <div class="new-price">8500 جنيه</div>

  <div class="qty">
    <button onclick="changeQty('p4', -1)">-</button>
    <span id="p4">1</span>
    <button onclick="changeQty('p4', 1)">+</button>
  </div>

  <button class="buy-btn" onclick="selectProduct('كاميرا 4K',8500,'p4')">شراء</button>
</div>

<!-- Form -->
<div class="form">
  <h2>بياناتك</h2>
  <input type="text" id="name" placeholder="اسمك"><br>
  <input type="text" id="phone" placeholder="رقمك"><br>
  <input type="text" id="address" placeholder="عنوانك"><br>

  <button class="buy-btn" onclick="sendOrder()">تأكيد الطلب</button>
</div>

<!-- WhatsApp -->
<a href="https://wa.me/201XXXXXXXXX" class="whatsapp">💬</a>

<script>
let selectedProduct = "";
let selectedPrice = 0;
let selectedQty = 1;

function changeQty(id, val) {
  let el = document.getElementById(id);
  let num = parseInt(el.innerText);
  num += val;
  if(num < 1) num = 1;
  el.innerText = num;
}

function selectProduct(name, price, id) {
  selectedProduct = name;
  selectedPrice = price;
  selectedQty = document.getElementById(id).innerText;
  alert("تم اختيار المنتج 👍");
}

function sendOrder() {
  let name = document.getElementById("name").value;
  let phone = document.getElementById("phone").value;
  let address = document.getElementById("address").value;

  let total = selectedPrice * selectedQty;

  let msg =
  "طلب جديد 🔥\n" +
  "الاسم: " + name + "\n" +
  "الرقم: " + phone + "\n" +
  "العنوان: " + address + "\n" +
  "المنتج: " + selectedProduct + "\n" +
  "الكمية: " + selectedQty + "\n" +
  "الإجمالي: " + total + " جنيه";

  let url = "https://wa.me/201XXXXXXXXX?text=" + encodeURIComponent(msg);

  window.open(url);
}

// Countdown
let time = 3600;
setInterval(() => {
  let m = Math.floor(time / 60);
  let s = time % 60;
  document.getElementById("countdown").innerText = m + ":" + s;
  time--;
}, 1000);
</script>

</body>
</html>
