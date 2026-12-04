<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>God's First Carpentry Shop | Ghana</title>

    <meta name="description" content="God's First Carpentry Shop creates quality wooden doors, beds, wardrobes, kitchen cabinets and office furniture in Ghana.">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f5f1e8;
            color: #333;
        }

        header {
            background: #4b2e1e;
            color: white;
            text-align: center;
            padding: 25px 15px;
        }

        .logo {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .logo-icon {
            font-size: 38px;
        }

        .logo h1 {
            color: #d9a441;
        }

        header p {
            margin-top: 10px;
        }

        .navbar {
            background: #3b2418;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            padding: 16px;
        }

        .navbar a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }

        .navbar a:hover {
            color: #d9a441;
        }

        section {
            padding: 50px 20px;
            text-align: center;
        }

        section h2 {
            color: #4b2e1e;
            margin-bottom: 20px;
        }

        .hero {
            background:
                linear-gradient(
                    rgba(0,0,0,0.65),
                    rgba(0,0,0,0.65)
                ),
                url("./images/door.jpg");

            background-size: cover;
            background-position: center;
            min-height: 430px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
        }

        .hero-content {
            max-width: 750px;
        }

        .hero h2 {
            color: white;
            font-size: 38px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            line-height: 1.7;
        }

        .hero-btn,
        .whatsapp-btn {
            display: inline-block;
            background: #d9a441;
            color: #3b2418;
            padding: 13px 22px;
            margin: 15px 8px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            border: none;
            cursor: pointer;
        }

        .hero-btn:hover {
            background: white;
        }

        .services-container,
        .projects-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 25px;
            max-width: 1100px;
            margin: 30px auto;
        }

        .service-card,
        .project-card {
            background: white;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .service-card:hover,
        .project-card:hover {
            transform: translateY(-5px);
        }

        .service-card img,
        .project-card img {
            width: 100%;
            height: 230px;
            object-fit: cover;
            border-radius: 8px;
        }

        .service-card h3,
        .project-card h3 {
            color: #4b2e1e;
            margin: 15px 0 8px;
        }

        #contact {
            background: #e9dfcf;
        }

        .contact-details,
        .contact-form {
            background: white;
            max-width: 600px;
            margin: 25px auto;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        .contact-details h3 {
            color: #4b2e1e;
            margin: 15px 0 8px;
        }

        .whatsapp-btn {
            background: #25D366;
            color: white;
        }

        .contact-form input,
        .contact-form textarea {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 15px;
        }

        .contact-form textarea {
            height: 120px;
            resize: vertical;
        }

        .contact-form button {
            background: #4b2e1e;
            color: white;
            padding: 13px 25px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }

        footer {
            background: #4b2e1e;
            color: white;
            text-align: center;
            padding: 25px;
        }

        footer h3 {
            color: #d9a441;
            margin-bottom: 10px;
        }

        footer p {
            margin: 8px 0;
        }

        @media screen and (max-width: 768px) {
            .navbar {
                flex-direction: column;
                align-items: center;
                gap: 15px;
            }

            .services-container,
            .projects-container {
                grid-template-columns: 1fr;
            }

            .hero h2 {
                font-size: 28px;
            }

            .hero-btn {
                display: block;
                max-width: 220px;
                margin: 12px auto;
            }

            section {
                padding: 30px 15px;
            }

            .service-card img,
            .project-card img {
                height: 220px;
            }
        }
    </style>
</head>

<body>

    <header>
        <div class="logo">
            <span class="logo-icon">🪚</span>
            <h1>God's First Carpentry Shop</h1>
        </div>
        <p>Quality Craftsmanship, Beautiful Designs.</p>
    </header>

    <nav class="navbar">
        <a href="#home">Home</a>
        <a href="#services">Services</a>
        <a href="#projects">Our Projects</a>
        <a href="#contact">Contact Us</a>
    </nav>

    <section id="home" class="hero">
        <div class="hero-content">
            <h2>Welcome to God's First Carpentry Shop</h2>

            <p>
                We create beautiful, strong and durable
                wooden furniture to make your home and
                office special.
            </p>

            <a href="#projects" class="hero-btn">
                View Our Projects
            </a>

            <a href="#contact" class="hero-btn">
                Contact Us
            </a>
        </div>
    </section>

    <section id="services">
        <h2>Our Services</h2>

        <p>We provide quality carpentry and furniture services.</p>

        <div class="services-container">

            <div class="service-card">
                <img width="736" height="981" alt="door" src="https://github.com/user-attachments/assets/f99d8d6e-4312-492e-9c05-32207dbd6d15" />

                <h3>Wooden Doors</h3>
                <p>Beautiful and durable wooden doors.</p>
            </div>

            <div class="service-card">
                <img width="736" height="1088" alt="wardrobe" src="https://github.com/user-attachments/assets/637232b2-663c-4a2c-a425-39bf766d5215" />

                <h3>Wardrobes</h3>
                <p>Quality wardrobes for your bedroom.</p>
            </div>

            <div class="service-card">
                <img width="432" height="768" alt="kitchen" src="https://github.com/user-attachments/assets/04faa2d8-9252-41ed-aca6-e489609522d6" />

                <h3>Kitchen Cabinets</h3>
                <p>Modern and attractive kitchen cabinets.</p>
            </div>

            <div class="service-card">
                <img width="735" height="490" alt="bed" src="https://github.com/user-attachments/assets/f8557315-591e-4024-8421-53f05c42d67a" />

                <h3>Beds</h3>
                <p>Strong and comfortable wooden beds.</p>
            </div>

            <div class="service-card">
                <img width="735" height="609" alt="table" src="https://github.com/user-attachments/assets/a3bbe48f-b705-415c-a325-ae10fd67517b" />

                <h3>Tables</h3>
                <p>Beautiful tables for homes and offices.</p>
            </div>

            <div class="service-card">
                <img width="736" height="736" alt="office" src="https://github.com/user-attachments/assets/198db06a-7011-4e16-a29a-f899b0b37a64" />

                <h3>Office Furniture</h3>
                <p>Professional furniture for your workplace.</p>
            </div>

        </div>
    </section>

    <section id="projects">
        <h2>Our Projects</h2>

        <p>Take a look at some of our carpentry work.</p>

        <div class="projects-container">

            <div class="project-card">
                <img src="./images/door.jpg" alt="Door project">
                <h3>Door Design</h3>
            </div>

            <div class="project-card">
                <img src="./images/wardrobe.jpg" alt="Wardrobe project">
                <h3>Wardrobe Design</h3>
            </div>

            <div class="project-card">
                <img src="./images/kitchen.jpg" alt="Kitchen project">
                <h3>Kitchen Cabinet</h3>
            </div>

            <div class="project-card">
                <img src="./images/bed.jpg" alt="Bed project">
                <h3>Bed Design</h3>
            </div>

            <div class="project-card">
                <img src="./images/table.jpg" alt="Table project">
                <h3>Table Design</h3>
            </div>

            <div class="project-card">
                <img src="./images/office.jpg" alt="Office project">
                <h3>Office Furniture</h3>
            </div>

        </div>
    </section>

    <section id="contact">
        <h2>Contact God's First Carpentry Shop</h2>

        <p>
            Do you need quality wooden furniture?
            Contact us today for enquiries and orders.
        </p>

        <div class="contact-details">
            <h3>Our Location</h3>
            <p>Ghana</p>

            <h3>Phone Number</h3>
            <p>+233 24 492 7330</p>

            <a
                href="https://wa.me/233244927330"
                class="whatsapp-btn"
                target="_blank"
                rel="noopener noreferrer">
                Chat With Us on WhatsApp
            </a>
        </div>

        <div class="contact-form">
            <h2>Send Us an Enquiry</h2>

            <form id="enquiryForm">

                <input
                    type="text"
                    id="customerName"
                    placeholder="Your Full Name"
                    required>

                <input
                    type="tel"
                    id="customerPhone"
                    placeholder="Your Phone Number"
                    required>

                <textarea
                    id="customerMessage"
                    placeholder="What furniture do you need?"
                    required></textarea>

                <button type="submit">
                    Send Enquiry
                </button>

            </form>
        </div>
    </section>

    <footer>
        <h3>God's First Carpentry Shop</h3>
        <p>Quality Craftsmanship, Beautiful Designs.</p>
        <p>Location: Ghana</p>
        <p>Phone: +233 24 492 7330</p>
        <p>
            &copy; 2026 God's First Carpentry Shop.
            All Rights Reserved.
        </p>
    </footer>

    <script>
        const enquiryForm = document.getElementById("enquiryForm");

        enquiryForm.addEventListener("submit", function(event) {
            event.preventDefault();

            const name = document.getElementById("customerName").value;
            const phone = document.getElementById("customerPhone").value;
            const message = document.getElementById("customerMessage").value;

            const whatsappNumber = "233244927330";

            const whatsappMessage =
                "Hello God's First Carpentry Shop!" +
                "\nMy Name: " + name +
                "\nMy Phone Number: " + phone +
                "\nMy Enquiry: " + message;

            const whatsappURL =
                "https://wa.me/" + whatsappNumber +
                "?text=" + encodeURIComponent(whatsappMessage);

            window.open(whatsappURL, "_blank");
        });
    </script>

</body>
</html>
