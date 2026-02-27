<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sidhi Sweets - Best Sweets & Fast Food</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Hind:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <!-- Header Section -->
    <header>
        <div class="logo">
            <i class="fas fa-cookie-bite"></i>
            <h1>Sidhi Sweets</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#sweets">Sweets</a></li>
                <li><a href="#breakfast">Breakfast</a></li>
                <li><a href="#fastfood">Fast Food</a></li>
                <li><a href="#admin">Add Items</a></li>
            </ul>
        </nav>
        <div class="cart-icon" onclick="showCart()">
            <i class="fas fa-shopping-cart"></i>
            <span id="cart-count">0</span>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h2>Welcome to Sidhi Sweets</h2>
            <p>Sabse Best Sweets, Breakfast aur Fast Food Yahan Milte Hain!</p>
            <button onclick="scrollToMenu()">Menu Dekhein</button>
        </div>
    </section>

    <!-- Admin Panel - Add Items -->
    <section id="admin" class="admin-section">
        <h2><i class="fas fa-plus-circle"></i> Naye Items Add Karein</h2>
        <div class="admin-form">
            <div class="form-group">
                <label>Item Category:</label>
                <select id="item-category">
                    <option value="sweets">Sweets</option>
                    <option value="breakfast">Breakfast</option>
                    <option value="fastfood">Fast Food</option>
                </select>
            </div>
            <div class="form-group">
                <label>Item Name:</label>
                <input type="text" id="item-name" placeholder="Jaise: Rasgulla, Paneer Pakora">
            </div>
            <div class="form-group">
                <label>Price (₹):</label>
                <input type="number" id="item-price" placeholder="Jaise: 250">
            </div>
            <div class="form-group">
                <label>Image URL (Optional):</label>
                <input type="text" id="item-image" placeholder="Image ka link">
            </div>
            <button onclick="addNewItem()">Item Add Karein</button>
        </div>
    </section>

    <!-- Sweets Section -->
    <section id="sweets" class="menu-section">
        <h2><i class="fas fa-candy-cane"></i> Hamare Sweets</h2>
        <div class="items-container" id="sweets-container">
            <!-- Sweets items yahan add honge -->
        </div>
    </section>

    <!-- Breakfast Section -->
    <section id="breakfast" class="menu-section">
        <h2><i class="fas fa-coffee"></i> Hamara Breakfast</h2>
        <div class="items-container" id="breakfast-container">
            <!-- Breakfast items yahan add honge -->
        </div>
    </section>

    <!-- Fast Food Section -->
    <section id="fastfood" class="menu-section">
        <h2><i class="fas fa-hamburger"></i> Hamara Fast Food</h2>
        <div class="items-container" id="fastfood-container">
            <!-- Fast food items yahan add honge -->
        </div>
    </section>

    <!-- Cart Modal -->
    <div id="cart-modal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeCart()">&times;</span>
            <h2><i class="fas fa-shopping-cart"></i> Aapka Cart</h2>
            <div id="cart-items">
                <p>Cart khali hai!</p>
            </div>
            <div class="cart-total">
                <h3>Total: ₹<span id="total-amount">0</span></h3>
            </div>
            <button class="order-btn" onclick="placeOrder()">Order Place Karein</button>
        </div>
    </div>

    <!-- Order Success Modal -->
    <div id="order-modal" class="modal">
        <div class="modal-content success-modal">
            <i class="fas fa-check-circle"></i>
            <h2>Order Successful!</h2>
            <p>Aapka order successfully place ho gaya hai.</p>
            <p>Hamari team jald hi aapse contact karegi.</p>
            <button onclick="closeOrderModal()">OK</button>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>Sidhi Sweets</h3>
                <p>Quality sweets aur food humari priority hai.</p>
            </div>
            <div class="footer-section">
                <h3>Contact Us</h3>
                <p><i class="fas fa-phone"></i> +91 98765 43210</p>
                <p><i class="fas fa-map-marker-alt"></i> Main Market, City Center</p>
            </div>
            <div class="footer-section">
                <h3>Follow Us</h3>
                <div class="social-links">
                    <a href="#"><i class="fab fa-facebook"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-whatsapp"></i></a>
                </div>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2024 Sidhi Sweets. All rights reserved.</p>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>f# Sidhi-sweets-
