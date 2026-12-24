<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>The Detailing Boys | Premium Car Detailing Ahmedabad</title>

<meta name="description" content="The Detailing Boys Ahmedabad offers premium car detailing, ceramic coating, PPF, paint correction, interior detailing and vehicle protection services.">

<meta name="keywords" content="Car detailing Ahmedabad, Ceramic coating Ahmedabad, PPF Ahmedabad, Car polishing, Paint protection film">

<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap');

:root {
    --gold: #d6b46a;
    --black: #080808;
    --card: #151515;
    --white: #ffffff;
    --grey: #aaaaaa;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'Montserrat', sans-serif;
    background: var(--black);
    color: white;
    line-height: 1.7;
}

a {
    text-decoration: none;
    color: inherit;
}

img {
    width: 100%;
    display: block;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: auto;
}

.gold {
    color: var(--gold);
}

/* NAVIGATION */

header {
    position: sticky;
    top: 0;
    z-index: 1000;
    background: rgba(5,5,5,0.96);
    border-bottom: 1px solid #292929;
    backdrop-filter: blur(12px);
}

.navbar {
    min-height: 85px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.logo {
    font-size: 21px;
    font-weight: 900;
    color: var(--gold);
    letter-spacing: 1px;
}

.logo span {
    display: block;
    color: white;
    font-size: 9px;
    letter-spacing: 5px;
    text-align: center;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 23px;
    font-size: 12px;
    font-weight: 700;
}

.nav-links a:hover {
    color: var(--gold);
}

.btn {
    display: inline-block;
    background: var(--gold);
    color: #080808;
    padding: 13px 24px;
    border-radius: 3px;
    font-size: 12px;
    font-weight: 800;
    border: 1px solid var(--gold);
    transition: .3s;
    cursor: pointer;
}

.btn:hover {
    background: transparent;
    color: var(--gold);
}

/* HERO */

.hero {
    min-height: 680px;
    display: flex;
    align-items: center;
    background:
    linear-gradient(90deg,rgba(0,0,0,.95),rgba(0,0,0,.4)),
    url('https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=2000&q=85');
    background-size: cover;
    background-position: center;
}

.hero-content {
    max-width: 750px;
    padding: 100px 0;
}

.tag {
    color: var(--gold);
    letter-spacing: 4px;
    font-size: 12px;
    font-weight: 800;
}

.hero h1 {
    font-size: clamp(42px, 7vw, 78px);
    line-height: 1.12;
    margin: 22px 0;
    font-weight: 900;
}

.hero p {
    color: #cccccc;
    max-width: 550px;
    margin-bottom: 30px;
    font-size: 15px;
}

.hero-buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.btn-outline {
    border: 1px solid var(--gold);
    color: white;
    padding: 13px 24px;
    font-size: 12px;
    font-weight: 700;
}

.btn-outline:hover {
    background: var(--gold);
    color: black;
}

/* GENERAL SECTION */

section {
    padding: 90px 0;
}

.section-heading {
    text-align: center;
    margin-bottom: 45px;
}

.section-heading h2 {
    font-size: clamp(28px, 4vw, 42px);
    margin: 10px 0;
    font-weight: 900;
}

.section-heading p {
    color: var(--grey);
    font-size: 14px;
}

.line {
    height: 3px;
    width: 65px;
    background: var(--gold);
    margin: 15px auto;
}

/* ABOUT */

.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.about-img img {
    height: 420px;
    object-fit: cover;
    border-radius: 5px;
}

.about-text h2 {
    font-size: 35px;
    line-height: 1.3;
    margin: 15px 0;
}

.about-text p {
    color: var(--grey);
    margin-bottom: 18px;
    font-size: 14px;
}

/* SERVICES */

.services {
    background: #101010;
}

.service-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.service-card {
    background: var(--card);
    border: 1px solid #292929;
    transition: .3s;
    overflow: hidden;
}

.service-card:hover {
    transform: translateY(-7px);
    border-color: var(--gold);
}

.service-card img {
    height: 210px;
    object-fit: cover;
}

.service-info {
    padding: 24px;
}

.service-info h3 {
    color: var(--gold);
    font-size: 18px;
    margin-bottom: 10px;
}

.service-info p {
    color: var(--grey);
    font-size: 13px;
}

/* WHY US */

.why-grid {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 20px;
}

.why-card {
    text-align: center;
    padding: 30px 15px;
    background: var(--card);
    border: 1px solid #292929;
}

.why-card .icon {
    font-size: 35px;
    margin-bottom: 15px;
}

.why-card h3 {
    color: var(--gold);
    font-size: 15px;
    margin-bottom: 10px;
}

.why-card p {
    font-size: 12px;
    color: var(--grey);
}

/* PROCESS */

.process {
    background: #101010;
}

.process-grid {
    display: grid;
    grid-template-columns: repeat(4,1fr);
    gap: 20px;
}

.process-card {
    text-align: center;
    padding: 25px 15px;
}

.process-number {
    width: 55px;
    height: 55px;
    border: 1px solid var(--gold);
    color: var(--gold);
    border-radius: 50%;
    display: grid;
    place-items: center;
    margin: auto auto 18px;
    font-weight: 900;
}

.process-card h3 {
    font-size: 16px;
    margin-bottom: 10px;
}

.process-card p {
    color: var(--grey);
    font-size: 12px;
}

/* GALLERY */

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 15px;
}

