<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Farmer Direct Market</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f7f6;
}

header {
    background: #2e7d32;
    color: white;
    padding: 15px;
    text-align: center;
}

.container {
    padding: 20px;
}

.card {
    background: white;
    padding: 20px;
    margin: 10px 0;
    border-radius: 10px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

button {
    padding: 10px 15px;
    border: none;
    background: #2e7d32;
    color: white;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #1b5e20;
}

input, select {
    padding: 10px;
    margin: 5px;
    width: 95%;
}

.hidden {
    display: none;
}
</style>
</head>

<body>

<header>
    <h1>🌾 Direct Market Access for Farmers</h1>
</header>

<div class="container">

    <!-- LOGIN SECTION -->
    <div id="loginSection" class="card">
        <h2>Login</h2>
        <select id="role">
            <option value="farmer">Farmer</option>
            <option value="buyer">Buyer</option>
        </select>
        <input type="text" id="username" placeholder="Enter Name">
        <button onclick="login()">Login</button>
    </div>

    <!-- FARMER DASHBOARD -->
    <div id="farmerDashboard" class="hidden">
        <div class="card">
            <h2>👨‍🌾 Farmer Dashboard</h2>
            <input type="text" id="productName" placeholder="Product Name">
            <input type="number" id="productPrice" placeholder="Price (₹)">
            <button onclick="addProduct()">Add Product</button>
        </div>

        <div class="card">
            <h3>Your Products</h3>
            <ul id="farmerProducts"></ul>
        </div>
    </div>

    <!-- BUYER DASHBOARD -->
    <div id="buyerDashboard" class="hidden">
        <div class="card">
            <h2>🛒 Buyer Dashboard</h2>
            <button onclick="getLocation()">Get My Location</button>
            <p id="locationText"></p>
        </div>

        <div class="card">
            <h3>Available Products</h3>
            <ul id="buyerProducts"></ul>
        </div>
    </div>

</div>

<script>

let products = [];

function login() {
    let role = document.getElementById("role").value;
    document.getElementById("loginSection").style.display = "none";

    if (role === "farmer") {
        document.getElementById("farmerDashboard").style.display = "block";
    } else {
        document.getElementById("buyerDashboard").style.display = "block";
        displayProducts();
    }
}

function addProduct() {
    let name = document.getElementById("productName").value;
    let price = document.getElementById("productPrice").value;

    if (name && price) {
        products.push({name, price});
        displayFarmerProducts();
    }
}

function displayFarmerProducts() {
    let list = document.getElementById("farmerProducts");
    list.innerHTML = "";

    products.forEach((p, index) => {
        let li = document.createElement("li");
        li.innerHTML = `${p.name} - ₹${p.price} 
        <button onclick="removeProduct(${index})">Remove</button>`;
        list.appendChild(li);
    });
}

function displayProducts() {
    let list = document.getElementById("buyerProducts");
    list.innerHTML = "";

    products.forEach(p => {
        let li = document.createElement("li");
        li.textContent = `${p.name} - ₹${p.price}`;
        list.appendChild(li);
    });
}

function removeProduct(index) {
    products.splice(index, 1);
    displayFarmerProducts();
}

function getLocation() {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(position => {
            let lat = position.coords.latitude;
            let lon = position.coords.longitude;

            document.getElementById("locationText").innerText =
                `Latitude: ${lat}, Longitude: ${lon} (within 10km range)`;
        });
    } else {
        alert("Geolocation not supported");
    }
}

</script>

</body>
</html>
