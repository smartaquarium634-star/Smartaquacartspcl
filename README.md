<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Aqua Cart | Premium Aquarium Supplies</title>
    <style>
        /* CSS Variables for Easy Customization */
        :root {
            --primary: #0F9D58;
            --accent: #00C9FF;
            --dark: #0f172a;
            --light: #FFFDF5;
            --glass: rgba(255, 255, 255, 0.1);
            --shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; }
        body { background: linear-gradient(135deg, #0f172a, #004e92, #00C9FF); min-height: 100vh; color: #fff; overflow-x: hidden; }

        /* Premium UI Components */
        .glass-card { background: var(--glass); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.1); border-radius: 20px; padding: 20px; }
        
        /* Navbar */
        header { position: sticky; top: 0; z-index: 1000; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; background: rgba(0,0,0,0.2); backdrop-filter: blur(15px); }
        .logo { font-size: 1.5rem; font-weight: bold; color: var(--accent); }
        .nav-links a { color: #fff; text-decoration: none; margin: 0 15px; }

        /* Hero */
        .hero { text-align: center; padding: 80px 20px; }
        .hero h1 { font-size: 3rem; background: linear-gradient(to right, #00C9FF, #fff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

        /* Grid */
        .product-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 20px; padding: 20px; }
        .product-card { transition: transform 0.3s; cursor: pointer; display: flex; flex-direction: column; }
        .product-card:hover { transform: translateY(-10px); }
        .product-card img { width: 100%; height: 200px; object-fit: cover; border-radius: 15px; }
        .btn-add { background: var(--primary); color: white; border: none; padding: 10px; border-radius: 10px; cursor: pointer; margin-top: 10px; }

        /* Cart Drawer */
        #cart-drawer { position: fixed; right: -400px; top: 0; width: 350px; height: 100%; background: #0f172a; z-index: 1001; transition: 0.3s; padding: 20px; box-shadow: -5px 0 15px rgba(0,0,0,0.5); }
        #cart-drawer.open { right: 0; }

        /* Mobile Adjustments */
        @media (max-width: 600px) { .hero h1 { font-size: 2rem; } }
    </style>
</head>
<body>

    <header>
        <div class="logo" id="shop-name">SMART AQUA CART</div>
        <nav class="nav-links">
            <a href="#" onclick="showSection('home')">Home</a>
            <a href="#" onclick="showSection('products')">Shop</a>
        </nav>
        <button onclick="toggleCart()" id="cart-btn">Cart (0)</button>
    </header>

    <main id="app">
        <section class="hero" id="home">
            <h1 id="tagline">PREMIUM QUALITY FISHES AND ACCESSORIES</h1>
            <p>Direct to your doorstep in Karad.</p>
        </section>

        <section id="products">
            <div style="padding: 20px;">
                <input type="text" id="search" placeholder="Search products..." onkeyup="filterProducts()">
            </div>
            <div class="product-grid" id="product-list"></div>
        </section>
    </main>

    <div id="cart-drawer">
        <h3>Your Cart</h3>
        <div id="cart-items"></div>
        <div id="cart-total"></div>
        <form id="checkout-form" action="https://formspree.io/f/YOUR_FORM_ID_HERE" method="POST">
            <input type="hidden" name="order_summary" id="order_summary">
            <input type="text" name="name" placeholder="Your Name" required style="width:100%; margin-bottom:5px;">
            <input type="text" name="phone" placeholder="Phone Number" required style="width:100%; margin-bottom:5px;">
            <textarea name="address" placeholder="Delivery Address" required style="width:100%;"></textarea>
            <button type="submit" class="btn-add" style="width:100%;">Place Order</button>
        </form>
    </div>

    <script>
        /* CONFIGURATION OBJECT */
        const CONFIG = {
            shopName: "SMART AQUA CART",
            phone: "7350039389",
            formspreeID: "YOUR_FORM_ID_HERE" // REPLACE THIS!
        };

        const PRODUCTS = [
            { id: 1, name: "Bluepet Aquarium Powerfilter 6000F", price: 320, category: "Filters", img: "https://i.ibb.co/4ZxR9JpS/1782745859148.webp" },
            { id: 2, name: "Bluepet Aquarium Powerfilter 1000F", price: 350, category: "Filters", img: "https://i.ibb.co/Z6D6DWRM/product-jpeg.jpg" },
            { id: 3, name: "Premium Sponge Filter XF-380", price: 250, category: "Filters", img: "https://i.ibb.co/Jjdm4N7b/g-Iz-Ozi-HU.webp" },
            { id: 4, name: "Premium Sponge Filter XF-280", price: 200, category: "Filters", img: "https://i.ibb.co/dJHDzpLN/71p4-Sso-Vvj-L.jpg" },
            { id: 5, name: "Aquarium Airpump", price: 200, category: "Filters", img: "https://i.ibb.co/rRgyjSwj/portable-aquarium-air-pump.jpg" },
            { id: 6, name: "6 in 1 Biological Sponge", price: 280, category: "Filters", img: "https://i.ibb.co/tPM0vQdL/1683465900149-SKU-0046-0.webp" },
            { id: 7, name: "Best Quality Siphon Pipe", price: 180, category: "Filters", img: "https://i.ibb.co/DHPpFDLN/51j0-X8-B5-KQL.jpg" },
            { id: 8, name: "Premium Arowana Food", price: 250, category: "Fish Food", img: "https://i.ibb.co/HTmSKwCB/71c-OFRBmi-PL.jpg" },
            { id: 9, name: "Taiyo Turtle Food 250gm", price: 250, category: "Turtle Food", img: "https://i.ibb.co/ccnMLzTW/51yv-UMAh-P6-L-AC-UF1000-1000-QL80.jpg" }
        ];

        let cart = JSON.parse(localStorage.getItem('cart')) || [];

        function renderProducts(filter = '') {
            const grid = document.getElementById('product-list');
            grid.innerHTML = '';
            PRODUCTS.filter(p => p.name.toLowerCase().includes(filter.toLowerCase())).forEach(p => {
                grid.innerHTML += `
                    <div class="glass-card product-card">
                        <img src="${p.img}" loading="lazy" alt="${p.name}">
                        <h3>${p.name}</h3>
                        <p>₹${p.price}</p>
                        <button class="btn-add" onclick="addToCart(${p.id})">Add to Cart</button>
                    </div>
                `;
            });
        }

        function addToCart(id) {
            const product = PRODUCTS.find(p => p.id === id);
            cart.push(product);
            localStorage.setItem('cart', JSON.stringify(cart));
            updateCartUI();
        }

        function updateCartUI() {
            document.getElementById('cart-btn').innerText = `Cart (${cart.length})`;
            const container = document.getElementById('cart-items');
            container.innerHTML = '';
            let total = 0;
            let summary = "";
            
            cart.forEach((item, index) => {
                total += item.price;
                summary += `${item.name} (₹${item.price}) | `;
                container.innerHTML += `<p>${item.name} - ₹${item.price}</p>`;
            });
            
            document.getElementById('cart-total').innerText = `Total: ₹${total}`;
            document.getElementById('order_summary').value = summary + ` | Grand Total: ₹${total}`;
        }

        function toggleCart() { document.getElementById('cart-drawer').classList.toggle('open'); }
        function filterProducts() { renderProducts(document.getElementById('search').value); }

        // Initialize
        document.getElementById('shop-name').innerText = CONFIG.shopName;
        document.getElementById('checkout-form').action = `https://formspree.io/f/${CONFIG.formspreeID}`;
        renderProducts();
        updateCartUI();
    </script>
</body>
</html># Smartaquacartspcl