.gallery-grid img {
    height: 240px;
    object-fit: cover;
    border-radius: 4px;
    transition: .3s;
}

.gallery-grid img:hover {
    transform: scale(1.025);
}

/* CTA */

.cta {
    text-align: center;
    background:
    linear-gradient(rgba(0,0,0,.82),rgba(0,0,0,.9)),
    url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1800&q=85');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

.cta h2 {
    font-size: clamp(30px,5vw,48px);
    margin: 15px 0;
}

.cta p {
    color: #ccc;
    margin-bottom: 25px;
}

/* BOOKING */

.booking {
    background: #101010;
}

.booking-box {
    max-width: 750px;
    margin: auto;
    background: var(--card);
    border: 1px solid #333;
    padding: 35px;
}

.booking-box h3 {
    font-size: 25px;
    margin-bottom: 20px;
    color: var(--gold);
}

input, select, textarea {
    width: 100%;
    padding: 15px;
    margin-bottom: 15px;
    background: #080808;
    border: 1px solid #444;
    color: white;
    font-family: inherit;
    outline: none;
    border-radius: 3px;
}

input:focus, select:focus, textarea:focus {
    border-color: var(--gold);
}

textarea {
    resize: vertical;
    min-height: 100px;
}

/* FAQ */

.faq-item {
    max-width: 800px;
    margin: 12px auto;
    background: var(--card);
    border: 1px solid #292929;
    padding: 20px;
}

.faq-item summary {
    cursor: pointer;
    color: var(--gold);
    font-weight: 700;
}

.faq-item p {
    color: var(--grey);
    padding-top: 15px;
    font-size: 13px;
}

/* CONTACT */

.contact-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 20px;
}

.contact-card {
    padding: 28px;
    background: var(--card);
    text-align: center;
    border: 1px solid #292929;
}

.contact-card h3 {
    color: var(--gold);
    margin-bottom: 10px;
}

.contact-card p {
    color: var(--grey);
    font-size: 13px;
}

.contact-card a:hover {
    color: var(--gold);
}

/* FOOTER */

footer {
    background: #050505;
    border-top: 1px solid #292929;
    padding: 50px 0 20px;
}

.footer-content {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    gap: 40px;
}

footer h3 {
    color: var(--gold);
    margin-bottom: 15px;
}

footer p, footer a {
    color: var(--grey);
    font-size: 12px;
    display: block;
    margin-bottom: 8px;
}

footer a:hover {
    color: var(--gold);
}

.copyright {
    text-align: center;
    border-top: 1px solid #292929;
    margin-top: 35px;
    padding-top: 20px;
    font-size: 11px;
    color: #777;
}

/* FLOATING WHATSAPP */

.whatsapp-float {
    position: fixed;
    bottom: 22px;
    right: 20px;
    z-index: 2000;
    background: #20c968;
    color: white;
    border-radius: 50px;
    padding: 13px 18px;
    font-size: 13px;
    font-weight: 800;
    box-shadow: 0 5px 25px #000;
}

