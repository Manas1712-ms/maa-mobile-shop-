<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MobilePro - Ultimate Mobile Store</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            --secondary-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --accent-color: #ff6b6b;
            --dark-bg: #1a1a2e;
            --card-shadow: 0 20px 60px rgba(0,0,0,0.15);
            --text-primary: #2d3436;
            --text-secondary: #636e72;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: var(--text-primary);
            overflow-x: hidden;
        }

        /* Loading Screen */
        .loader {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--primary-gradient);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            transition: opacity 0.5s ease;
        }

        .loader.hidden {
            opacity: 0;
            pointer-events: none;
        }

        .spinner {
            width: 60px;
            height: 60px;
            border: 4px solid rgba(255,255,255,0.3);
            border-top: 4px solid white;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* Header */
        .header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(20px);
            z-index: 1000;
            transition: all 0.3s ease;
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 2rem;
            font-weight: 800;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            gap: 2rem;
            align-items: center;
        }

        .nav-link {
            text-decoration: none;
            color: var(--text-primary);
            font-weight: 500;
            position: relative;
            transition: all 0.3s ease;
        }

        .nav-link::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary-gradient);
            transition: width 0.3s ease;
        }

        .nav-link:hover::after {
            width: 100%;
        }

        .search-box {
            position: relative;
            display: flex;
            align-items: center;
        }

        .search-input {
            padding: 12px 20px 12px 45px;
            border: 2px solid #e9ecef;
            border-radius: 25px;
            outline: none;
            transition: all 0.3s ease;
            width: 300px;
        }

        .search-input:focus {
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .search-icon {
            position: absolute;
            left: 15px;
            color: var(--text-secondary);
        }

        .header-actions {
            display: flex;
            gap: 1rem;
            align-items: center;
        }

        .cart-btn, .menu-toggle {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            border: none;
            background: #f8f9fa;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }

        .cart-btn:hover, .menu-toggle:hover {
            background: var(--primary-gradient);
            color: white;
            transform: scale(1.1);
        }

        .cart-count {
            position: absolute;
            top: -5px;
            right: -5px;
            background: var(--accent-color);
            color: white;
            border-radius: 50%;
            width: 22px;
            height: 22px;
            font-size: 0.8rem;
            font-weight: 600;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Mobile Menu */
        .mobile-menu {
            position: fixed;
            top: 0;
            right: -100%;
            width: 300px;
            height: 100vh;
            background: white;
            box-shadow: -5px 0 20px rgba(0,0,0,0.1);
            transition: right 0.3s ease;
            z-index: 1001;
            padding: 5rem 2rem 2rem;
        }

        .mobile-menu.active {
            right: 0;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.9), rgba(118, 75, 162, 0.9)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1440 320"><path fill="%23ffffff" fill-opacity="0.1" d="M0,96L48,112C96,128,192,160,288,160C384,160,480,128,576,112C672,96,768,96,864,112C960,128,1056,160,1152,160C1248,160,1344,128,1392,112L1440,96L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z"></path></svg>');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><defs><radialGradient id="a" cx="50%" cy="50%"><stop offset="0%" stop-color="%23ffffff" stop-opacity="0.1"/><stop offset="100%" stop-color="%23ffffff" stop-opacity="0"/></radialGradient></defs><circle cx="20" cy="20" r="2" fill="url(%23a)"><animate attributeName="r" values="2;3;2" dur="3s" repeatCount="indefinite"/><animate attributeName="opacity" values="0.5;1;0.5" dur="3s" repeatCount="indefinite"/></circle><circle cx="80" cy="80" r="2" fill="url(%23a)"><animate attributeName="r" values="2;3;2" dur="3s" repeatCount="indefinite" begin="0.5s"/><animate attributeName="opacity" values="0.5;1;0.5" dur="3s" repeatCount="indefinite" begin="0.5s"/></circle></svg>') repeat;
            animation: float 20s infinite linear;
        }

        @keyframes float {
            0% { transform: translateX(-100px) translateY(-100px); }
            100% { transform: translateX(100px) translateY(100px); }
        }

        .hero-content {
            max-width: 800px;
            padding: 0 2rem;
            transform: translateY(50px);
            opacity: 0;
            animation: heroSlideIn 1s ease 0.5s forwards;
        }

        @keyframes heroSlideIn {
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .hero h1 {
            font-size: clamp(3rem, 8vw, 6rem);
            font-weight: 800;
            margin-bottom: 1.5rem;
            text-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.5rem;
            margin-bottom: 2.5rem;
            opacity: 0.95;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 18px 40px;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 600;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: all 0.3s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .btn-primary {
            background: var(--secondary-gradient);
            color: white;
            box-shadow: 0 10px 30px rgba(245, 87, 108, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(245, 87, 108, 0.5);
        }

        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid rgba(255,255,255,0.8);
        }

        .btn-secondary:hover {
            background: white;
            color: var(--text-primary);
        }

        /* Filters Section */
        .filters {
            background: white;
            padding: 3rem 2rem;
            box-shadow: 0 5px 30px rgba(0,0,0,0.1);
        }

        .filters-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            gap: 2rem;
            align-items: center;
            flex-wrap: wrap;
        }

        .filter-group {
            display: flex;
            gap: 1rem;
            align-items: center;
        }

        .filter-select, .filter-btn {
            padding: 12px 20px;
            border: 2px solid #e9ecef;
            border-radius: 25px;
            background: white;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .filter-btn.active {
            background: var(--primary-gradient);
            color: white;
            border-color: transparent;
        }

        /* Products Section */
        .products-section {
            padding: 5rem 2rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-title {
            font-size: 3.5rem;
            font-weight: 800;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 1rem;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: white;
            border-radius: 25px;
            overflow: hidden;
            box-shadow: var(--card-shadow);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
        }

        .product-card:hover {
            transform: translateY(-20px) scale(1.02);
            box-shadow: 0 30px 80px rgba(0,0,0,0.2);
        }

        .product-image {
            height: 280px;
            position: relative;
            overflow: hidden;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .product-card:hover .product-image img {
            transform: scale(1.1);
        }

        .product-badge {
            position: absolute;
            top: 20px;
            right: 20px;
            background: var(--accent-color);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .product-info {
            padding: 2rem;
        }

        .product-title {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }

        .product-price {
            font-size: 2rem;
            font-weight: 800;
            color: var(--accent-color);
            margin-bottom: 1rem;
        }

        .product-rating {
            display: flex;
            gap: 0.3rem;
            margin-bottom: 1.5rem;
            color: #ffa502;
        }

        .product-actions {
            display: flex;
            gap: 1rem;
        }

        /* Categories Section */
        .categories {
            padding: 5rem 2rem;
            background: linear-gradient(135deg, #f8f9ff 0%, #e8f4f8 100%);
        }

        .categories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .category-card {
            height: 200px;
            border-radius: 25px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            font-weight: 600;
            position: relative;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .category-card:hover {
            transform: translateY(-10px);
        }

        .category-card i {
            font-size: 4rem;
            margin-bottom: 1rem;
        }

        /* Modals */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 2000;
            backdrop-filter: blur(10px);
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: white;
            border-radius: 25px;
            max-width: 600px;
            width: 90%;
            max-height: 90vh;
            overflow-y: auto;
            position: relative;
            transform: scale(0.7);
            opacity: 0;
            animation: modalSlideIn 0.3s ease forwards;
        }

        @keyframes modalSlideIn {
            to {
                transform: scale(1);
                opacity: 1;
            }
        }

        .close-modal {
            position: absolute;
            top: 20px;
            right: 25px;
            font-size: 2rem;
            cursor: pointer;
            color: var(--text-secondary);
        }

        /* Quick View */
        .quick-view {
            padding: 2.5rem;
        }

        .qv-image {
            width: 100%;
            height: 300px;
            object-fit: cover;
            border-radius: 20px;
            margin-bottom: 2rem;
        }

        /* Newsletter */
        .newsletter {
            background: var(--primary-gradient);
            padding: 5rem 2rem;
            text-align: center;
            color: white;
        }

        .newsletter input {
            padding: 18px 25px;
            border: none;
            border-radius: 50px 0 0 50px;
            outline: none;
            font-size: 1.1rem;
            width: 300px;
            max-width: 100%;
        }

        .newsletter button {
            padding: 18px 40px;
            border: none;
            background: rgba(255,255,255,0.2);
            color: white;
            border-radius: 0 50px 50px 0;
            cursor: pointer;
            font-size: 1.1rem;
            transition: all 0.3s ease;
        }

        /* Footer */
        .footer {
            background: var(--dark-bg);
            color: white;
            padding: 5rem 2rem 2rem;
        }

        .footer-grid {
            max-width: 1400px;
            margin: 0 auto 3rem;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-menu {
                display: none;
            }
            
            .search-input {
                width: 200px;
            }
            
            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }
        }

        /* Scroll Animations */
        .fade-in {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- Loading Screen -->
    <div class="loader" id="loader">
        <div class="spinner"></div>
    </div>

    <!-- Header -->
    <header class="header">
        <div class="nav-container">
            <div class="logo">📱 MobilePro</div>
            <ul class="nav-menu">
                <li><a href="#" class="nav-link" onclick="showSection('home')">Home</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('products')">Products</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('categories')">Categories</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('about')">About</a></li>
                <li><a href="#" class="nav-link" onclick="showSection('contact')">Contact</a></li>
            </ul>
            <div class="header-actions">
                <div class="search-box">
                    <i class="fas fa-search search-icon"></i>
                    <input type="text" class="search-input" placeholder="Search products..." onkeyup="searchProducts(this.value)">
                </div>
                <button class="cart-btn" onclick="toggleCart()">
                    <i class="fas fa-shopping-cart"></i>
                    <span class="cart-count" id="cartCount">0</span>
                </button>
                <button class="menu-toggle" onclick="toggleMobileMenu()">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Mobile Menu -->
    <div class="mobile-menu" id="mobileMenu">
        <ul style="list-style: none;">
            <li><a href="#" onclick="showSection('home'); toggleMobileMenu()" class="nav-link" style="font-size: 1.2rem; padding: 1rem;">Home</a></li>
            <li><a href="#" onclick="showSection('products'); toggleMobileMenu()" class="nav-link" style="font-size: 1.2rem; padding: 1rem;">Products</a></li>
            <li><a href="#" onclick="showSection('categories'); toggleMobileMenu()" class="nav-link" style="font-size: 1.2rem; padding: 1rem;">Categories</a></li>
        </ul>
    </div>

    <!-- Hero Section -->
    <section id="home" class="hero fade-in">
        <div class="hero-content">
            <h1>Discover Next-Gen<br><strong>Mobiles</strong></h1>
            <p>Experience cutting-edge technology with our premium collection of smartphones and accessories</p>
            <div class="hero-buttons">
                <a href="#products" class="btn btn-primary" onclick="showSection('products')">
                    <i class="fas fa-rocket"></i> Shop Now
                </a>
                <a href="#" class="btn btn-secondary" onclick="scrollToTop()">
                    <i class="fas fa-play"></i> Watch Intro
                </a>
            </div>
        </div>
    </section>

    <!-- Filters -->
    <section class="filters">
        <div class="filters-container">
            <div class="filter-group">
                <select class="filter-select" onchange="filterProducts('brand', this.value)">
                    <option value="">All Brands</option>
                    <option value="Apple">Apple</option>
                    <option value="Samsung">Samsung</option>
                    <option value="Google">Google</option>
                    <option value="OnePlus">OnePlus</option>
                </select>
            </div>
            <div class="filter-group">
                <button class="filter-btn active" onclick="filterProducts('price', 'all')">All Prices</button>
                <button class="filter-btn" onclick="filterProducts('price', 'under200')">Under $200</button>
                <button class="filter-btn" onclick="filterProducts('price', '200-800')">$200-$800</button>
                <button class="filter-btn" onclick="filterProducts('price', '800+')">$800+</button>
            </div>
            <div class="filter-group">
                <button class="filter-btn" onclick="sortProducts('name')">Sort A-Z</button>
                <button class="filter-btn" onclick="sortProducts('price-asc')">Price Low</button>
                <button class="filter-btn" onclick="sortProducts('price-desc')">Price High</button>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products" class="products-section fade-in">
        <div class="section-header">
            <h2 class="section-title">Featured Collection</h2>
            <p>Browse our handpicked selection of premium devices</p>
        </div>
        <div class="products-grid" id="productsGrid">
            <!-- Products will be populated by JavaScript -->
        </div>
    </section>

    <!-- Categories Section -->
    <section id="categories" class="categories fade-in">
        <div class="section-header">
            <h2 class="section-title">Shop by Category</h2>
        </div>
        <div class="categories-grid">
            <div class="category-card" style="background: linear-gradient(135deg, #667eea, #764ba2);" onclick="filterProducts('category', 'smartphones')">
                <i class="fas fa-mobile-alt"></i>
                <h3>Smartphones</h3>
            </div>
            <div class="category-card" style="background: linear-gradient(135deg, #f093fb, #f5576c);" onclick="filterProducts('category', 'accessories')">
                <i class="fas fa-headphones"></i>
                <h3>Accessories</h3>
            </div>
            <div class="category-card" style="background: linear-gradient(135deg, #4facfe, #00f2fe);" onclick="filterProducts('category', 'tablets')">
                <i class="fas fa-tablet-alt"></i>
                <h3>Tablets</h3>
            </div>
            <div class="category-card" style="background: linear-gradient(135deg, #43e97b, #38f9d7);" onclick="filterProducts('category', 'cases')">
                <i class="fas fa-mobile-retro"></i>
                <h3>Cases</h3>
            </div>
        </div>
    </section>

    <!-- Newsletter -->
    <section class="newsletter fade-in">
        <div class="section-header" style="color: white;">
            <h2 style="font-size: 3rem; margin-bottom: 1rem;">Get 10% OFF</h2>
            <p>Subscribe to our newsletter for exclusive deals and updates</p>
        </div>
        <div style="display: flex; justify-content: center; align-items: center; max-width: 600px; margin: 0 auto; flex-wrap: wrap;">
            <input type="email" placeholder="Enter your email address">
            <button class="btn btn-primary" style="border-radius: 50px; margin-left: -10px;">
                <i class="fas fa-paper-plane"></i> Subscribe
            </button>
        </div>
    </section>

    <!-- Cart Modal -->
    <div class="modal" id="cartModal">
        <div class="modal-content">
            <span class="close-modal" onclick="toggleCart()">&times;</span>
            <div id="cartContent">
                <h2 style="margin-bottom: 2rem;"><i class="fas fa-shopping-cart"></i> Shopping Cart</h2>
                <div id="cartItems"></div>
                <div style="margin-top: 2rem; padding-top: 2rem; border-top: 2px solid #eee;">
                    <div style="display: flex; justify-content: space-between; font-size: 1.5rem; font-weight: 700; margin-bottom: 1.5rem;">
                        <span>Total:</span>
                        <span id="cartTotal">$0.00</span>
                    </div>
                    <button class="btn btn-primary" style="width: 100%;" onclick="checkout()">
                        <i class="fas fa-credit-card"></i> Proceed to Checkout
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Quick View Modal -->
    <div class="modal" id="quickViewModal">
        <div class="modal-content quick-view">
            <span class="close-modal" onclick="closeQuickView()">&times;</span>
            <div id="quickViewContent"></div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="footer fade-in">
        <div class="footer-grid">
            <div>
                <h3 style="font-size: 1.8rem; margin-bottom: 1rem;">MobilePro</h3>
                <p style="opacity: 0.8; line-height: 1.8;">Premium smartphones, accessories, and exceptional service. Your mobile lifestyle starts here.</p>
            </div>
            <div>
                <h4>Quick Links</h4>
                <ul style="list-style: none;">
                    <li><a href="#" style="color: #ccc; text-decoration: none;">Products</a></li>
                    <li><a href="#" style="color: #ccc; text-decoration: none;">Categories</a></li>
                    <li><a href="#" style="color: #ccc; text-decoration: none;">Support</a></li>
                </ul>
            </div>
            <div>
                <h4>Customer Care</h4>
                <ul style="list-style: none;">
                    <li><a href="#" style="color: #ccc; text-decoration: none;">Help Center</a></li>
                    <li><a href="#" style="color: #ccc; text-decoration: none;">Returns</a></li>
                    <li><a href="#" style="color: #ccc; text-decoration: none;">Shipping</a></li>
                </ul>
            </div>
            <div>
                <h4>Contact</h4>
                <p style="opacity: 0.8;"><i class="fas fa-phone"></i> +1 (555) 987-6543</p>
                <p style="opacity: 0.8;"><i class="fas fa-envelope"></i> hello@mobilepro.com</p>
                <div style="margin-top: 1rem;">
                    <i class="fab fa-facebook" style="font-size: 1.5rem; margin-right: 1rem; color: #4267B2;"></i>
                    <i class="fab fa-instagram" style="font-size: 1.5rem; margin-right: 1rem; color: #E4405F;"></i>
                    <i class="fab fa-twitter" style="font-size: 1.5rem; color: #1DA1F2;"></i>
                </div>
            </div>
        </div>
        <div style="text-align: center; opacity: 0.6; border-top: 1px solid #444; padding-top: 2rem;">
            <p>&copy; 2024 MobilePro. All rights reserved. | Designed with ❤️ for mobile lovers</p>
        </div>
    </footer>

    <script>
        // Products Data
        const products = [
            { id: 1, name: 'iPhone 15 Pro Max', price: 1199, brand: 'Apple', category: 'smartphones', image: '📱', rating: 4.9, badge: 'New', priceRange: '800+' },
            { id: 2, name: 'Samsung Galaxy S24 Ultra', price: 1299, brand: 'Samsung', category: 'smartphones', image: '📱', rating: 4.8, badge: 'Top Seller', priceRange: '800+' },
            { id: 3, name: 'Google Pixel 8 Pro', price: 999, brand: 'Google', category: 'smartphones', image: '📱', rating: 4.7, badge: '-10%', priceRange: '800+' },
            { id: 4, name: 'AirPods Pro 2', price: 249, brand: 'Apple', category: 'accessories', image: '🎧', rating: 4.9, priceRange: 'under200' },
            { id: 5, name: 'OnePlus 12', price: 799, brand: 'OnePlus', category: 'smartphones', image: '📱', rating: 4.6, priceRange: '200-800' },
            { id: 6, name: 'iPad Pro M2', price: 1099, brand: 'Apple', category: 'tablets', image: '📱', rating: 4.8, priceRange: '800+' },
            { id: 7, name: 'Wireless Charger', price: 49, brand: 'Samsung', category: 'accessories', image: '🔌', rating: 4.5, priceRange: 'under200' },
            { id: 8, name: 'Phone Case Pro', price: 29, brand: 'Generic', category: 'cases', image: '📱', rating: 4.4, priceRange: 'under200' },
            { id: 9, name: 'Galaxy Watch 6', price: 299, brand: 'Samsung', category: 'accessories', image: '⌚', rating: 4.7, priceRange: '200-800' },
            { id: 10, name: 'MacBook Air M2', price: 999, brand: 'Apple', category: 'laptops', image: '💻', rating: 4.9, priceRange: '800+' },
            { id: 11, name: 'Power Bank 20K', price: 59, brand: 'Anker', category: 'accessories', image: '🔋', rating: 4.6, priceRange: 'under200' },
            { id: 12, name: 'iPhone 14', price: 699, brand: 'Apple', category: 'smartphones', image: '📱', rating: 4.7, priceRange: '200-800' }
        ];

        let cart = [];
        let filteredProducts = [...products];
        let currentSort = 'name';

        // Initialize
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.getElementById('loader').classList.add('hidden');
            }, 1500);
            renderProducts();
            initScrollAnimations();
        });

        // Render Products
        function renderProducts(productsToRender = filteredProducts) {
            const grid = document.getElementById('productsGrid');
            grid.innerHTML = productsToRender.map(product => `
                <div class="product-card" data-product-id="${product.id}">
                    <div class="product-image">
                        <span class="product-badge">${product.badge}</span>
                        <div style="font-size: 5rem; padding-top: 4rem;">${product.image}</div>
                    </div>
                    <div class="product-info">
                        <h3 class="product-title">${product.name}</h3>
                        <div class="product-rating">
                            ${'★'.repeat(Math.floor(product.rating)).padEnd(5, '☆')}
                            <span style="color: var(--text-secondary); margin-left: 0.5rem;">(${product.rating})</span>
                        </div>
                        <div class="product-price">$${product.price.toLocaleString()}</div>
                        <div class="product-actions">
                            <button class="btn btn-primary" style="flex: 1;" onclick="addToCart(${product.id})">
                                <i class="fas fa-cart-plus"></i> Add to Cart
                            </button>
                            <button class="btn btn-secondary" style="padding: 15px; width: 55px;" onclick="quickView(${product.id})">
                                <i class="fas fa-eye"></i>
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Cart Functions
        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            const existingItem = cart.find(item => item.id === productId);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({ ...product, quantity: 1 });
            }
            
            updateCart();
            showNotification('Product added to cart!', 'success');
        }

        function updateCart() {
            document.getElementById('cartCount').textContent = cart.reduce((sum, item) => sum + item.quantity, 0);
            renderCart();
        }

        function renderCart() {
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            
            if (cart.length === 0) {
                cartItems.innerHTML = '<div style="text-align: center; padding: 3rem; color: var(--text-secondary);"><i class="fas fa-shopping-cart" style="font-size: 4rem; margin-bottom: 1rem;"></i><p>Your cart is empty</p></div>';
                cartTotal.textContent = '$0.00';
                return;
            }

            cartItems.innerHTML = cart.map((item, index) => `
                <div style="display: flex; justify-content: space-between; align-items: center; padding: 1.5rem 0; border-bottom: 1px solid #eee;">
                    <div style="display: flex; align-items: center; gap: 1rem;">
                        <div style="font-size: 2.5rem;">${item.image}</div>
                        <div>
                            <div style="font-weight: 600;">${item.name}</div>
                            <div style="color: var(--text-secondary);">$${item.price} x ${item.quantity}</div>
                        </div>
                    </div>
                    <div style="display: flex; gap: 1rem; align-items: center;">
                        <button onclick="updateQuantity(${index}, -1)" style="width: 35px; height: 35px; border: 1px solid #ddd; border-radius: 50%; background: white; cursor: pointer;">-</button>
                        <span style="font-weight: 600; min-width: 25px; text-align: center;">${item.quantity}</span>
                        <button onclick="updateQuantity(${index}, 1)" style="width: 35px; height: 35px; border: 1px solid #ddd; border-radius: 50%; background: white; cursor: pointer;">+</button>
                        <button onclick="removeFromCart(${index})" style="background: #ff4757; color: white; border: none; width: 35px; height: 35px; border-radius: 50%; cursor: pointer;">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                </div>
            `).join('');

            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            cartTotal.textContent = `$${total.toLocaleString()}.00`;
        }

        function updateQuantity(index, change) {
            cart[index].quantity += change;
            if (cart[index].quantity <= 0) {
                cart.splice(index, 1);
            }
            updateCart();
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCart();
        }

        function toggleCart() {
            document.getElementById('cartModal').classList.toggle('active');
        }

        function checkout() {
            if (cart.length === 0) return;
            alert(`Proceeding to checkout with ${cart.reduce((sum, item) => sum + item.quantity, 0)} items!\nTotal: $${cart.reduce((sum, item) => sum + (item.price * item.quantity), 0).toLocaleString()}`);
            cart = [];
            updateCart();
            toggleCart();
        }

        // Filter & Sort
        function filterProducts(type, value) {
            if (type === 'brand' || type === 'category') {
                filteredProducts = products.filter(p => !value || p[type] === value);
            } else if (type === 'price') {
                const ranges = {
                    'under200': p => p.price < 200,
                    '200-800': p => p.price >= 200 && p.price <= 800,
                    '800+': p => p.price > 800
                };
                filteredProducts = products.filter(ranges[value] || (() => true));
            }
            renderProducts();
            updateFilterButtons(type, value);
        }

        function sortProducts(sortBy) {
            currentSort = sortBy;
            let sorted = [...filteredProducts];
            
            if (sortBy === 'name') {
                sorted.sort((a, b) => a.name.localeCompare(b.name));
            } else if (sortBy === 'price-asc') {
                sorted.sort((a, b) => a.price - b.price);
            } else if (sortBy === 'price-desc') {
                sorted.sort((a, b) => b.price - a.price);
            }
            
            filteredProducts = sorted;
            renderProducts();
        }

        function updateFilterButtons(type, value) {
            document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
            if (value) {
                const activeBtn = Array.from(document.querySelectorAll('.filter-btn')).find(btn => 
                    btn.textContent.includes(value === '800+' ? '$800+' : value.replace(/under|-/g, '$'))
                );
                if (activeBtn) activeBtn.classList.add('active');
            }
        }

        // Search
        function searchProducts(query) {
            if (!query) {
                filteredProducts = products;
            } else {
                filteredProducts = products.filter(p => 
                    p.name.toLowerCase().includes(query.toLowerCase())
                );
            }
            renderProducts();
        }

        // Quick View
        function quickView(productId) {
            const product = products.find(p => p.id === productId);
            document.getElementById('quickViewContent').innerHTML = `
                <img src="" alt="${product.name}" class="qv-image" style="width: 100%; height: 350px; object-fit: cover; border-radius: 20px;">
                <div style="font-size: 2.5rem; margin-bottom: 1rem;">${product.image}</div>
                <h2 style="font-size: 2rem; margin-bottom: 1rem;">${product.name}</h2>
                <div style="color: #ffa502; font-size: 1.2rem; margin-bottom: 1rem;">
                    ${'★'.repeat(Math.floor(product.rating)).padEnd(5, '☆')} ${product.rating}
                </div>
                <div style="font-size: 2.5rem; font-weight: 800; color: var(--accent-color); margin-bottom: 2rem;">$${product.price.toLocaleString()}</div>
                <p style="margin-bottom: 2rem; line-height: 1.7; color: var(--text-secondary);">Premium quality smartphone with latest features. Perfect for photography, gaming, and everyday use. Includes 1-year warranty and free shipping.</p>
                <div style="display: flex; gap: 1rem;">
                    <button class="btn btn-primary" style="flex: 1;" onclick="addToCart(${product.id}); closeQuickView()">
                        <i class="fas fa-cart-plus"></i> Add to Cart
                    </button>
                    <button class="btn btn-secondary" style="flex: 1;" onclick="closeQuickView()">
                        <i class="fas fa-heart"></i> Add to Wishlist
                    </button>
                </div>
            `;
            document.getElementById('quickViewModal').classList.add('active');
        }

        function closeQuickView() {
            document.getElementById('quickViewModal').classList.remove('active');
        }

        // Mobile Menu
        function toggleMobileMenu() {
            document.getElementById('mobileMenu').classList.toggle('active');
        }

        // Notifications
        function showNotification(message, type = 'success') {
            const notification = document.createElement('div');
            notification.style.cssText = `
                position: fixed;
                top: 100px;
                right: 20px;
                background: ${type === 'success' ? '#00b894' : '#e17055'};
                color: white;
                padding: 1rem 2rem;
                border-radius: 10px;
                box-shadow: 0 10px 30px rgba(0,0,0,0.3);
                z-index: 3000;
                transform: translateX(400px);
                transition: transform 0.3s ease;
            `;
            notification.textContent = message;
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.style.transform = 'translateX(0)';
            }, 100);
            
            setTimeout(() => {
                notification.style.transform = 'translateX(400px)';
                setTimeout(() => document.body.removeChild(notification), 300);
            }, 3000);
        }

        // Scroll Animations
        function initScrollAnimations() {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                    }
                });
            });
            
            document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
        }

        function showSection(sectionId) {
            document.querySelectorAll('section[id]').forEach(section => {
                section.style.display = section.id === sectionId ? 'block' : 'none';
            });
            toggleMobileMenu();
        }

        function scrollToTop() {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Close modals on outside click
        window.onclick = (e) => {
            if (e.target.classList.contains('modal')) {
                e.target.classList.remove('active');
            }
        }

        document.addEventListener('DOMContentLoaded', () => {
            renderProducts();
        });
    </script>
</body>
</html>
