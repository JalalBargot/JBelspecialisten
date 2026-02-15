# JBelspecialisten
<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JBelspecialisten</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    background: #0a0a0a;
    color: white;
    scroll-behavior: smooth;
}

/* HEADER */
header {
    background: rgba(0,0,0,0.8);
    backdrop-filter: blur(10px);
    padding: 20px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid rgba(212,175,55,0.3);
}

.logo {
    display: flex;
    align-items: center;
    font-size: 22px;
    font-weight: 700;
    color: #d4af37;
}

.logo span {
    font-size: 28px;
    margin-right: 10px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    transition: 0.3s;
}

nav a:hover {
    color: #d4af37;
}

/* HERO */
.hero {
    height: 90vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 20px;
    background: radial-gradient(circle at center, #1a1a1a 0%, #000 70%);
}

.hero h1 {
    font-size: 48px;
    color: #d4af37;
    animation: fadeUp 1.5s ease;
}

.hero p {
    max-width: 650px;
    margin: 20px 0;
    color: #ccc;
    animation: fadeUp 2s ease;
}

.button {
    background: linear-gradient(45deg, #d4af37, #b8962e);
    color: black;
    padding: 15px 35px;
    border-radius: 50px;
    text-decoration: none;
    font-weight: bold;
    margin: 10px;
    transition: 0.4s;
    box-shadow: 0 0 15px rgba(212,175,55,0.6);
}

.button:hover {
    transform: scale(1.1);
    box-shadow: 0 0 25px rgba(212,175,55,0.9);
}

/* SERVICES */
.section {
    padding: 100px 20px;
    text-align: center;
}

.section h2 {
    color: #d4af37;
    margin-bottom: 50px;
    font-size: 32px;
}

.services {
    display: flex;
    justify-content: center;
    gap: 40px;
    flex-wrap: wrap;
}

.card {
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(212,175,55,0.2);
    padding: 40px;
    width: 300px;
    border-radius: 20px;
    backdrop-filter: blur(15px);
    transition: 0.4s;
}

.card:hover {
    transform: translateY(-15px);
    border: 1px solid #d4af37;
    box-shadow: 0 0 30px rgba(212,175,55,0.4);
}

.card h3 {
    color: #d4af37;
    margin-bottom: 15px;
}

/* CONTACT */
.contact {
    max-width: 600px;
    margin: auto;
}

input, textarea {
    width: 100%;
    padding: 15px;
    margin: 10px 0;
    border-radius: 10px;
    border: none;
    outline: none;
}

iframe {
    width: 100%;
    height: 300px;
    border: 0;
    margin-top: 30px;
    border-radius: 15px;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 30px;
    background: #000;
    color: #777;
    margin-top: 50px;
}

/* ANIMATION */
@keyframes fadeUp {
    from { opacity: 0; transform: translateY(40px); }
    to { opacity: 1; transform: translateY(0); }
}

/* RESPONSIVE */
@media(max-width:768px){
    .hero h1 { font-size: 32px; }
}
</style>
</head>

<body>

<header>
    <div class="logo">
        <span>⚡</span> JBelspecialisten
    </div>
    <nav>
        <a href="#">Hem</a>
        <a href="#tjanster">Tjänster</a>
        <a href="#kontakt">Kontakt</a>
    </nav>
</header>

<section class="hero">
    <h1>Exklusiva Elinstallationer i Karlstad</h1>
    <p>
        JBelspecialisten erbjuder professionella elinstallationer, service och jour med högsta kvalitet och säkerhet.
    </p>
    <div>
        <a href="tel:+46735342448" class="button">Ring 0735342448</a>
        <a href="https://wa.me/46735342448" class="button">WhatsApp</a>
    </div>
</section>

<section id="tjanster" class="section">
    <h2>Våra Tjänster</h2>
    <div class="services">
        <div class="card">
            <h3>Elinstallationer</h3>
            <p>Installation av el i bostäder och kommersiella fastigheter.</p>
        </div>
        <div class="card">
            <h3>Service & Underhåll</h3>
            <p>Professionell felsökning och löpande underhåll.</p>
        </div>
        <div class="card">
            <h3>Jourservice</h3>
            <p>Snabb hjälp vid akuta elproblem i Karlstad.</p>
        </div>
    </div>
</section>

<section id="kontakt" class="section">
    <h2>Kontakta Oss</h2>
    <div class="contact">
        <input type="text" placeholder="Namn">
        <input type="email" placeholder="E-post">
        <textarea rows="5" placeholder="Meddelande"></textarea>
        <a href="mailto:info@jbelspecialisten.se" class="button">Skicka</a>

        <iframe src="https://www.google.com/maps?q=Karlstad&output=embed"></iframe>
    </div>
</section>

<footer>
    © 2026 JBelspecialisten – Alla rättigheter förbehållna.
</footer>

</body>
</html>