/* MOBILE */

@media(max-width:850px) {

    .nav-links {
        display: none;
    }

    .navbar {
        min-height: 72px;
    }

    .hero {
        min-height: 580px;
        background-position: 60% center;
    }

    .about-grid {
        grid-template-columns: 1fr;
    }

    .service-grid {
        grid-template-columns: repeat(2,1fr);
    }

    .why-grid {
        grid-template-columns: repeat(2,1fr);
    }

    .process-grid {
        grid-template-columns: repeat(2,1fr);
    }

    .gallery-grid {
        grid-template-columns: repeat(2,1fr);
    }

    .contact-grid {
        grid-template-columns: 1fr;
    }

    .footer-content {
        grid-template-columns: 1fr;
    }
}

@media(max-width:480px) {

    section {
        padding: 65px 0;
    }

    .service-grid {
        grid-template-columns: 1fr;
    }

    .hero h1 {
        font-size: 43px;
    }

    .booking-box {
        padding: 20px;
    }

    .gallery-grid img {
        height: 160px;
    }

    .logo {
        font-size: 17px;
    }
}

</style>
</head>

<body>

<!-- HEADER -->

<header>
<div class="container navbar">

<a href="#home" class="logo">
THE DETAILING BOYS
<span>PREMIUM AUTOMOTIVE CARE</span>
</a>

<nav class="nav-links">
<a href="#home">HOME</a>
<a href="#about">ABOUT</a>
<a href="#services">SERVICES</a>
<a href="#gallery">GALLERY</a>
<a href="#contact">CONTACT</a>
<a href="#booking" class="btn">BOOK NOW</a>
</nav>

<a href="#booking" class="btn">BOOK NOW</a>

</div>
</header>


<!-- HERO -->

<section class="hero" id="home">
<div class="container hero-content">

<div class="tag">AHMEDABAD'S PREMIUM CAR CARE</div>

<h1>
YOUR CAR.<br>
OUR <span class="gold">PASSION.</span><br>
PERFECTION.
</h1>

<p>
Experience premium automotive detailing, advanced paint protection
and exceptional car care. We bring back the beauty, shine and
protection your vehicle deserves.
</p>

<div class="hero-buttons">
<a href="#services" class="btn">EXPLORE SERVICES</a>
<a href="#booking" class="btn-outline">BOOK AN APPOINTMENT</a>
</div>

</div>
</section>


<!-- ABOUT -->

<section id="about">
<div class="container about-grid">

<div class="about-img">
<img src="https://images.unsplash.com/photo-1607860108855-64acf2078ed9?auto=format&fit=crop&w=1000&q=85" alt="Professional car detailing">
</div>

<div class="about-text">

<div class="tag">ABOUT OUR BRAND</div>

<h2>
WE DON'T JUST CLEAN CARS.<br>
WE <span class="gold">PERFECT</span> THEM.
</h2>

<p>
Welcome to The Detailing Boys, your destination for premium
automotive detailing and vehicle care in Ahmedabad, Gujarat.
</p>

<p>
We specialize in ceramic coating, Paint Protection Film (PPF),
paint correction, interior and exterior detailing, and professional
car care solutions.
</p>

<p>
Our approach is simple: attention to detail, quality workmanship
and care for every vehicle that comes to us.
</p>

<a href="#booking" class="btn">GET IN TOUCH</a>

</div>
</div>
</section>


<!-- SERVICES -->

<section class="services" id="services">
<div class="container">

<div class="section-heading">
<div class="tag">WHAT WE OFFER</div>
<h2>OUR <span class="gold">PREMIUM SERVICES</span></h2>
<div class="line"></div>
<p>Complete automotive care and protection solutions.</p>
</div>

<div class="service-grid">

