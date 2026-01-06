body {
  font-family: Arial;
  padding: 20px;
}

.products {
  display: flex;
  gap: 20px;
}

.product {
  border: 1px solid #ccc;
  padding: 15px;
  width: 200px;
}
button {
  background: green;
  color: white;
  border: none;
  padding: 8px;
  cursor: pointer;
}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Shop</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<h1>🛒 My E-commerce Shop</h1>

<div class="products">
  <div class="product">
    <h3>Rice 25kg</h3>
    <p>Price: 1500৳</p>
    <button onclick="addToCart('Rice 25kg',1500)">Add to Cart</button>
  </div>

  <div class="product">
    <h3>Rice 50kg</h3>
    <p>Price: 2900৳</p>
    <button onclick="addToCart('Rice 50kg',2900)">Add to Cart</button>
  </div>
</div>

<h2>🧺 Cart</h2>
<ul id="cart"></ul>
<h3 id="total">Total: 0৳</h3>

<script src="script.js"></script>
</body>
</html>
let total = 0;

function addToCart(name, price) {
  const cart = document.getElementById("cart");
  const li = document.createElement("li");
  li.innerText = name + " - " + price + "৳";
  cart.appendChild(li);

  total += price;
  document.getElementById("total").innerText = "Total: " + total + "৳";
}

