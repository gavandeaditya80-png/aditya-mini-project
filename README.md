<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ADITYA ELECTRONICS</title>

<style>
body{font-family:Arial;margin:0;background:#67817a}

/* DARK MODE */
.dark{
  background:#121212;
  color:white;
}
.dark .product{
  background:#1e1e1e;
  color:white;
}
.dark #cartPage{
  background:#222;
}
.dark .navbar{
  background:#000;
}

/* NAV */
.navbar{
  background:#131921;
  color:rgb(241, 233, 233);
  padding:15px;
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.search-box input{padding:8px;width:200px}

/* PRODUCTS */
.container{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(250px,1fr));
  gap:20px;
  padding:20px;
}

.product{
  background:white;
  padding:15px;
  border-radius:10px;
  text-align:center;
}

.product img{
  width:100%;
  height:180px;
  object-fit:contain;
}

button{
  padding:10px;
  cursor:pointer;
  margin-top:5px;
}

/* CART */
#cartPage{
  display:none;
  position:fixed;
  right:0;
  top:0;
  width:300px;
  height:100%;
  background:rgb(255, 255, 255);
  padding:20px;
}

.cart-item{
  border-bottom:1px solid #ccc;
  padding:10px 0;
}
</style>
</head>

<body id="mainBody">

<div class="navbar">
  <h2>⚡ ADITYA ELECTRONICS </h2>

  <div class="search-box">
    <input type="text" id="search" placeholder="Search..." onkeyup="searchProduct()">
  </div>

  <div style="display:flex; gap:10px; align-items:center;">
    <button onclick="toggleDark()">🌙</button>
    <div onclick="openCart()" style="cursor:pointer">
      🛒 <span id="count">0</span>
    </div>
  </div>
</div>

<div class="container" id="products"></div>

<div id="cartPage">
  <h2>Cart</h2>
  <div id="cartItems"></div>
  <h3>Total: ₹<span id="total">0</span></h3>
  <button onclick="closeCart()">Close</button>
</div>

<script>

// DARK MODE FUNCTION
function toggleDark(){
  document.getElementById("mainBody").classList.toggle("dark");
}

// ✅ 10 PRODUCTS WITH REAL IMAGES
const products = [
{id:1,name:"iPhone 15 Pro",price:129900,img:"https://m.media-amazon.com/images/I/81CgtwSII3L._SL1500_.jpg"},
{id:2,name:"Samsung S24 Ultra",price:115000,img:"https://m.media-amazon.com/images/I/71HUnJvHsbL._SL1500_.jpg"},
{id:4,name:"OnePlus 12",price:64999,img:"https://m.media-amazon.com/images/I/71XNeka-BRL._SL1500_.jpg"},
{id:5,name:"MacBook Air M3",price:114900,img:"https://m.media-amazon.com/images/I/71f5Eu5lJSL._SL1500_.jpg"},
{id:6,name:"ASUS ROG Laptop",price:145000,img:"https://m.media-amazon.com/images/I/81vDZyJQ-4L._SL1500_.jpg"},
{id:7,name:"Sony WH-1000XM5",price:28000,img:"https://m.media-amazon.com/images/I/61vJtKbAssL._SL1500_.jpg"},
{id:8,name:"Apple Watch Series 9",price:41000,img:"https://m.media-amazon.com/images/I/71d7rfSl0wL._SL1500_.jpg"},
{id:9,name:"Lenovo IdeaPad Slim 5",price:75000,img:"https://m.media-amazon.com/images/I/71f5Eu5lJSL._SL1500_.jpg"},
{id:10,name:"Acer Aspire 7 Gaming",price:62000,img:"https://m.media-amazon.com/images/I/71S8U9VzLTL._SL1500_.jpg"},
{id:11,name:"Samsung Galaxy S24 FE",price:60000,
img:"https://m.media-amazon.com/images/I/71HUnJvHsbL._SL1500_.jpg"}
];

let cart=[];

// RENDER PRODUCTS
function renderProducts(data=products){
  document.getElementById("products").innerHTML =
    data.map(p=>`
      <div class="product">
        <img src="${p.img}">
        <h3>${p.name}</h3>
        <p>₹${p.price}</p>
        <button onclick="addToCart(${p.id})">Add to Cart</button>
      </div>
    `).join('');
}

// ADD TO CART
function addToCart(id){
  cart.push(products.find(p=>p.id===id));
  document.getElementById("count").innerText=cart.length;
  updateCart();
}

// REMOVE ITEM ❌
function removeFromCart(index){
  cart.splice(index,1);
  document.getElementById("count").innerText=cart.length;
  updateCart();
}

// UPDATE CART UI
function updateCart(){
  let total=0;

  document.getElementById("cartItems").innerHTML =
    cart.map((item,i)=>{
      total+=item.price;
      return `
      <div class="cart-item">
        ${item.name} - ₹${item.price}
        <br>
        <button onclick="removeFromCart(${i})">❌ Remove</button>
      </div>`;
    }).join('');

  document.getElementById("total").innerText=total;
}

// SEARCH
function searchProduct(){
  let val=document.getElementById("search").value.toLowerCase();
  let filtered = products.filter(p=>p.name.toLowerCase().includes(val));
  renderProducts(filtered);
}

// CART OPEN CLOSE
function openCart(){document.getElementById("cartPage").style.display="block";}
function closeCart(){document.getElementById("cartPage").style.display="none";}

renderProducts();

</script>
</body>
</html>
