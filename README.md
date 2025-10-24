<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>HI FUTURE — Agence Marketing</title>
  <meta name="description" content="HI FUTURE — Agence marketing : Marketing • Gestion des profits • Entreprenariat" />
  <style>
    :root{
      --bg:#071029;
      --card:#0b1220;
      --muted:#aab7c9;
      --accent:#3dd4c8;
      --accent-2:#7c3aed;
      --glass:rgba(255,255,255,0.03);
      --radius:12px;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;background:linear-gradient(180deg,var(--bg),#031022 140%);color:#e8f3ff;padding:20px;display:flex;justify-content:center}
    .wrap{width:100%;max-width:1100px;padding:26px;border-radius:16px;background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));box-shadow:0 10px 30px rgba(2,6,23,0.6)}

    header{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:flex;align-items:center;justify-content:center;font-weight:800;color:#021022;font-size:22px}
    .brand h1{margin:0;font-size:20px}
    .brand p{margin:0;font-size:13px;color:var(--muted)}
    nav{display:flex;gap:10px;align-items:center}
    nav a{color:var(--muted);text-decoration:none;padding:8px 10px;border-radius:10px}
    nav a:hover{color:var(--accent)}
    .cta{background:linear-gradient(90deg,var(--accent),var(--accent-2));color:#021022;padding:8px 12px;border-radius:10px;font-weight:700;text-decoration:none}

    .hero{display:grid;grid-template-columns:1fr 380px;gap:24px;align-items:center;margin-top:18px}
    .hero h2{font-size:32px;margin:0}
    .hero p{color:var(--muted);margin:10px 0 18px}

    .card{background:var(--card);padding:16px;border-radius:12px}
    .departments{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:18px}
    .dept{padding:16px;border-radius:12px;background:linear-gradient(180deg,rgba(255,255,255,0.01),rgba(255,255,255,0.02));}
    .dept h3{margin:0 0 8px}
    .dept p{margin:0;color:var(--muted);font-size:14px}

    .services{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:18px}
    .service{padding:12px;border-radius:10px;background:rgba(255,255,255,0.02)}

    #contactForm input,#contactForm textarea{width:100%;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    #contactForm label{font-size:13px;color:var(--muted);display:block;margin-bottom:6px}
    .contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}

    footer{margin-top:18px;color:var(--muted);font-size:13px;display:flex;justify-content:space-between;align-items:center}

    @media (max-width:980px){
      .hero{grid-template-columns:1fr}
      .departments{grid-template-columns:1fr}
      .services{grid-template-columns:1fr}
      .contact-grid{grid-template-columns:1fr}
      nav{display:none}
    }

    @media (max-width:520px){
      body{padding:12px}
      .wrap{padding:16px}
      .logo{width:44px;height:44px}
      .hero h2{font-size:22px}
    }
  </style>
</head>
<body>
  <div class="wrap" role="main">
    <header>
      <div class="brand" aria-label="Brand">
        <div class="logo">HF</div>
        <div>
          <h1>HI FUTURE</h1>
          <p>Agence — Marketing • Gestion des profits • Entreprenariat </p>
        </div>
      </div>

      <nav aria-label="Main navigation">
        <a href="#services">Services</a>
        <a href="#departments">Départements</a>
        <a href="#contact">Contact</a>
        <a class="cta" href="#contact">Nous contacter</a>
      </nav>
    </header>

    <section class="hero" aria-labelledby="hero-title">
      <div>
        <h2 id="hero-title">Bienvenue chez HI FUTURE — votre partenaire de croissance</h2>
        <p>Nous accompagnons les entreprises et les entrepreneurs avec des stratégies marketing performantes, une gestion optimisée des profits et un accompagnement entrepreneurial sur-mesure.</p>

        <div style="display:flex;gap:10px;flex-wrap:wrap">
          <a class="cta" href="#contact" style="background:linear-gradient(90deg,var(--accent),#60a5fa);">Demander une consultation</a>
          <a href="#departments" style="align-self:center;color:var(--muted);text-decoration:none">Voir les départements →</a>
        </div>

        <div style="margin-top:16px;display:flex;gap:12px;align-items:center">
          <div class="card" style="display:flex;gap:10px;align-items:center">
            <div style="font-weight:700">Notre promesse</div>
            <div style="color:var(--muted)">Résultats mesurables et croissance durable</div>
          </div>
        </div>
      </div>

      <aside class="card">
        <h3 style="margin-top:0">Aperçu rapide</h3>
        <p style="margin:6px 0;color:var(--muted)">Trois départements dédiés pour couvrir tous vos besoins : Marketing, Gestion des profits, et Entreprenariat.</p>
        <div style="margin-top:12px;display:flex;flex-direction:column;gap:8px">
          <div class="service">Audit & stratégie</div>
          <div class="service">Optimisation financière</div>
          <div class="service">Coaching & incubation</div>
        </div>
      </aside>
    </section>

    <section id="departments" style="margin-top:18px">
      <h2>Départements</h2>
      <div class="departments">
        <div class="dept">
          <h3>Marketing</h3>
          <p>Stratégie digitale, campagnes publicitaires, branding, réseaux sociaux et génération de leads. Nous construisons des parcours clients performants pour augmenter votre acquisition et fidélisation.</p>
        </div>

        <div class="dept">
          <h3>Gestion des profits</h3>
          <p>Analyse de la rentabilité, optimisation des marges, pilotage financier et tableaux de bord. On transforme vos chiffres en décisions concrètes pour améliorer les profits.</p>
        </div>

        <div class="dept">
          <h3>Entreprenariat</h3>
          <p>Accompagnement des fondateurs : validation d'idée, business model, levée de fonds et incubation. Nous aidons les entrepreneurs à structurer et scaler leurs projets.</p>
        </div>
      </div>
    </section>

    <section id="services" style="margin-top:18px">
      <h2>Nos services</h2>
      <div class="services">
        <div class="card">
          <h3 style="margin-top:0">Audit marketing & plan d'action</h3>
          <p style="color:var(--muted)">Diagnostic complet, recommandations prioritaires et feuille de route exécutable.</p>
        </div>
        <div class="card">
          <h3 style="margin-top:0">Optimisation des profits</h3>
          <p style="color:var(--muted)">Étude des coûts, pricing, et optimisation de la chaîne de valeur pour améliorer la marge.</p>
        </div>
        <div class="card">
          <h3 style="margin-top:0">Coaching Entrepreneur</h3>
          <p style="color:var(--muted)">Mentorat, validation produit, stratégie de lancement et préparation à la levée de fonds.</p>
        </div>
        <div class="card">
          <h3 style="margin-top:0">Campagnes publicitaires</h3>
          <p style="color:var(--muted)">Création et optimisation de campagnes sur Google, Meta, LinkedIn et plus.</p>
        </div>
      </div>
    </section>

    <section id="contact" style="margin-top:18px">
      <h2>Contact</h2>
      <div class="card">
        <form id="contactForm" novalidate>
          <div class="contact-grid">
            <div>
              <label for="name">Nom</label>
              <input id="name" name="name" required placeholder="Votre nom" />
            </div>
            <div>
              <label for="email">Email</label>
              <input id="email" name="email" type="email" required placeholder="vous@exemple.com" />
            </div>
          </div>

          <div style="margin-top:12px">
            <label for="dept">Département concerné</label>
            <select id="dept" name="dept" style="width:100%;padding:10px;border-radius:10px;background:transparent;color:inherit;border:1px solid rgba(255,255,255,0.04)">
              <option value="marketing">Marketing</option>
              <option value="gestion">Gestion des profits</option>
              <option value="entrepreneur">Entrepreneur</option>
            </select>
          </div>

          <div style="margin-top:12px">
            <label for="message">Message</label>
            <textarea id="message" name="message" required placeholder="Expliquez votre projet"></textarea>
          </div>

          <div style="margin-top:12px;display:flex;gap:8px;align-items:center">
            <button class="cta" type="submit">Envoyer</button>
            <div id="formStatus" style="color:var(--muted);font-size:13px" aria-live="polite"></div>
          </div>
        </form>
      </div>
    </section>

    <footer>
      <div>© <span id="year"></span> HI FUTURE</div>
      <div style="color:var(--muted)">Agence — Marketing • Gestion des profits • Entrepreneur</div>
    </footer>
  </div>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
    const form = document.getElementById('contactForm');
    const status = document.getElementById('formStatus');
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      status.textContent = '';
      const name = form.name.value.trim();
      const email = form.email.value.trim();
      const message = form.message.value.trim();
      if(!name || !email || !message){ status.textContent = 'Veuillez remplir tous les champs.'; return; }
      if(!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email)){ status.textContent = 'Adresse email invalide.'; return; }
      status.textContent = 'Envoi en cours...';
      // Replace with real form submission (API, Formspree, Netlify) in production
      setTimeout(()=>{ status.textContent = 'Message envoyé — merci ! (démo)'; form.reset(); },800);
    });
  </script>
</body>
</html>
