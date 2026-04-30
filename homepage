<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Clémence Vassal — Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --paper: #f7f1ea;
      --paper-soft: #ede3dc;
      --ink: #28241f;
      --muted: #756d65;
      --line: rgba(40, 36, 31, 0.18);
      --olive: #6d705e;
      --clay: #b7957f;
      --gold: #b8955a;
      --cream: #fffaf4;
      --dark: #1c1a17;
      --border: #ddd5c8;
      --accent: #8b6f47;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }

    body {
      font-family: "Inter", sans-serif;
      background: var(--paper);
      color: var(--ink);
      line-height: 1.6;
      overflow-x: hidden;
    }

    a { color: inherit; text-decoration: none; }
    .page { overflow: hidden; }

    .grain {
      position: fixed;
      inset: 0;
      pointer-events: none;
      opacity: 0.20;
      z-index: 10;
      background-image: radial-gradient(rgba(40, 36, 31, 0.12) 0.7px, transparent 0.7px);
      background-size: 4px 4px;
      mix-blend-mode: multiply;
    }

    header {
      min-height: 100vh;
      padding: 34px 6vw 70px;
      display: grid;
      grid-template-rows: auto 1fr auto;
      position: relative;
      background:
        linear-gradient(90deg, rgba(247, 241, 234, 0.95), rgba(247, 241, 234, 0.78)),
        radial-gradient(circle at 78% 22%, rgba(183, 149, 127, 0.28), transparent 34%),
        radial-gradient(circle at 12% 82%, rgba(109, 112, 94, 0.18), transparent 30%);
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: var(--muted);
    }

    .brand { color: var(--ink); font-weight: 700; }
    .nav-links { display: flex; gap: 28px; flex-wrap: wrap; }

    .hero {
      align-self: center;
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 7vw;
      align-items: center;
      padding: 70px 0;
    }

    .eyebrow {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.22em;
      color: var(--olive);
      font-weight: 700;
      margin-bottom: 20px;
    }

    h1, h2, h3, h4 {
      font-family: "Cormorant Garamond", serif;
      font-weight: 500;
    }

    h1 {
      font-size: clamp(4.4rem, 12vw, 11rem);
      letter-spacing: -0.065em;
      line-height: 0.95;
      max-width: 980px;
    }

    .subtitle {
      margin-top: 30px;
      max-width: 650px;
      font-family: "Cormorant Garamond", serif;
      font-size: clamp(1.65rem, 3vw, 3rem);
      line-height: 1.05;
      color: var(--muted);
    }

    .hero-card {
      border: 1px solid var(--line);
      background: rgba(255, 250, 244, 0.48);
      padding: 34px;
      min-height: 460px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 0 24px 70px rgba(40, 36, 31, 0.08);
    }

    .portrait-placeholder {
      aspect-ratio: 4 / 5;
      border: 1px solid var(--line);
      background:
        linear-gradient(135deg, rgba(109, 112, 94, 0.22), rgba(183, 149, 127, 0.18)),
        var(--paper-soft);
      display: grid;
      place-items: center;
      text-align: center;
      padding: 30px;
      font-family: "Cormorant Garamond", serif;
      font-size: 1.6rem;
      color: var(--muted);
    }

    .hero-note { margin-top: 24px; font-size: 0.9rem; color: var(--muted); }

    .hero-bottom {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 30px;
      align-items: end;
      border-top: 1px solid var(--line);
      padding-top: 25px;
      color: var(--muted);
    }

    .availability { font-size: 0.95rem; max-width: 560px; }

    .button, .btn-primary, .btn-outline {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 14px 22px;
      border-radius: 999px;
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      transition: 0.25s ease;
      white-space: nowrap;
    }

    .button, .btn-outline { border: 1px solid var(--ink); color: var(--ink); }
    .button:hover, .btn-outline:hover { background: var(--ink); color: var(--paper); }
    .btn-primary { border: 1px solid var(--ink); background: var(--ink); color: var(--paper); }
    .btn-primary:hover { background: transparent; color: var(--ink); }

    main { background: var(--cream); }
    section { padding: 95px 6vw; border-top: 1px solid var(--line); }

    .section-inner { max-width: 1380px; margin: 0 auto; }
    .section-header { display: flex; align-items: baseline; gap: 1.5rem; margin-bottom: 4.5rem; }
    .section-number { font-family: "Cormorant Garamond", serif; font-size: 4.5rem; font-weight: 300; color: var(--border); line-height: 1; }

    h2 { font-size: clamp(3rem, 6vw, 6.8rem); line-height: 0.95; letter-spacing: -0.055em; color: var(--ink); }
    h2 em { font-style: italic; color: var(--clay); }

    .about { background: var(--cream); }
    .about-grid { display: grid; grid-template-columns: 1.35fr 1fr; gap: 6vw; align-items: start; }
    .about-text p { font-family: "Cormorant Garamond", serif; font-size: 1.35rem; font-weight: 300; line-height: 1.75; color: var(--ink); margin-bottom: 1.5rem; }
    .about-text p:first-child::first-letter { font-size: 3.8rem; float: left; line-height: 0.78; margin: 0.05em 0.12em 0 0; color: var(--clay); font-weight: 500; }

    .avail-badge { display: inline-flex; align-items: center; gap: 0.6rem; background: var(--ink); color: var(--paper); font-size: 0.72rem; letter-spacing: 0.12em; text-transform: uppercase; padding: 0.7rem 1.2rem; border-radius: 999px; margin-top: 1rem; }
    .avail-badge::before { content: ''; display: block; width: 6px; height: 6px; border-radius: 50%; background: var(--clay); }

    .about-aside { border-left: 1px solid var(--line); padding-left: 3rem; position: sticky; top: 5rem; }
    .aside-block { margin-bottom: 2.5rem; }
    .aside-label { font-size: 0.68rem; font-weight: 700; letter-spacing: 0.2em; text-transform: uppercase; color: var(--olive); margin-bottom: 1rem; }
    .tag-list, .press-strip, .exp-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; }
    .tag, .exp-tag { display: inline-block; padding: 0.35rem 0.9rem; border: 1px solid var(--line); font-size: 0.78rem; color: var(--muted); border-radius: 999px; background: rgba(247, 241, 234, 0.5); }
    .lang-item { display: flex; justify-content: space-between; gap: 18px; padding: 0.55rem 0; border-bottom: 1px solid var(--line); font-size: 0.88rem; color: var(--muted); }
    .lang-level { color: var(--olive); font-weight: 600; }

    .experiences { background: var(--paper); }
    .exp-list { display: flex; flex-direction: column; }
    .exp-item { display: grid; grid-template-columns: 200px 1fr; border-top: 1px solid var(--line); padding: 3.5rem 0; gap: 4rem; position: relative; }
    .exp-item:last-child { border-bottom: 1px solid var(--line); }
    .exp-date { font-size: 0.72rem; color: var(--olive); font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase; margin-bottom: 0.7rem; }
    .exp-company { font-family: "Cormorant Garamond", serif; font-size: 1.35rem; color: var(--ink); line-height: 1.1; margin-bottom: 0.45rem; }
    .exp-type { font-size: 0.7rem; color: var(--muted); letter-spacing: 0.1em; text-transform: uppercase; display: inline-block; padding: 0.25rem 0.7rem; border: 1px solid var(--line); border-radius: 999px; }
    .exp-content h3 { font-size: clamp(1.9rem, 3vw, 3rem); line-height: 1.05; margin-bottom: 1rem; color: var(--ink); }
    .exp-content p { font-size: 0.96rem; color: var(--muted); line-height: 1.85; max-width: 900px; }

    .gallery-label { font-size: 0.68rem; letter-spacing: 0.14em; text-transform: uppercase; color: var(--olive); margin: 1.8rem 0 0.8rem; font-weight: 700; }
    .exp-gallery { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0.75rem; margin-bottom: 1.2rem; }
    .exp-gallery-wide { grid-template-columns: 2fr 1fr 1fr; }
    .exp-gallery-item, .projet-card { position: relative; overflow: hidden; border: 1px solid var(--line); background: var(--paper-soft); }
    .exp-gallery-item { aspect-ratio: 4 / 3; }
    .exp-gallery-wide .exp-gallery-item:first-child { aspect-ratio: 16 / 9; }
    .exp-gallery-placeholder, .projet-placeholder { width: 100%; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 0.55rem; background: linear-gradient(135deg, var(--paper-soft), #e7ddd4); color: var(--muted); font-size: 0.62rem; letter-spacing: 0.12em; text-transform: uppercase; text-align: center; padding: 16px; }
    .exp-gallery-placeholder svg, .projet-placeholder svg { width: 24px; height: 24px; stroke: var(--clay); fill: none; stroke-width: 1; opacity: 0.8; }
    .exp-tag { color: var(--accent); border-color: rgba(139, 111, 71, 0.18); background: rgba(139, 111, 71, 0.06); font-size: 0.68rem; letter-spacing: 0.08em; text-transform: uppercase; }

    .projets { background: var(--dark); color: var(--paper); }
    .projets h2 { color: var(--paper); }
    .projets .section-number { color: rgba(255, 255, 255, 0.08); }
    .projets-intro { font-family: "Cormorant Garamond", serif; font-size: 1.25rem; font-style: italic; color: rgba(255,255,255,0.52); max-width: 640px; margin: -2rem 0 3.5rem; line-height: 1.7; }
    .projets-masonry { display: grid; grid-template-columns: repeat(3, 1fr); grid-auto-rows: 210px; gap: 0.8rem; }
    .projet-card.tall { grid-row: span 2; }
    .projet-card.wide { grid-column: span 2; }
    .projet-placeholder { background: linear-gradient(135deg, #2a2520, #3a332b); color: rgba(255,255,255,0.38); }
    .projet-placeholder svg { stroke: rgba(183,149,127,0.55); }
    .projet-overlay { position: absolute; inset: 0; background: linear-gradient(to top, rgba(28,26,23,0.9), transparent 58%); display: flex; flex-direction: column; justify-content: flex-end; padding: 1.5rem; opacity: 0; transition: opacity 0.3s ease; }
    .projet-card:hover .projet-overlay { opacity: 1; }
    .projet-overlay h4 { font-size: 1.45rem; color: var(--paper); margin-bottom: 0.3rem; }
    .projet-overlay span { font-size: 0.68rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--clay); }

    .benevolat { background: var(--cream); }
    .benev-grid, .reco-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.5rem; }
    .benev-card, .reco-card { padding: 2.5rem; border: 1px solid var(--line); background: rgba(247, 241, 234, 0.62); transition: 0.3s ease; }
    .benev-card:hover, .reco-card:hover { transform: translateY(-4px); box-shadow: 0 16px 42px rgba(40, 36, 31, 0.08); }
    .benev-icon { font-size: 1.6rem; margin-bottom: 1.2rem; display: block; color: var(--clay); }
    .benev-card h3, .reco-company { font-size: 1.55rem; line-height: 1.1; margin-bottom: 0.3rem; color: var(--ink); }
    .period, .reco-period { font-size: 0.7rem; color: var(--olive); letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 1rem; font-weight: 700; }
    .benev-card p, .reco-card p { font-size: 0.9rem; color: var(--muted); line-height: 1.75; }

    .cv-section { background: var(--ink); color: var(--paper); padding: 90px 6vw; display: flex; align-items: center; justify-content: space-between; gap: 6vw; position: relative; overflow: hidden; }
    .cv-section::before { content: 'CV'; position: absolute; right: -1rem; top: 50%; transform: translateY(-50%); font-family: "Cormorant Garamond", serif; font-size: 20rem; font-weight: 300; color: rgba(255,255,255,0.03); line-height: 1; pointer-events: none; }
    .cv-left { max-width: 620px; position: relative; z-index: 1; }
    .cv-left h2 { color: var(--paper); margin-bottom: 1rem; }
    .cv-left p { font-family: "Cormorant Garamond", serif; font-size: 1.2rem; font-style: italic; color: rgba(255,255,255,0.52); margin-bottom: 2rem; }
    .cv-section .btn-primary { background: var(--paper); color: var(--ink); border-color: var(--paper); }
    .cv-section .btn-primary:hover { background: transparent; color: var(--paper); }
    .cv-preview { flex: 0 0 280px; background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.1); padding: 2rem; display: flex; flex-direction: column; gap: 0.6rem; position: relative; z-index: 1; }
    .cv-line { height: 8px; border-radius: 2px; background: rgba(255,255,255,0.08); }
    .cv-line.gold { background: rgba(183,149,127,0.38); width: 60%; }
    .cv-line.short { width: 40%; }
    .cv-line.medium { width: 70%; }

    .recommandations { background: var(--paper); }
    .reco-intro { font-family: "Cormorant Garamond", serif; font-size: 1.25rem; font-weight: 300; font-style: italic; color: var(--muted); max-width: 650px; margin: -2rem 0 3rem; line-height: 1.75; }
    .reco-quote { font-size: 3.6rem; line-height: 1; color: var(--clay); opacity: 0.5; font-family: "Cormorant Garamond", serif; }
    .reco-download { display: inline-flex; margin-top: 1.2rem; font-size: 0.7rem; letter-spacing: 0.12em; text-transform: uppercase; color: var(--olive); font-weight: 700; }

    .contact { min-height: 70vh; display: grid; grid-template-columns: 1fr 1fr; gap: 7vw; align-items: center; background: var(--paper-soft); }
    .contact h2 { font-size: clamp(3.8rem, 8vw, 8rem); letter-spacing: -0.06em; }
    .contact-sub { font-size: 0.95rem; color: var(--muted); line-height: 1.8; margin: 1.5rem 0 2.5rem; max-width: 420px; }
    .contact-links { display: grid; gap: 0.85rem; }
    .contact-link { display: flex; align-items: center; gap: 1rem; padding: 1rem 1.3rem; border: 1px solid var(--line); background: rgba(255,250,244,0.45); transition: 0.3s ease; }
    .contact-link:hover { transform: translateX(4px); background: var(--cream); }
    .contact-link-icon { width: 38px; height: 38px; border-radius: 50%; border: 1px solid var(--line); display: flex; align-items: center; justify-content: center; color: var(--olive); flex-shrink: 0; }
    .contact-link-label { font-size: 0.65rem; letter-spacing: 0.14em; text-transform: uppercase; color: var(--muted); display: block; margin-bottom: 0.15rem; }
    .contact-link-value { font-size: 0.9rem; color: var(--ink); }

    footer { padding: 24px 6vw; background: var(--ink); color: var(--paper); display: flex; justify-content: space-between; gap: 18px; flex-wrap: wrap; font-size: 0.8rem; letter-spacing: 0.08em; text-transform: uppercase; }

    @media (max-width: 1024px) {
      .hero, .about-grid, .contact { grid-template-columns: 1fr; }
      .hero-card { min-height: auto; }
      .about-aside { border-left: none; border-top: 1px solid var(--line); padding-left: 0; padding-top: 2rem; position: static; }
      .exp-item { grid-template-columns: 1fr; gap: 1rem; }
      .projets-masonry { grid-template-columns: 1fr 1fr; }
      .benev-grid, .reco-grid { grid-template-columns: 1fr; }
      .cv-section { flex-direction: column; align-items: flex-start; }
    }

    @media (max-width: 700px) {
      header, section { padding-left: 22px; padding-right: 22px; }
      nav { align-items: flex-start; flex-direction: column; }
      .nav-links { gap: 14px; }
      h1 { font-size: 4.2rem; }
      .hero-bottom { grid-template-columns: 1fr; }
      .section-header { align-items: flex-start; flex-direction: column; gap: 0.5rem; }
      .exp-gallery, .exp-gallery-wide, .projets-masonry { grid-template-columns: 1fr; }
      .projet-card.wide { grid-column: auto; }
      .projet-card.tall { grid-row: auto; }
      .cv-preview { width: 100%; flex-basis: auto; }
    }
  </style>
</head>
<body>
  <div class="grain"></div>
  <div class="page">
    <header id="top">
      <nav>
        <a class="brand" href="#top">Clémence Vassal</a>
        <div class="nav-links">
          <a href="#apropos">À propos</a>
          <a href="#experiences">Expériences</a>
          <a href="#projets">Projets</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>

      <div class="hero">
        <div>
          <p class="eyebrow">Production culturelle · Communication · Évènementiel</p>
          <h1>Portfolio culturel & éditorial.</h1>
          <p class="subtitle">Chargée de projets culturels, formée au management des industries créatives, avec une pratique nourrie par l’évènementiel, la production artistique, l’image et les relations presse.</p>
        </div>

        <aside class="hero-card">
          <div class="portrait-placeholder">
            Ajouter ici un portrait ou un visuel artistique
          </div>
          <p class="hero-note">Une approche structurée, sensible et créative au service de projets culturels, musicaux, institutionnels et publicitaires.</p>
        </aside>
      </div>

      <div class="hero-bottom">
        <p class="availability">Actuellement en alternance aux Musiques de la Boulangère, disponible pour un poste de chargée de projets culturels à compter de septembre 2026.</p>
        <a class="button" href="mailto:clemence.vassal@orange.fr">Écrire</a>
      </div>
    </header>

    <main>
      <section class="about" id="apropos">
        <div class="section-inner">
          <div class="section-header">
            <span class="section-number">01</span>
            <h2>À <em>propos</em></h2>
          </div>
          <div class="about-grid">
            <div class="about-text">
              <p>Diplômée du Master Grande École de la Burgundy School of Business en communication événementielle et management des industries culturelles et créatives, je me suis construite au fil d'expériences riches et variées — entre production artistique, événementiel corporate, achat d'art publicitaire et médiation culturelle.</p>
              <p>Ce qui me motive ? Donner vie à des projets qui ont du sens. Qu'il s'agisse d'accompagner des résidences artistiques, d'organiser un événement B2B ou de coordonner un shooting pour une grande agence de communication, j'apporte la même rigueur, la même créativité et le même engagement.</p>
              <p>Aujourd'hui en alternance chez Les Musiques de la Boulangère, je coordonne des projets musicaux et culturels impliquant des publics en situation de fragilité — une expérience qui confirme ma volonté de m'inscrire durablement dans le secteur culturel, là où la création rencontre le lien humain.</p>
              <div class="avail-badge">Disponible · Septembre 2026</div>
            </div>
            <div class="about-aside">
              <div class="aside-block">
                <div class="aside-label">Logiciels</div>
                <div class="tag-list">
                  <span class="tag">Pack Office</span><span class="tag">Photoshop</span><span class="tag">Illustrator</span><span class="tag">InDesign</span><span class="tag">Canva</span><span class="tag">Brevo</span><span class="tag">FileMaker</span><span class="tag">WordPress</span>
                </div>
              </div>
              <div class="aside-block">
                <div class="aside-label">Langues</div>
                <div class="lang-item"><span>Français</span><span class="lang-level">Langue maternelle</span></div>
                <div class="lang-item"><span>Anglais</span><span class="lang-level">C1 · TOEIC 940 / IELTS 6</span></div>
                <div class="lang-item"><span>Espagnol</span><span class="lang-level">B2</span></div>
              </div>
              <div class="aside-block">
                <div class="aside-label">Savoir-être</div>
                <div class="tag-list">
                  <span class="tag">Esprit d'équipe</span><span class="tag">Organisation</span><span class="tag">Rigueur</span><span class="tag">Créativité</span><span class="tag">Adaptabilité</span>
                </div>
              </div>
              <div class="aside-block">
                <div class="aside-label">Mobilité</div>
                <div class="tag-list"><span class="tag">Permis B · Véhiculée</span></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="experiences" id="experiences">
        <div class="section-inner">
          <div class="section-header">
            <span class="section-number">02</span>
            <h2>Expériences <em>professionnelles</em></h2>
          </div>
          <div class="exp-list">
            <article class="exp-item">
              <div class="exp-meta"><div class="exp-date">Août 2025 – Août 2026</div><div class="exp-company">Les Musiques de la Boulangère</div><div class="exp-type">Alternance</div></div>
              <div class="exp-content">
                <h3>Chargée de production</h3>
                <p>Coordination de résidences artistiques et de projets de création musicale. Gestion logistique des concerts et actions culturelles, développement des relations avec les partenaires institutionnels, contribution à la valorisation des projets artistiques et accompagnement de publics en situation de fragilité.</p>
                <div class="gallery-label">Photos du projet</div>
                <div class="exp-gallery exp-gallery-wide">
                  <div class="exp-gallery-item"><div class="exp-gallery-placeholder"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg><span>Photo principale</span></div></div>
                  <div class="exp-gallery-item"><div class="exp-gallery-placeholder"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg><span>Concert</span></div></div>
                  <div class="exp-gallery-item"><div class="exp-gallery-placeholder"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg><span>Résidence</span></div></div>
                </div>
                <div class="exp-tags"><span class="exp-tag">Production musicale</span><span class="exp-tag">Résidences artistiques</span><span class="exp-tag">Médiation culturelle</span><span class="exp-tag">Partenariats institutionnels</span></div>
              </div>
            </article>

            <article class="exp-item">
              <div class="exp-meta"><div class="exp-date">Juil. – Déc. 2024</div><div class="exp-company">Canon France</div><div class="exp-type">Stage</div></div>
              <div class="exp-content">
                <h3>Chargée d'événementiel & relations presse</h3>
                <p>Organisation d'événements B2B et corporate : briefs agences, supervision des projets, gestion des prestataires et suivi budgétaire. Relations presse : rédaction et publication de communiqués, recherche de visuels, suivi des retombées et veille marché mensuelle.</p>
                <div class="gallery-label">Photos du projet</div>
                <div class="exp-gallery"><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Événement</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Presse</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Corporate</span></div></div></div>
                <div class="exp-tags"><span class="exp-tag">Événementiel B2B</span><span class="exp-tag">Relations presse</span><span class="exp-tag">Gestion budgétaire</span><span class="exp-tag">Veille marché</span></div>
              </div>
            </article>

            <article class="exp-item">
              <div class="exp-meta"><div class="exp-date">Jan. – Juin 2024</div><div class="exp-company">BETC – Havas</div><div class="exp-type">Stage</div></div>
              <div class="exp-content">
                <h3>Acheteuse d'art — production publicitaire</h3>
                <p>Suivi des productions, recherches iconographiques, organisation et supervision de shootings, sourcing de photographes et illustrateurs. Interface entre les équipes de création, de production, commerciales et les artistes.</p>
                <div class="gallery-label">Photos du projet</div>
                <div class="exp-gallery"><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Shooting</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Campagne</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Production</span></div></div></div>
                <div class="exp-tags"><span class="exp-tag">Achat d'art</span><span class="exp-tag">Production publicitaire</span><span class="exp-tag">Supervision shootings</span><span class="exp-tag">Sourcing créatif</span></div>
              </div>
            </article>

            <article class="exp-item">
              <div class="exp-meta"><div class="exp-date">Sept. 2022 – Août 2023</div><div class="exp-company">Établissement Français du Sang</div><div class="exp-type">Alternance</div></div>
              <div class="exp-content">
                <h3>Chargée de projets</h3>
                <p>Développement et pilotage d'opérations nationales de sensibilisation — en entreprises, établissements scolaires et dans l'espace public. Gestion de projet, communication de terrain et mobilisation de publics variés autour d'une cause commune.</p>
                <div class="gallery-label">Photos du projet</div>
                <div class="exp-gallery"><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Sensibilisation</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Opération</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Terrain</span></div></div></div>
                <div class="exp-tags"><span class="exp-tag">Gestion de projet</span><span class="exp-tag">Sensibilisation</span><span class="exp-tag">Communication terrain</span><span class="exp-tag">Opérations nationales</span></div>
              </div>
            </article>

            <article class="exp-item">
              <div class="exp-meta"><div class="exp-date">Mai – Juil. 2022</div><div class="exp-company">Choral Events</div><div class="exp-type">Stage</div></div>
              <div class="exp-content">
                <h3>Chargée de production — tourisme & événementiel</h3>
                <p>Création de produits touristiques, établissement des programmes, suivi administratif et management d'équipe. Tour Leader : accompagnement de groupes internationaux lors de concerts.</p>
                <div class="gallery-label">Photos du projet</div>
                <div class="exp-gallery"><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Concert</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Groupe</span></div></div><div class="exp-gallery-item"><div class="exp-gallery-placeholder"><span>Tour</span></div></div></div>
                <div class="exp-tags"><span class="exp-tag">Tourisme culturel</span><span class="exp-tag">Tour Leader</span><span class="exp-tag">Management d'équipe</span><span class="exp-tag">Groupes internationaux</span></div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section class="projets" id="projets">
        <div class="section-inner">
          <div class="section-header"><span class="section-number">03</span><h2>Projets <em>& réalisations</em></h2></div>
          <p class="projets-intro">Un aperçu visuel de mes projets — événements, productions, shootings et actions culturelles. Remplace les encarts par tes photos et vidéos.</p>
          <div class="projets-masonry">
            <div class="projet-card tall"><div class="projet-placeholder"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg><span>Photo verticale</span></div><div class="projet-overlay"><h4>Les Musiques de la Boulangère</h4><span>Résidence artistique · 2025</span></div></div>
            <div class="projet-card"><div class="projet-placeholder"><span>Photo</span></div><div class="projet-overlay"><h4>Canon France</h4><span>Événement B2B · 2024</span></div></div>
            <div class="projet-card"><div class="projet-placeholder"><span>Photo</span></div><div class="projet-overlay"><h4>BETC – Havas</h4><span>Shooting · 2024</span></div></div>
            <div class="projet-card wide"><div class="projet-placeholder"><span>Photo panoramique</span></div><div class="projet-overlay"><h4>Choral Events — Concert international</h4><span>Tour Leader · 2022</span></div></div>
            <div class="projet-card"><div class="projet-placeholder"><span>Photo</span></div><div class="projet-overlay"><h4>EFS — Opération nationale</h4><span>Sensibilisation · 2023</span></div></div>
            <div class="projet-card"><div class="projet-placeholder"><span>Photo</span></div><div class="projet-overlay"><h4>Equality — Association BSB</h4><span>Événement · 2021</span></div></div>
          </div>
        </div>
      </section>

      <section class="benevolat" id="benevolat">
        <div class="section-inner">
          <div class="section-header"><span class="section-number">04</span><h2>Engagements & <em>bénévolat</em></h2></div>
          <div class="benev-grid">
            <article class="benev-card"><span class="benev-icon">♠</span><h3>Black Owls</h3><div class="period">BSB · 2025</div><p>Responsable événementiel — gestion et création d'événements étudiants, encadrement des soirées et coordination des équipes bénévoles.</p></article>
            <article class="benev-card"><span class="benev-icon">⚖</span><h3>Equality</h3><div class="period">BSB · 2020 – 2022</div><p>Fondatrice & présidente — animation de réunions, organisation d'événements, management d'une équipe de 10 personnes autour des valeurs d'égalité.</p></article>
            <article class="benev-card"><span class="benev-icon">✦</span><h3>Team Admissibles</h3><div class="period">BSB · 2021 – 2023</div><p>Ambassadrice de l'école — promotion auprès des futurs étudiants, accueil lors des oraux et animation des journées d'intégration.</p></article>
          </div>
        </div>
      </section>

      <section class="cv-section" id="cv">
        <div class="cv-left"><h2>Mon <em>CV</em></h2><p>L'ensemble de mon parcours en un document téléchargeable.</p><a href="CV_VassalClemence.pdf" download class="btn-primary">Télécharger mon CV</a></div>
        <div class="cv-preview"><div class="cv-line gold"></div><div class="cv-line short"></div><div style="height:0.8rem"></div><div class="cv-line medium"></div><div class="cv-line short"></div><div class="cv-line medium"></div><div style="height:0.8rem"></div><div class="cv-line"></div><div class="cv-line short"></div><div class="cv-line medium"></div><div class="cv-line short"></div></div>
      </section>

      <section class="recommandations" id="recommandations">
        <div class="section-inner">
          <div class="section-header"><span class="section-number">05</span><h2>Recom<em>mandations</em></h2></div>
          <p class="reco-intro">Des personnes avec lesquelles j'ai eu la chance de travailler ont bien voulu témoigner de mon engagement et de mes compétences.</p>
          <div class="reco-grid">
            <article class="reco-card"><div class="reco-quote">“</div><div class="reco-company">Les Musiques de la Boulangère</div><div class="reco-period">2025 – 2026</div><p>Ajoute ici un extrait de ta lettre de recommandation ou une citation de ton responsable.</p><a href="#" class="reco-download">Télécharger la lettre</a></article>
            <article class="reco-card"><div class="reco-quote">“</div><div class="reco-company">Canon France</div><div class="reco-period">2024</div><p>Ajoute ici un extrait de ta lettre de recommandation ou une citation de ton responsable.</p><a href="#" class="reco-download">Télécharger la lettre</a></article>
            <article class="reco-card"><div class="reco-quote">“</div><div class="reco-company">BETC – Havas</div><div class="reco-period">2024</div><p>Ajoute ici un extrait de ta lettre de recommandation ou une citation de ton responsable.</p><a href="#" class="reco-download">Télécharger la lettre</a></article>
          </div>
        </div>
      </section>

      <section class="contact" id="contact">
        <div>
          <p class="eyebrow">Contact</p>
          <h2>Travaillons <em>ensemble</em></h2>
          <p class="contact-sub">Disponible pour un poste de chargée de projets culturels à partir de septembre 2026. N'hésitez pas à me contacter pour échanger.</p>
          <a href="mailto:clemence.vassal@orange.fr" class="btn-primary">Envoyer un e-mail</a>
        </div>
        <div class="contact-links">
          <a href="mailto:clemence.vassal@orange.fr" class="contact-link"><div class="contact-link-icon">✉</div><div><span class="contact-link-label">E-mail</span><span class="contact-link-value">clemence.vassal@orange.fr</span></div></a>
          <a href="tel:0630041850" class="contact-link"><div class="contact-link-icon">✆</div><div><span class="contact-link-label">Téléphone</span><span class="contact-link-value">06 30 04 18 50</span></div></a>
          <a href="https://www.linkedin.com/in/clemence-vassal" target="_blank" rel="noreferrer" class="contact-link"><div class="contact-link-icon">in</div><div><span class="contact-link-label">LinkedIn</span><span class="contact-link-value">linkedin.com/in/clemence-vassal</span></div></a>
          <div class="contact-link"><div class="contact-link-icon">⌖</div><div><span class="contact-link-label">Localisation</span><span class="contact-link-value">Paris, France</span></div></div>
        </div>
      </section>
    </main>

    <footer>
      <p>© Clémence Vassal</p>
      <p>Chargée de projets culturels · Disponible septembre 2026</p>
    </footer>
  </div>
</body>
</html>

