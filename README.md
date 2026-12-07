# GAMEZONE-DIAMOND-
GAMEZONE DIAMOND - MLBB Diamonds and Weekly Pass Online Store.
index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GAMEZONE DIAMOND</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1020;color:white;font-family:Arial;padding:18px}
header{text-align:center;padding:20px;color:#00e5ff}
.card{background:#18243a;padding:20px;border-radius:14px;margin:18px 0}
h2{color:#00e5ff}
select,input{width:100%;padding:14px;margin:10px 0;border-radius:8px;border:0}
button{width:100%;padding:14px;background:#00d9ff;border:0;border-radius:8px;font-weight:bold}
.price{font-size:20px;color:#00ffad}
</style>
</head>
<body>
<header>
<h1>💎 GAMEZONE DIAMOND</h1>
<p>MLBB Diamond & Weekly Pass Store</p>
</header>

<div class="card">
<h2>Diamond Packages</h2>
<select id="diamond">
<option value="11">11 Diamonds</option>
<option value="22">22 Diamonds</option>
<option value="56">56 Diamonds</option>
<option value="112">112 Diamonds</option>
<option value="223">223 Diamonds</option>
<option value="336">336 Diamonds</option>
<option value="570">570 Diamonds</option>
<option value="1163">1163 Diamonds</option>
<option value="2398">2398 Diamonds</option>
<option value="5000">5000 Diamonds</option>
<option value="10000">10000 Diamonds</option>
</select>
<p class="price" id="price">₹20</p>
</div>

<div class="card">
<h2>Weekly Pass</h2>
<select id="weekly">
<option value="1">1x Weekly Pass</option>
<option value="2">2x Weekly Pass</option>
<option value="3">3x Weekly Pass</option>
<option value="4">4x Weekly Pass</option>
<option value="5">5x Weekly Pass</option>
<option value="6">6x Weekly Pass</option>
<option value="7">7x Weekly Pass</option>
<option value="8">8x Weekly Pass</option>
<option value="9">9x Weekly Pass</option>
<option value="10">10x Weekly Pass</option>
</select>
<p class="price" id="weeklyPrice">₹160</p>
</div>

<div class="card">
<h2>Order Details</h2>
<input id="player" placeholder="Enter Player ID">
<input id="server" placeholder="Enter Server ID">
<button onclick="order()">Place Order</button>
</div>

<script>
const prices={
11:20,22:30,56:50,112:90,223:170,
336:250,570:410,1163:800,2398:1600,
5000:3300,10000:6500
};

function update(){
let d=document.getElementById("diamond").value;
document.getElementById("price").innerText="₹"+prices[d];
}
document.getElementById("diamond").onchange=update;

document.getElementById("weekly").onchange=function(){
document.getElementById("weeklyPrice").innerText="₹"+(160*this.value);
};

function order(){
let p=document.getElementById("player").value;
let s=document.getElementById("server").value;
if(!p||!s){
alert("Please enter Player ID and Server ID");
return;
}
alert("Your details are ready. Contact the store owner to confirm your order.");
}
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GAMEZONE DIAMOND</title>
<style>
body{margin:0;background:#101827;color:white;font-family:Arial;text-align:center}
header{background:#172b4d;padding:25px}
h1{color:#00e5ff}
.container{padding:18px;max-width:500px;margin:auto}
.card{background:#1c2b40;padding:16px;margin:12px 0;border-radius:12px}
button{background:#00c8ff;border:0;padding:12px 22px;border-radius:8px;font-weight:bold}
input{padding:12px;width:85%;margin:8px;border-radius:7px;border:0}
.price{color:#00ffae;font-weight:bold}
</style>
</head>
<body>
<header>
<h1>GAMEZONE DIAMOND</h1>
<p>MLBB Diamond Store</p>
</header>

<div class="container">
<h2>Player Details</h2>
<input id="player" placeholder="Enter Player ID">
<input id="server" placeholder="Enter Server ID">

<h2>Diamond Price List</h2>

<div id="products"></div>

<h2>Place Your Order</h2>
<button onclick="order()">Order on WhatsApp</button>
</div>

<script>
const products = [
["Weekly Pass",160],
["1x Weekly Pass",160],
["2x Weekly Pass",320],
["3x Weekly Pass",480],
["5x Weekly Pass",800],
["10x Weekly Pass",1600]
];

const diamonds = [
["86 Diamonds",0],
["172 Diamonds",0],
["257 Diamonds",0],
["343 Diamonds",0],
["429 Diamonds",0],
["514 Diamonds",0],
["706 Diamonds",0],
["1050 Diamonds",0],
["1412 Diamonds",0],
["2195 Diamonds",0],
["3688 Diamonds",0],
["5532 Diamonds",0],
["9288 Diamonds",0]
];

const box=document.getElementById("products");

products.forEach(p=>{
box.innerHTML+=`<div class="card">${p[0]}<p class="price">₹${p[1]}</p></div>`;
});

diamonds.forEach(p=>{
box.innerHTML+=`<div class="card">${p[0]}<p>Price: Update soon</p></div>`;
});

function order(){
const id=document.getElementById("player").value;
const server=document.getElementById("server").value;
if(!id||!server){alert("Enter Player ID and Server ID");return;}
alert("Player ID: "+id+"\nServer ID: "+server+"\nPlease contact store owner to confirm order.");
}
</script>
</body>
</html>