<div class="service-card">
<img src="https://images.unsplash.com/photo-1607860108855-64acf2078ed9?auto=format&fit=crop&w=800&q=85" alt="Ceramic coating">
<div class="service-info">
<h3>Ceramic Coating</h3>
<p>Advanced paint protection that enhances gloss, smoothness and helps protect your vehicle's exterior.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=85" alt="Paint protection film">
<div class="service-info">
<h3>Paint Protection Film (PPF)</h3>
<p>Transparent protective film designed to help shield your vehicle's paint from road debris and everyday scratches.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=800&q=85" alt="Graphene coating">
<div class="service-info">
<h3>Graphene Coating</h3>
<p>Premium surface protection designed to enhance shine and make routine maintenance easier.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1601362840469-51e4d8d58785?auto=format&fit=crop&w=800&q=85" alt="Interior detailing">
<div class="service-info">
<h3>Interior Detailing</h3>
<p>Detailed cleaning and care for seats, carpets, dashboard, door panels and interior surfaces.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1600705722905-a2f8a1c8a1b3?auto=format&fit=crop&w=800&q=85" alt="Exterior detailing">
<div class="service-info">
<h3>Exterior Detailing</h3>
<p>Professional exterior cleaning, surface care and finishing for a refreshed appearance.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1613214150384-8d6e5f3f3e6d?auto=format&fit=crop&w=800&q=85" alt="Paint correction">
<div class="service-info">
<h3>Paint Correction</h3>
<p>Machine polishing processes to reduce the appearance of swirl marks and paint imperfections.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1600705722905-a2f8a1c8a1b3?auto=format&fit=crop&w=800&q=85" alt="Car polishing">
<div class="service-info">
<h3>Car Rubbing & Polishing</h3>
<p>Professional polishing to improve paint clarity, smoothness and overall appearance.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1487754180451-c456f719a1fc?auto=format&fit=crop&w=800&q=85" alt="Engine bay cleaning">
<div class="service-info">
<h3>Engine Bay Detailing</h3>
<p>Careful cleaning and detailing of accessible engine bay surfaces.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1485291571150-772bcfc10da5?auto=format&fit=crop&w=800&q=85" alt="Wheel detailing">
<div class="service-info">
<h3>Alloy & Wheel Detailing</h3>
<p>Specialized cleaning and finishing for wheels, rims and tyres.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1493238792000-8113da705763?auto=format&fit=crop&w=800&q=85" alt="Headlight restoration">
<div class="service-info">
<h3>Headlight Restoration</h3>
<p>Cleaning and restoration services to improve the appearance of dull or cloudy headlights.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&fit=crop&w=800&q=85" alt="Glass treatment">
<div class="service-info">
<h3>Glass Treatment</h3>
<p>Glass cleaning and available hydrophobic protection treatments for improved visibility and maintenance.</p>
</div>
</div>

<div class="service-card">
<img src="https://images.unsplash.com/photo-1507136566006-cfc505b114fc?auto=format&fit=crop&w=800&q=85" alt="Deep cleaning">
<div class="service-info">
<h3>Deep Cleaning & Car Spa</h3>
<p>Thorough vehicle cleaning for a refreshed and well-maintained appearance inside and out.</p>
</div>
</div>

</div>
</div>
</section>


<!-- WHY CHOOSE US -->

<section>
<div class="container">

<div class="section-heading">
<div class="tag">THE DIFFERENCE</div>
<h2>WHY CHOOSE <span class="gold">US?</span></h2>
<div class="line"></div>
</div>

<div class="why-grid">

<div class="why-card">
<div class="icon">✦</div>
<h3>Attention to Detail</h3>
<p>We focus on the little details that make a big difference.</p>
</div>

<div class="why-card">
<div class="icon">◆</div>
<h3>Quality Products</h3>
<p>Professional products selected for vehicle care and protection.</p>
</div>

<div class="why-card">
<div class="icon">✧</div>
<h3>Professional Care</h3>
<p>Careful workmanship and attention throughout the process.</p>
</div>

<div class="why-card">
<div class="icon">★</div>
<h3>Customer First</h3>
<p>Our goal is a positive experience and quality service.</p>
</div>

</div>
</div>
</section>


<!-- PROCESS -->

<section class="process">
<div class="container">

<div class="section-heading">
<div class="tag">HOW WE WORK</div>
<h2>OUR <span class="gold">PROCESS</span></h2>
<div class="line"></div>
</div>

<div class="process-grid">

<div class="process-card">
<div class="process-number">01</div>
<h3>Consultation</h3>
<p>Tell us about your vehicle and the service you need.</p>
</div>

