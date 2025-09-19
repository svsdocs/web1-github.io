<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flipkart - E-commerce</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Header Section -->
    <header class="header">
        <div class="logo">
            <img src="flipkart-logo.png" alt="Flipkart Logo">
        </div>
        <div class="search-bar">
            <input type="text" placeholder="Search for products, brands, and more">
            <button>Search</button>
        </div>
        <div class="user-actions">
            <button>Login</button>
            <button>Cart</button>
        </div>
    </header>

    <!-- Product Section -->
    <section class="product-section">
        <h2>Popular Products</h2>
        <div class="product-container">
            <!-- Product Card -->
            <div class="product-card">
                <img src="product1.jpg" alt="Product 1">
                <h3>Product 1</h3>
                <p>$199</p>
                <button>Add to Cart</button>
            </div>
            <!-- Product Card -->
            <div class="product-card">
                <img src="product2.jpg" alt="Product 2">
                <h3>Product 2</h3>
                <p>$299</p>
                <button>Add to Cart</button>
            </div>
            <!-- More products can be added similarly -->
        </div>
    </section>

    body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
}

header {
    background-color: #2874f0;
    color: white;
    padding: 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header .logo img {
    height: 40px;
}

.search-bar input {
    padding: 10px;
    width: 300px;
    border: none;
    border-radius: 4px;
}

.search-bar button {
    padding: 10px;
    background-color: #ffbb00;
    border: none;
    cursor: pointer;
    border-radius: 4px;
}

.search-bar button:hover {
    background-color: #f0a500;
}

header .user-actions button {
    padding: 10px;
    background-color: #ffbb00;
    border: none;
    cursor: pointer;
    border-radius: 4px;
    margin-left: 10px;
}

header .user-actions button:hover {
    background-color: #f0a500;
}

.product-section {
    padding: 20px;
    text-align: center;
}

.product-container {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.product-card {
    background-color: white;
    padding: 15px;
    border-radius: 8px;
    width: 200px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    text-align: center;
}

.product-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 8px;
}

.product-card h3 {
    margin: 10px 0;
    font-size: 1.2em;
}

.product-card p {
    color: green;
    font-weight: bold;
}

.product-card button {
    padding: 10px;
    background-color: #2874f0;
    border: none;
    color: white;
    cursor: pointer;
    border-radius: 4px;
}

.product-card button:hover {
    background-color: #1a5bb8;
}

footer {
    background-color: #2874f0;
    color: white;
    text-align: center;
    padding: 10px;
    position: fixed;
    bottom: 0;
    width: 100%;
}

    <!-- Footer Section -->
    <footer class="footer">
        <p>&copy; 2025 Flipkart</p>
    </footer>
</body>
</html>
