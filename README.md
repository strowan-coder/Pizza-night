# Pizza-night
Pizza@Night is a modern, minimal multi‑page website for a London‑based late‑night pizza shop. Includes Home, Menu, and Contact pages with a sleek dark theme
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pizza@Night | Fresh. Fast. Fired.</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">Pizza@Night</div>
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section class="hero">
    <h1>Fresh. Fast. Fired.</h1>
    <p>London’s late‑night pizza spot. Open every day until 11pm.</p>
    <div class="buttons">
        <a class="btn" href="menu.html">View Menu</a>
        <a class="btn-outline" href="contact.html">Order Now</a>
    </div>
</section>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menu | Pizza@Night</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">Pizza@Night</div>
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html" class="active">Menu</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<section class="menu-section">
    <h2>Our Menu</h2>
    <div class="menu-grid">
        <div class="item">
            <h3>Margherita</h3>
            <p>Classic tomato, mozzarella & basil.</p>
            <span>£8.99</span>
        </div>
        <div class="item">
            <h3>Pepperoni</h3>
            <p>Loaded with spicy pepperoni slices.</p>
            <span>£9.99</span>
        </div>
        <div class="item">
            <h3>BBQ Ribs</h3>
            <p>Slow‑cooked ribs glazed in BBQ sauce.</p>
            <span>£6.99</span>
        </div>
        <div class="item">
            <h3>Doner Kebab Box</h3>
            <p>2 kebabs, 2 chips, 2 drinks.</p>
            <span>£12.00</span>
        </div>
    </div>
</section>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact | Pizza@Night</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">Pizza@Night</div>
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="contact.html" class="active">Contact</a>
    </nav>
</header>

<section class="contact-section">
    <h2>Contact & Location</h2>
    <p><strong>Address:</strong> 241 Wickham Ln, London SE2 0YB</p>
    <p><strong>Phone:</strong> <a href="tel:02083100066">020 8310 0066</a></p>
    <p><strong>Hours:</strong> Open daily · Closes 11pm</p>
    <iframe 
        src="https://www.google.com/maps?q=Pizza@Night+241+Wickham+Ln+London&output=embed"
        width="100%" height="300" style="border:0;">
    </iframe>
</section>

</body>
</html>
body {
    margin: 0;
    font-family: 'Inter', sans-serif;
    background: #111;
    color: #fff;
}

header {
    display: flex;
    justify-content: space-between;
    padding: 20px 40px;
    background: #000;
}

.logo {
    font-size: 24px;
    font-weight: 700;
}

nav a {
    margin-left: 20px;
    color: #fff;
    text-decoration: none;
    opacity: 0.8;
}

nav a.active, nav a:hover {
    opacity: 1;
}

.hero {
    text-align: center;
    padding: 120px 20px;
}

.hero h1 {
    font-size: 60px;
    margin-bottom: 10px;
}

.hero p {
    font-size: 20px;
    opacity: 0.8;
}

.buttons {
    margin-top: 30px;
}

.btn, .btn-outline {
    padding: 12px 28px;
    border-radius: 4px;
    margin: 10px;
    text-decoration: none;
    font-weight: 600;
}

.btn {
    background: #E63946;
    color: #fff;
}

.btn-outline {
    border: 2px solid #E63946;
    color: #E63946;
}

.menu-section, .contact-section {
    padding: 60px 40px;
}

.menu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
    margin-top: 40px;
}

.item {
    background: #1a1a1a;
    padding: 20px;
    border-radius: 8px;
}

.item span {
    display: block;
    margin-top: 10px;
    font-weight: bold;
    color: #E63946;
}