<div class="process-card">
<div class="process-number">02</div>
<h3>Inspection</h3>
<p>We assess your vehicle and discuss suitable solutions.</p>
</div>

<div class="process-card">
<div class="process-number">03</div>
<h3>Professional Care</h3>
<p>Our team carries out the agreed detailing work.</p>
</div>

<div class="process-card">
<div class="process-number">04</div>
<h3>Final Delivery</h3>
<p>We review the completed work with you.</p>
</div>

</div>
</div>
</section>


<!-- GALLERY -->

<section id="gallery">
<div class="container">

<div class="section-heading">
<div class="tag">OUR AUTOMOTIVE WORLD</div>
<h2>THE <span class="gold">DETAILING GALLERY</span></h2>
<div class="line"></div>
<p>A glimpse of premium automotive beauty.</p>
</div>

<div class="gallery-grid">

<img src="https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=800&q=85" alt="Luxury car">

<img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=85" alt="Sports car">

<img src="https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?auto=format&fit=crop&w=800&q=85" alt="Premium car">

<img src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&fit=crop&w=800&q=85" alt="Luxury automotive">

<img src="https://images.unsplash.com/photo-1494976388531-d1058494cdd8?auto=format&fit=crop&w=800&q=85" alt="Car exterior">

<img src="https://images.unsplash.com/photo-1507136566006-cfc505b114fc?auto=format&fit=crop&w=800&q=85" alt="Automotive detail">

</div>

<p style="text-align:center;color:#999;font-size:11px;margin-top:18px;">
Gallery images are illustrative. Replace them with actual photos of your completed work.
</p>

</div>
</section>


<!-- CALL TO ACTION -->

<section class="cta">
<div class="container">

<div class="tag">GIVE YOUR CAR THE CARE IT DESERVES</div>

<h2>READY FOR THE <span class="gold">ULTIMATE SHINE?</span></h2>

<p>Book your appointment with The Detailing Boys today.</p>

<a href="#booking" class="btn">BOOK YOUR SERVICE</a>

</div>
</section>


<!-- BOOKING FORM -->

<section class="booking" id="booking">
<div class="container">

<div class="section-heading">
<div class="tag">LET'S GET STARTED</div>
<h2>BOOK AN <span class="gold">APPOINTMENT</span></h2>
<div class="line"></div>
<p>Share your details and our team will connect with you.</p>
</div>

<div class="booking-box">

<h3>Vehicle Service Booking</h3>

<form id="bookingForm">

<input type="text" id="name" placeholder="Your Full Name" required>

<input type="tel" id="phone" placeholder="Your Phone Number" required>

<input type="text" id="car" placeholder="Car Model (e.g. BMW, Creta, Thar)" required>

<select id="service" required>
<option value="">Select Your Service</option>
<option>Ceramic Coating</option>
<option>Paint Protection Film (PPF)</option>
<option>Graphene Coating</option>
<option>Interior Detailing</option>
<option>Exterior Detailing</option>
<option>Paint Correction</option>
<option>Car Rubbing & Polishing</option>
<option>Engine Bay Detailing</option>
<option>Alloy & Wheel Detailing</option>
<option>Headlight Restoration</option>
<option>Glass Treatment</option>
<option>Deep Cleaning & Car Spa</option>
<option>Multiple Services</option>
<option>Other Enquiry</option>
</select>

<textarea id="message" placeholder="Tell us more about your requirements"></textarea>

<button type="submit" class="btn" style="width:100%;">
SEND BOOKING REQUEST ON WHATSAPP
</button>

</form>

</div>
</div>
</section>


<!-- FAQ -->

<section>
<div class="container">

<div class="section-heading">
<div class="tag">HAVE QUESTIONS?</div>
<h2>FREQUENTLY ASKED <span class="gold">QUESTIONS</span></h2>
<div class="line"></div>
</div>

<details class="faq-item">
<summary>What is ceramic coating?</summary>
<p>Ceramic coating is a liquid surface protection treatment that bonds with the vehicle's paint to enhance gloss and provide a protective layer.</p>
</details>

<details class="faq-item">
<summary>What is PPF?</summary>
<p>Paint Protection Film is a transparent protective film applied to vehicle paint to help protect against stone chips, scratches and everyday road damage.</p>
</details>

