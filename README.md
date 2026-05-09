<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Portfolio d'étudiant en cybersécurité - Projets, compétences et contact">
    <title>Portfolio Cybersécurité - PAPA AMADY DIA</title>
    <!-- Bootstrap 5 + Font Awesome + Google Fonts -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #f8f9fa;
        }
        :root {
            --primary: #0d6efd;    /* bleu moderne */
            --primary-dark: #0a58ca;
            --secondary: #2c3e50;
            --dark: #1e2a36;
            --light: #f8f9fa;
            --gray: #6c757d;
        }
        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .fade-up {
            animation: fadeInUp 0.6s ease forwards;
        }
        /* Navbar */
        .navbar {
            background-color: rgba(30, 42, 54, 0.95) !important;
            backdrop-filter: blur(8px);
            transition: all 0.3s;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        .navbar-brand {
            font-weight: 700;
            font-size: 1.5rem;
            letter-spacing: -0.5px;
        }
        .nav-link {
            font-weight: 500;
            transition: 0.2s;
        }
        .nav-link:hover {
            color: var(--primary) !important;
        }
        /* Hero section */
        .hero {
            background: linear-gradient(135deg, #0a2540 0%, #1e3a5f 100%);
            color: white;
            padding: 8rem 0 5rem;
            margin-top: 56px;
            position: relative;
            overflow: hidden;
        }
        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -20%;
            width: 80%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0) 70%);
            transform: rotate(25deg);
            pointer-events: none;
        }
        .hero img {
            width: 180px;
            border-radius: 50%;
            border: 5px solid rgba(255,255,255,0.3);
            box-shadow: 0 20px 30px -10px rgba(0,0,0,0.3);
            transition: 0.3s;
        }
        .hero img:hover {
            transform: scale(1.02);
            border-color: var(--primary);
        }
        .btn-custom {
            background-color: var(--primary);
            color: white;
            border-radius: 50px;
            padding: 0.75rem 2rem;
            font-weight: 600;
            transition: 0.2s;
            border: none;
        }
        .btn-custom:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(13,110,253,0.3);
        }
        .btn-outline-custom {
            border: 2px solid var(--primary);
            color: var(--primary);
            border-radius: 50px;
            padding: 0.7rem 1.8rem;
            font-weight: 600;
            background: transparent;
            transition: 0.2s;
        }
        .btn-outline-custom:hover {
            background-color: var(--primary);
            color: white;
            transform: translateY(-2px);
        }
        /* Section titles */
        .section-title {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
        }
        .section-title:after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 60px;
            height: 4px;
            background: var(--primary);
            border-radius: 2px;
        }
        /* Skills cards */
        .skill-card {
            background: white;
            border-radius: 1rem;
            padding: 1.5rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
            height: 100%;
            border: 1px solid rgba(0,0,0,0.05);
        }
        .skill-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            border-color: var(--primary);
        }
        .skill-icon {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }
        .progress {
            height: 8px;
            border-radius: 10px;
            background-color: #e9ecef;
        }
        .progress-bar {
            background-color: var(--primary);
            border-radius: 10px;
        }
        /* Portfolio items */
        .portfolio-card {
            background: white;
            border-radius: 1rem;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0,0,0,0.05);
            transition: 0.3s;
            height: 100%;
        }
        .portfolio-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -12px rgba(0,0,0,0.2);
        }
        .portfolio-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            transition: 0.5s;
        }
        .portfolio-card:hover img {
            transform: scale(1.03);
        }
        /* Contact form */
        .contact-form {
            background: white;
            border-radius: 1.5rem;
            padding: 2rem;
            box-shadow: 0 20px 35px -10px rgba(0,0,0,0.1);
        }
        .form-control, .form-floating label {
            font-weight: 400;
        }
        .form-control:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 0.2rem rgba(13,110,253,0.25);
        }
        /* Footer */
        footer {
            background-color: var(--dark);
            color: #adb5bd;
        }
        footer a {
            color: #adb5bd;
            transition: 0.2s;
        }
        footer a:hover {
            color: var(--primary);
        }
        .copyright {
            background-color: #0f1720;
        }
        /* Responsive */
        @media (max-width: 768px) {
            .hero {
                padding: 5rem 0 3rem;
                text-align: center;
            }
            .section-title {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

<!-- Navigation -->
<nav class="navbar navbar-expand-lg navbar-dark fixed-top">
    <div class="container">
        <a class="navbar-brand" href="#">PAPA AMADY DIA</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarMain">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarMain">
            <ul class="navbar-nav ms-auto mb-2 mb-lg-0">
                <li class="nav-item"><a class="nav-link" href="#home">Accueil</a></li>
                <li class="nav-item"><a class="nav-link" href="#skills">Compétences</a></li>
                <li class="nav-item"><a class="nav-link" href="#portfolio">Projets</a></li>
                <li class="nav-item"><a class="nav-link" href="#about">À propos</a></li>
                <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
            </ul>
        </div>
    </div>
</nav>

<!-- Hero Section -->
<section id="home" class="hero">
    <div class="container text-center">
        <img src="C:\Users\papaa\Desktop\html\photo.PNG.JPG" alt="Photo de profil" class="mb-4">
        <!-- Remplacez l'URL ci-dessus par votre propre photo (ex: assets/img/photo.jpg) -->
        <h1 class="display-4 fw-bold">PAPA AMADY DIA Étudiant en Cybersécurité</h1>
        <p class="lead mb-4">L1 Cybersécurité | Sécurité offensive & défensive | CTF Player</p>
        <div class="d-flex justify-content-center gap-3 flex-wrap">
            <a href="#portfolio" class="btn btn-custom"><i class="fas fa-project-diagram me-2"></i>Voir mes projets</a>
            <a href="#contact" class="btn btn-outline-custom"><i class="fas fa-paper-plane me-2"></i>Me contacter</a>
        </div>
    </div>
</section>

<!-- Compétences Section -->
<section id="skills" class="py-5">
    <div class="container">
        <div class="text-center mb-5">
            <h2 class="section-title">Compétences techniques</h2>
            <p class="text-muted">Ce que je maîtrise ou apprends actuellement</p>
        </div>
        <div class="row g-4">
            <div class="col-md-6">
                <div class="skill-card">
                    <div class="skill-icon"><i class="fab fa-linux"></i></div>
                    <h5>Administration Linux & Sécurité</h5>
                    <p class="text-muted">Kali Linux, Ubuntu, durcissement de systèmes</p>
                    <div class="progress mb-3"><div class="progress-bar" style="width: 75%"></div></div>
                </div>
            </div>
            <div class="col-md-6">
                <div class="skill-card">
                    <div class="skill-icon"><i class="fas fa-shield-alt"></i></div>
                    <h5>Analyse de vulnérabilités</h5>
                    <p class="text-muted">Nmap, Wireshark, Metasploit (basique), OpenVAS</p>
                    <div class="progress mb-3"><div class="progress-bar" style="width: 65%"></div></div>
                </div>
            </div>
            <div class="col-md-6">
                <div class="skill-card">
                    <div class="skill-icon"><i class="fas fa-code"></i></div>
                    <h5>Scripting & Automatisation</h5>
                    <p class="text-muted">Python, Bash, PowerShell</p>
                    <div class="progress mb-3"><div class="progress-bar" style="width: 70%"></div></div>
                </div>
            </div>
            <div class="col-md-6">
                <div class="skill-card">
                    <div class="skill-icon"><i class="fas fa-lock"></i></div>
                    <h5>Cryptographie & Chiffrement</h5>
                    <p class="text-muted">AES, RSA, hachage, implémentations en Python</p>
                    <div class="progress mb-3"><div class="progress-bar" style="width: 60%"></div></div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Projets Section -->
<section id="portfolio" class="py-5 bg-light">
    <div class="container">
        <div class="text-center mb-5">
            <h2 class="section-title">Projets récents</h2>
            <p class="text-muted">Des réalisations concrètes en cybersécurité</p>
        </div>
        <div class="row g-4">
            <div class="col-md-4">
                <div class="portfolio-card">
                    <img src="https://placehold.co/600x400/2c3e50/white?text=Audit+R%C3%A9seau" alt="Audit réseau">
                    <div class="p-3">
                        <h5>Audit de sécurité réseau</h5>
                        <p class="small text-muted">Scan de vulnérabilités sur un réseau local, rapport détaillé et préconisations.</p>
                        <span class="badge bg-primary">Nmap</span> <span class="badge bg-secondary">Wireshark</span>
                    </div>
                </div>
            </div>
            <div class="col-md-4">
                <div class="portfolio-card">
                    <img src="https://placehold.co/600x400/1abc9c/white?text=Outil+Chiffrement" alt="Chiffrement">
                    <div class="p-3">
                        <h5>Outil de chiffrement AES</h5>
                        <p class="small text-muted">Script Python avec interface CLI pour chiffrer/déchiffrer fichiers.</p>
                        <span class="badge bg-primary">Python</span> <span class="badge bg-secondary">Cryptographie</span>
                    </div>
                </div>
            </div>
            <div class="col-md-4">
                <div class="portfolio-card">
                    <img src="https://placehold.co/600x400/0d6efd/white?text=Site+Web+Secure" alt="Site sécurisé">
                    <div class="p-3">
                        <h5>Configuration HTTPS + CSP</h5>
                        <p class="small text-muted">Mise en place d'un serveur Apache avec certificat Let's Encrypt et en-têtes de sécurité.</p>
                        <span class="badge bg-primary">SSL/TLS</span> <span class="badge bg-secondary">OWASP</span>
                    </div>
                </div>
            </div>
        </div>
        <div class="text-center mt-5">
            <a href="#" class="btn btn-custom" id="downloadCV"><i class="fas fa-download me-2"></i>Télécharger mon CV (PDF)</a>
        </div>
    </div>
</section>

<!-- À propos -->
<section id="about" class="py-5">
    <div class="container">
        <div class="row align-items-center">
            <div class="col-lg-6 mb-4 mb-lg-0">
                <img src="https://placehold.co/600x400/0a2540/white?text=Passion+Cyber" alt="Illustration cybersécurité" class="img-fluid rounded-4 shadow">
            </div>
            <div class="col-lg-6">
                <h2 class="section-title">À propos de moi</h2>
                <p class="lead">Actuellement en première année de <strong>Licence Cybersécurité</strong>, je suis passionné par la protection des données et la lutte contre les cybermenaces.</p>
                <p>Je développe mes compétences en sécurité réseau, en cryptographie et en analyse de vulnérabilités. J’aime participer à des CTF (Capture The Flag) pour apprendre de manière pratique. Mon objectif est de devenir expert en sécurité offensive (pentest) ou en réponse à incident.</p>
                <div class="mt-4 d-flex gap-3">
                    <a href="https://github.com/" target="_blank" class="btn btn-outline-custom"><i class="fab fa-github me-2"></i>GitHub</a>
                    <a href="https://linkedin.com/" target="_blank" class="btn btn-outline-custom"><i class="fab fa-linkedin me-2"></i>LinkedIn</a>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Contact Section -->
<section id="contact" class="py-5 bg-light">
    <div class="container">
        <div class="text-center mb-5">
            <h2 class="section-title">Contactez-moi</h2>
            <p class="text-muted">Une question, un projet ? Écrivez-moi !</p>
        </div>
        <div class="row justify-content-center">
            <div class="col-lg-8">
                <div class="contact-form">
                    <form id="contactForm">
                        <div class="row g-3">
                            <div class="col-md-6">
                                <div class="form-floating">
                                    <input type="text" class="form-control" id="name" placeholder="Votre nom" required>
                                    <label for="name">Nom complet</label>
                                </div>
                            </div>
                            <div class="col-md-6">
                                <div class="form-floating">
                                    <input type="email" class="form-control" id="email" placeholder="nom@exemple.com" required>
                                    <label for="email">Adresse email</label>
                                </div>
                            </div>
                            <div class="col-12">
                                <div class="form-floating">
                                    <textarea class="form-control" id="message" style="height: 150px" placeholder="Votre message" required></textarea>
                                    <label for="message">Message</label>
                                </div>
                            </div>
                            <div class="col-12 text-center">
                                <button type="submit" class="btn btn-custom px-5 py-2" id="submitBtn"><i class="fas fa-paper-plane me-2"></i>Envoyer</button>
                            </div>
                            <div id="formResponse" class="col-12 text-center"></div>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Footer -->
<footer class="pt-5 pb-3">
    <div class="container">
        <div class="row">
            <div class="col-md-4 mb-4 text-center text-md-start">
                <h5><i class="fas fa-map-marker-alt me-2"></i>Localisation</h5>
                <p>Ville, Pays<br>Université de ...</p>
            </div>
            <div class="col-md-4 mb-4 text-center">
                <h5>Suivez-moi</h5>
                <div class="d-flex justify-content-center gap-3">
                    <a href="#" aria-label="LinkedIn"><i class="fab fa-linkedin fa-2x"></i></a>
                    <a href="#" aria-label="GitHub"><i class="fab fa-github fa-2x"></i></a>
                    <a href="#" aria-label="Twitter"><i class="fab fa-twitter fa-2x"></i></a>
                    <a href="#" aria-label="TryHackMe"><i class="fas fa-shield-haltered fa-2x"></i></a>
                </div>
                <p class="mt-3 small">#CyberSecurity #EthicalHacking</p>
            </div>
            <div class="col-md-4 mb-4 text-center text-md-end">
                <h5><i class="fas fa-envelope me-2"></i>Email</h5>
                <p><a href="mailto:etudiant@cyber.fr">etudiant@cyber.fr</a></p>
            </div>
        </div>
    </div>
    <div class="copyright text-center pt-3 mt-3">
        <small>© 2025 Votre Nom - L1 Cybersécurité | Tous droits réservés</small>
    </div>
</footer>

<!-- Scripts -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js"></script>
<script>
    // Animation au scroll pour les éléments "fade-up"
    const fadeElements = document.querySelectorAll('.skill-card, .portfolio-card, .contact-form, .row .col-lg-6');
    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add('fade-up');
                observer.unobserve(entry.target);
            }
        });
    }, { threshold: 0.1 });
    fadeElements.forEach(el => observer.observe(el));

    // Gestion du formulaire (simulation)
    const form = document.getElementById('contactForm');
    const responseDiv = document.getElementById('formResponse');
    form.addEventListener('submit', function(e) {
        e.preventDefault();
        const name = document.getElementById('name').value.trim();
        const email = document.getElementById('email').value.trim();
        const message = document.getElementById('message').value.trim();
        if (!name || !email || !message) {
            responseDiv.innerHTML = '<div class="alert alert-danger mt-3">⚠️ Tous les champs sont obligatoires.</div>';
            return;
        }
        if (!email.includes('@')) {
            responseDiv.innerHTML = '<div class="alert alert-danger mt-3">📧 Adresse email invalide.</div>';
            return;
        }
        responseDiv.innerHTML = '<div class="alert alert-success mt-3">✅ Merci ' + name + ' ! Votre message a été envoyé (simulation). Je vous répondrai rapidement.</div>';
        form.reset();
        setTimeout(() => responseDiv.innerHTML = '', 5000);
    });

    // Téléchargement CV (à adapter)
    const cvBtn = document.getElementById('downloadCV');
    cvBtn.addEventListener('click', (e) => {
        e.preventDefault();
        alert("💡 Placez votre fichier CV.pdf dans le dossier 'assets' et décommentez la ligne dans le code JavaScript.");
        // window.location.href = 'assets/cv.pdf';
    });
</script>
</body>
</html>
