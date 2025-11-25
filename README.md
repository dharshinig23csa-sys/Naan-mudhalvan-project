<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Naan Mudhalvan – Responsive Web Design Project</title>

    <!-- CSS INSIDE SAME FILE -->
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #f2f2f2;
        }

        /* NAVBAR */
        nav {
            background-color: #222;
            color: white;
            padding: 15px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        nav .logo {
            font-size: 24px;
            font-weight: bold;
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 20px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-size: 18px;
        }

        /* MENU BUTTON (MOBILE) */
        .menu-btn {
            display: none;
            font-size: 30px;
            background: none;
            border: none;
            color: white;
            cursor: pointer;
        }

        /* HERO SECTION */
        .hero {
            text-align: center;
            padding: 80px 20px;
            background: #4CAF50;
            color: white;
        }

        .hero button {
            margin-top: 20px;
            padding: 12px 25px;
            font-size: 18px;
            border: none;
            background: white;
            color: #4CAF50;
            font-weight: bold;
            border-radius: 5px;
            cursor: pointer;
        }

        /* ABOUT SECTION */
        .about, .contact {
            padding: 50px 20px;
            text-align: center;
            background-color: white;
            margin: 20px 0;
        }

        /* RESPONSIVE DESIGN */
        @media (max-width: 768px) {
            nav ul {
                display: none;
                flex-direction: column;
                background-color: #333;
                position: absolute;
                top: 60px;
                right: 0;
                width: 200px;
                padding: 20px;
            }

            nav ul li {
                margin: 15px 0;
            }

            .menu-btn {
                display: block;
            }
        }
    </style>
</head>

<body>

    <!-- NAVIGATION BAR -->
    <nav>
        <div class="logo">My Website</div>

        <ul id="menuList">
            <li><a href="#hero">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>

        <button class="menu-btn" onclick="toggleMenu()">☰</button>
    </nav>

    <!-- HERO SECTION -->
    <section class="hero" id="hero">
        <h1>Welcome to My Responsive Website</h1>
        <p>This project is built using HTML, CSS, and JavaScript for Naan Mudhalvan.</p>
        <button onclick="alertMessage()">Click Me</button>
    </section>

    <!-- ABOUT SECTION -->
    <section class="about" id="about">
        <h2>About This Project</h2>
        <p>This is a simple demonstration of responsive web design.</p>
    </section>

    <!-- CONTACT SECTION -->
    <section class="contact" id="contact">
        <h2>Contact</h2>
        <p>Email: example@mail.com</p>
    </section>

    <!-- JAVASCRIPT INSIDE SAME FILE -->
    <script>
        function toggleMenu() {
            const menu = document.getElementById("menuList");
            menu.style.display = menu.style.display === "flex" ? "none" : "flex";
        }

        function alertMessage() {
            alert("Welcome to Naan Mudhalvan Project!");
        }
    </script>

</body>
</html>