<details class="faq-item">
<summary>How can I book a service?</summary>
<p>You can use our website booking form or directly contact us through WhatsApp or phone.</p>
</details>

<details class="faq-item">
<summary>Do you provide interior and exterior detailing?</summary>
<p>Yes. Contact our team to discuss available interior and exterior detailing packages.</p>
</details>

<details class="faq-item">
<summary>How much does ceramic coating or PPF cost?</summary>
<p>Pricing depends on your vehicle model, selected product and coverage. Contact us for a quotation.</p>
</details>

<details class="faq-item">
<summary>Where are you located?</summary>
<p>We serve customers in Ahmedabad, Gujarat. Contact us for our exact workshop location.</p>
</details>

</div>
</section>


<!-- CONTACT -->

<section id="contact" style="background:#101010;">
<div class="container">

<div class="section-heading">
<div class="tag">GET IN TOUCH</div>
<h2>CONTACT <span class="gold">THE DETAILING BOYS</span></h2>
<div class="line"></div>
<p>Let's make your car look extraordinary.</p>
</div>

<div class="contact-grid">

<div class="contact-card">
<h3>CALL US</h3>
<p>
<a href="tel:+916351098181">+91 63510 98181</a><br>
<a href="tel:+919173327602">+91 91733 27602</a>
</p>
</div>

<div class="contact-card">
<h3>WHATSAPP</h3>
<p>
<a href="https://wa.me/916351098181" target="_blank">WhatsApp Number 1</a><br>
<a href="https://wa.me/919173327602" target="_blank">WhatsApp Number 2</a>
</p>
</div>

<div class="contact-card">
<h3>OUR LOCATION</h3>
<p>Ahmedabad, Gujarat, India</p>
<a href="https://www.google.com/maps/search/?api=1&query=car+detailing+Ahmedabad" target="_blank" class="gold">Find Us on Maps →</a>
</div>

</div>
</div>
</section>


<!-- FOOTER -->

<footer>
<div class="container">

<div class="footer-content">

<div>
<h3>THE DETAILING BOYS</h3>
<p>
Premium automotive detailing and car care in Ahmedabad.
Protect your paint, enhance your shine and elevate your drive.
</p>
</div>

<div>
<h3>QUICK LINKS</h3>
<a href="#home">Home</a>
<a href="#about">About Us</a>
<a href="#services">Our Services</a>
<a href="#gallery">Gallery</a>
<a href="#booking">Book Now</a>
</div>

<div>
<h3>CONTACT</h3>
<a href="tel:+916351098181">6351098181</a>
<a href="tel:+919173327602">9173327602</a>
<a href="https://wa.me/916351098181">WhatsApp</a>
<p>Ahmedabad, Gujarat</p>
</div>

</div>

<div class="copyright">
© 2026 The Detailing Boys. All Rights Reserved.<br>
PROTECT YOUR PAINT. ELEVATE YOUR DRIVE.
</div>

</div>
</footer>


<!-- FLOATING WHATSAPP BUTTON -->

<a class="whatsapp-float"
href="https://wa.me/916351098181?text=Hello%20The%20Detailing%20Boys%2C%20I%20want%20to%20know%20about%20your%20services."
target="_blank">
☘ WhatsApp Us
</a>


<!-- JAVASCRIPT -->

<script>

document.getElementById("bookingForm").addEventListener("submit", function(e) {

    e.preventDefault();

    const name = document.getElementById("name").value;
    const phone = document.getElementById("phone").value;
    const car = document.getElementById("car").value;
    const service = document.getElementById("service").value;
    const message = document.getElementById("message").value;

    const text =
    "Hello The Detailing Boys!%0A%0A" +
    "I want to book a service.%0A%0A" +
    "Name: " + encodeURIComponent(name) + "%0A" +
    "Phone: " + encodeURIComponent(phone) + "%0A" +
    "Car Model: " + encodeURIComponent(car) + "%0A" +
    "Service: " + encodeURIComponent(service) + "%0A" +
    "Requirements: " + encodeURIComponent(message);

    window.open("https://wa.me/916351098181?text=" + text, "_blank");

});

</script>

</body>
</html>

<!--
**The-detailing-boys/The-detailing-boys** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
