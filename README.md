# Quito_eterno
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quito Eterno — Turismo & Aventura</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --verde: #1a3d2b;
    --verde-claro: #2d6a4a;
    --dorado: #c9882a;
    --dorado-claro: #e8a83e;
    --crema: #f7f3ec;
    --terracota: #8b4513;
    --blanco: #ffffff;
    --gris: #666;
    --gris-claro: #f0ece4;
    --sombra: rgba(26,61,43,0.15);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--crema);
    color: #2a2a2a;
    min-height: 100vh;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(26,61,43,0.97);
    backdrop-filter: blur(8px);
    padding: 0 2rem;
    display: flex; align-items: center; justify-content: space-between;
    height: 68px;
    border-bottom: 2px solid var(--dorado);
  }
  .nav-logo {
    font-family: 'Playfair Display', serif;
    color: var(--dorado);
    font-size: 1.5rem;
    font-weight: 900;
    letter-spacing: 1px;
    cursor: pointer;
  }
  .nav-logo span { color: var(--blanco); font-weight: 400; font-style: italic; font-size: 0.9rem; display: block; }
  .nav-links { display: flex; gap: 0.25rem; }
  .nav-links button {
    background: none; border: none; cursor: pointer;
    color: rgba(255,255,255,0.8);
    font-family: 'Inter', sans-serif;
    font-size: 0.82rem; font-weight: 500;
    padding: 0.4rem 0.9rem;
    border-radius: 20px;
    transition: all 0.25s;
    letter-spacing: 0.5px;
    text-transform: uppercase;
  }
  .nav-links button:hover, .nav-links button.active {
    background: var(--dorado);
    color: var(--blanco);
  }

  /* ── PÁGINAS ── */
  .page { display: none; min-height: 100vh; padding-top: 68px; animation: fadeIn 0.4s ease; }
  .page.active { display: block; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }

  /* ── HERO ── */
  .hero {
    position: relative; height: calc(100vh - 68px);
    background: linear-gradient(160deg, #0d2218 0%, #1a3d2b 40%, #2d6a4a 100%);
    overflow: hidden;
    display: flex; align-items: center; justify-content: center;
    text-align: center;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background-image:
      radial-gradient(circle at 20% 50%, rgba(201,136,42,0.12) 0%, transparent 50%),
      radial-gradient(circle at 80% 20%, rgba(201,136,42,0.08) 0%, transparent 40%);
  }
  .hero-pattern {
    position: absolute; inset: 0; opacity: 0.04;
    background-image: repeating-linear-gradient(45deg, #c9882a 0, #c9882a 1px, transparent 0, transparent 50%);
    background-size: 20px 20px;
  }
  .hero-img {
    position: absolute; inset: 0;
    background: url('https://images.unsplash.com/photo-1602602027771-cd5df40e8bdb?w=1600&q=80') center/cover no-repeat;
    opacity: 0.25;
  }
  .hero-content { position: relative; z-index: 2; max-width: 780px; padding: 2rem; }
  .hero-eyebrow {
    display: inline-block;
    background: var(--dorado);
    color: var(--blanco);
    font-size: 0.72rem; font-weight: 600;
    letter-spacing: 3px; text-transform: uppercase;
    padding: 0.35rem 1.2rem;
    border-radius: 20px;
    margin-bottom: 1.5rem;
  }
  .hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 8vw, 6rem);
    font-weight: 900;
    color: var(--blanco);
    line-height: 1.05;
    margin-bottom: 0.5rem;
  }
  .hero h1 em { color: var(--dorado); font-style: italic; }
  .hero-sub {
    color: rgba(255,255,255,0.75);
    font-size: 1.1rem; font-weight: 300;
    margin: 1.2rem 0 2.5rem;
    line-height: 1.6;
  }
  .hero-alti {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(201,136,42,0.4);
    color: var(--dorado-claro);
    font-size: 0.85rem; padding: 0.5rem 1.2rem;
    border-radius: 30px; margin-bottom: 2rem;
  }
  .hero-btns { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }
  .btn-primary {
    background: var(--dorado);
    color: var(--blanco);
    border: none; cursor: pointer;
    font-family: 'Inter', sans-serif;
    font-weight: 600; font-size: 0.9rem;
    padding: 0.85rem 2.2rem;
    border-radius: 30px;
    transition: all 0.25s;
    letter-spacing: 0.5px;
  }
  .btn-primary:hover { background: var(--dorado-claro); transform: translateY(-2px); box-shadow: 0 8px 24px rgba(201,136,42,0.4); }
  .btn-secondary {
    background: transparent;
    color: var(--blanco);
    border: 1.5px solid rgba(255,255,255,0.4);
    cursor: pointer;
    font-family: 'Inter', sans-serif;
    font-weight: 500; font-size: 0.9rem;
    padding: 0.85rem 2.2rem;
    border-radius: 30px;
    transition: all 0.25s;
  }
  .btn-secondary:hover { border-color: var(--dorado); color: var(--dorado); }

  /* ── STATS ── */
  .hero-stats {
    position: absolute; bottom: 0; left: 0; right: 0;
    background: rgba(13,34,24,0.9);
    backdrop-filter: blur(6px);
    display: flex; justify-content: center; gap: 0;
  }
  .stat {
    text-align: center; padding: 1.2rem 2.5rem;
    border-right: 1px solid rgba(201,136,42,0.2);
  }
  .stat:last-child { border-right: none; }
  .stat strong { display: block; font-family: 'Playfair Display', serif; color: var(--dorado); font-size: 1.8rem; }
  .stat span { color: rgba(255,255,255,0.6); font-size: 0.75rem; text-transform: uppercase; letter-spacing: 1px; }

  /* ── FEATURES HOME ── */
  .section { padding: 5rem 2rem; max-width: 1200px; margin: 0 auto; }
  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 4vw, 3rem);
    color: var(--verde);
    margin-bottom: 0.5rem;
  }
  .section-title em { color: var(--dorado); font-style: italic; }
  .section-sub { color: var(--gris); font-size: 1rem; margin-bottom: 3rem; max-width: 600px; }
  .divider {
    width: 60px; height: 3px;
    background: linear-gradient(90deg, var(--dorado), var(--dorado-claro));
    border-radius: 2px; margin: 1rem 0 1.5rem;
  }

  .cards-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.5rem; }
  .card {
    background: var(--blanco);
    border-radius: 16px;
    overflow: hidden;
    box-shadow: 0 4px 20px var(--sombra);
    transition: transform 0.3s, box-shadow 0.3s;
    cursor: pointer;
  }
  .card:hover { transform: translateY(-6px); box-shadow: 0 12px 36px var(--sombra); }
  .card-img {
    height: 220px;
    background-size: cover; background-position: center;
    position: relative;
  }
  .card-badge {
    position: absolute; top: 1rem; right: 1rem;
    background: var(--dorado);
    color: var(--blanco);
    font-size: 0.7rem; font-weight: 700;
    padding: 0.3rem 0.8rem; border-radius: 20px;
    letter-spacing: 0.5px; text-transform: uppercase;
  }
  .card-body { padding: 1.4rem; }
  .card-cat { color: var(--dorado); font-size: 0.72rem; text-transform: uppercase; letter-spacing: 2px; font-weight: 600; margin-bottom: 0.4rem; }
  .card h3 { font-family: 'Playfair Display', serif; font-size: 1.25rem; color: var(--verde); margin-bottom: 0.5rem; }
  .card p { color: var(--gris); font-size: 0.88rem; line-height: 1.6; margin-bottom: 1rem; }
  .card-footer { display: flex; justify-content: space-between; align-items: center; padding-top: 0.8rem; border-top: 1px solid #eee; }
  .price { font-family: 'Playfair Display', serif; font-size: 1.2rem; color: var(--verde); font-weight: 700; }
  .price span { font-size: 0.72rem; font-family: 'Inter', sans-serif; color: var(--gris); font-weight: 400; }
  .stars { color: var(--dorado); font-size: 0.85rem; }

  /* ── DESTINATIONS ── */
  .dest-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(340px, 1fr)); gap: 2rem; }
  .dest-card {
    border-radius: 20px; overflow: hidden;
    background: var(--blanco);
    box-shadow: 0 4px 24px var(--sombra);
    transition: transform 0.3s;
  }
  .dest-card:hover { transform: translateY(-4px); }
  .dest-img {
    height: 260px;
    background-size: cover; background-position: center;
    position: relative;
  }
  .dest-img::after {
    content: '';
    position: absolute; bottom: 0; left: 0; right: 0; height: 60%;
    background: linear-gradient(transparent, rgba(0,0,0,0.7));
  }
  .dest-img-info {
    position: absolute; bottom: 1rem; left: 1rem; z-index: 2; color: white;
  }
  .dest-img-info h3 { font-family: 'Playfair Display', serif; font-size: 1.4rem; }
  .dest-img-info span { font-size: 0.8rem; opacity: 0.85; }
  .dest-body { padding: 1.5rem; }
  .dest-meta { display: flex; gap: 1.5rem; margin-bottom: 1rem; }
  .dest-meta-item { text-align: center; }
  .dest-meta-item strong { display: block; color: var(--verde); font-family: 'Playfair Display', serif; font-size: 1.1rem; }
  .dest-meta-item span { color: var(--gris); font-size: 0.72rem; text-transform: uppercase; letter-spacing: 1px; }
  .dest-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; margin: 0.8rem 0 1.2rem; }
  .tag {
    background: var(--gris-claro); color: var(--verde);
    font-size: 0.72rem; padding: 0.25rem 0.7rem;
    border-radius: 20px; font-weight: 500;
  }
  .btn-reserve {
    width: 100%; padding: 0.8rem;
    background: var(--verde); color: var(--blanco);
    border: none; border-radius: 10px; cursor: pointer;
    font-family: 'Inter', sans-serif; font-weight: 600; font-size: 0.88rem;
    transition: background 0.25s;
  }
  .btn-reserve:hover { background: var(--verde-claro); }

  /* ── PACKAGES ── */
  .pkg-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.5rem; }
  .pkg-card {
    background: var(--blanco);
    border-radius: 20px;
    padding: 2rem;
    box-shadow: 0 4px 20px var(--sombra);
    border: 2px solid transparent;
    transition: all 0.3s;
    position: relative;
  }
  .pkg-card:hover, .pkg-card.featured { border-color: var(--dorado); }
  .pkg-card.featured { background: linear-gradient(135deg, var(--verde) 0%, var(--verde-claro) 100%); color: white; }
  .pkg-card.featured .pkg-price, .pkg-card.featured h3, .pkg-card.featured .pkg-feature { color: white; }
  .pkg-card.featured .pkg-feature-icon { color: var(--dorado-claro); }
  .pkg-badge {
    position: absolute; top: -12px; left: 50%; transform: translateX(-50%);
    background: var(--dorado); color: white;
    font-size: 0.7rem; font-weight: 700;
    padding: 0.3rem 1rem; border-radius: 20px;
    letter-spacing: 1px; text-transform: uppercase;
    white-space: nowrap;
  }
  .pkg-icon { font-size: 2.5rem; margin-bottom: 1rem; }
  .pkg-card h3 { font-family: 'Playfair Display', serif; font-size: 1.4rem; color: var(--verde); margin-bottom: 0.3rem; }
  .pkg-card p { color: var(--gris); font-size: 0.85rem; margin-bottom: 1.5rem; }
  .pkg-card.featured p { color: rgba(255,255,255,0.75); }
  .pkg-price {
    font-family: 'Playfair Display', serif;
    font-size: 2.5rem; font-weight: 900; color: var(--verde);
    margin-bottom: 1.5rem;
  }
  .pkg-price small { font-size: 0.9rem; font-family: 'Inter', sans-serif; font-weight: 400; color: var(--gris); }
  .pkg-features { list-style: none; margin-bottom: 2rem; }
  .pkg-feature {
    display: flex; align-items: center; gap: 0.6rem;
    padding: 0.4rem 0; color: #444;
    font-size: 0.87rem; border-bottom: 1px solid #f0f0f0;
  }
  .pkg-card.featured .pkg-feature { border-color: rgba(255,255,255,0.15); }
  .pkg-feature-icon { color: var(--dorado); font-size: 1rem; }

  /* ── CONTACTS ── */
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; align-items: start; }
  @media (max-width: 768px) { .contact-grid { grid-template-columns: 1fr; } }
  .contact-info h2 { font-family: 'Playfair Display', serif; font-size: 2rem; color: var(--verde); margin-bottom: 1rem; }
  .contact-item {
    display: flex; gap: 1rem; align-items: flex-start;
    background: var(--blanco); padding: 1.2rem; border-radius: 12px;
    margin-bottom: 1rem; box-shadow: 0 2px 12px var(--sombra);
  }
  .contact-icon {
    width: 48px; height: 48px; border-radius: 12px;
    background: linear-gradient(135deg, var(--verde), var(--verde-claro));
    display: flex; align-items: center; justify-content: center;
    font-size: 1.3rem; flex-shrink: 0;
  }
  .contact-item h4 { font-weight: 600; color: var(--verde); margin-bottom: 0.2rem; }
  .contact-item p { color: var(--gris); font-size: 0.88rem; line-height: 1.5; }

  /* ── REVIEWS ── */
  .reviews-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.5rem; margin-top: 3rem; }
  .review-card {
    background: var(--blanco);
    border-radius: 16px; padding: 1.8rem;
    box-shadow: 0 4px 20px var(--sombra);
    border-left: 4px solid var(--dorado);
    transition: transform 0.3s;
  }
  .review-card:hover { transform: translateY(-4px); }
  .review-stars { color: var(--dorado); font-size: 1rem; margin-bottom: 0.8rem; }
  .review-text { color: #444; font-size: 0.9rem; line-height: 1.7; margin-bottom: 1.2rem; font-style: italic; }
  .review-author { display: flex; align-items: center; gap: 0.8rem; }
  .review-avatar {
    width: 44px; height: 44px; border-radius: 50%;
    background-size: cover; background-position: center;
    border: 2px solid var(--dorado);
  }
  .review-author-info h4 { font-weight: 600; color: var(--verde); font-size: 0.9rem; }
  .review-author-info span { color: var(--gris); font-size: 0.78rem; }
  .review-score {
    display: inline-flex; align-items: center; gap: 0.4rem;
    background: var(--verde); color: white;
    font-size: 0.8rem; font-weight: 700;
    padding: 0.25rem 0.7rem; border-radius: 20px;
    margin-left: auto;
  }

  /* ── FORM ── */
  .form-card {
    background: var(--verde);
    border-radius: 20px; padding: 2.5rem;
    color: white;
  }
  .form-card h3 { font-family: 'Playfair Display', serif; font-size: 1.8rem; margin-bottom: 0.5rem; }
  .form-card p { color: rgba(255,255,255,0.7); font-size: 0.88rem; margin-bottom: 2rem; }
  .form-group { margin-bottom: 1.2rem; }
  .form-group label { display: block; color: rgba(255,255,255,0.85); font-size: 0.82rem; font-weight: 500; margin-bottom: 0.4rem; letter-spacing: 0.5px; }
  .form-group input, .form-group textarea, .form-group select {
    width: 100%; padding: 0.75rem 1rem;
    background: rgba(255,255,255,0.1);
    border: 1.5px solid rgba(255,255,255,0.2);
    border-radius: 10px; color: white;
    font-family: 'Inter', sans-serif; font-size: 0.9rem;
    transition: border-color 0.25s;
    outline: none;
  }
  .form-group input::placeholder, .form-group textarea::placeholder { color: rgba(255,255,255,0.4); }
  .form-group input:focus, .form-group textarea:focus, .form-group select:focus {
    border-color: var(--dorado);
  }
  .form-group select option { background: var(--verde); }
  .form-group textarea { resize: vertical; min-height: 100px; }
  .btn-submit {
    width: 100%; padding: 1rem;
    background: var(--dorado); color: white;
    border: none; border-radius: 12px; cursor: pointer;
    font-family: 'Inter', sans-serif; font-weight: 700; font-size: 1rem;
    transition: all 0.25s;
    margin-top: 0.5rem;
  }
  .btn-submit:hover { background: var(--dorado-claro); transform: translateY(-2px); }

  /* ── GALLERY ── */
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(2, 220px);
    gap: 1rem; margin-top: 2rem;
  }
  .gallery-item {
    border-radius: 14px; overflow: hidden;
    background-size: cover; background-position: center;
    position: relative; cursor: pointer;
    transition: transform 0.3s;
  }
  .gallery-item:hover { transform: scale(1.02); }
  .gallery-item:first-child { grid-row: span 2; }
  .gallery-item::after {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(transparent 50%, rgba(26,61,43,0.6));
    opacity: 0; transition: opacity 0.3s;
  }
  .gallery-item:hover::after { opacity: 1; }

  /* ── INFO BANNER ── */
  .info-banner {
    background: linear-gradient(135deg, var(--verde), var(--verde-claro));
    padding: 3.5rem 2rem;
    text-align: center; color: white;
  }
  .info-banner h2 { font-family: 'Playfair Display', serif; font-size: 2.2rem; margin-bottom: 1rem; }
  .info-banner p { color: rgba(255,255,255,0.8); max-width: 600px; margin: 0 auto 2rem; }
  .info-banner-grid { display: flex; justify-content: center; gap: 3rem; flex-wrap: wrap; margin-top: 2.5rem; }
  .info-banner-item { text-align: center; }
  .info-banner-item .num { font-family: 'Playfair Display', serif; font-size: 2.5rem; color: var(--dorado); }
  .info-banner-item .lbl { font-size: 0.8rem; opacity: 0.75; text-transform: uppercase; letter-spacing: 1px; }

  /* ── TIPS ── */
  .tips-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.5rem; }
  .tip-card {
    background: var(--blanco); border-radius: 16px; padding: 1.8rem;
    box-shadow: 0 4px 20px var(--sombra); text-align: center;
    border-top: 4px solid var(--dorado);
  }
  .tip-icon { font-size: 2.5rem; margin-bottom: 1rem; }
  .tip-card h4 { font-family: 'Playfair Display', serif; color: var(--verde); font-size: 1.1rem; margin-bottom: 0.5rem; }
  .tip-card p { color: var(--gris); font-size: 0.85rem; line-height: 1.6; }

  /* ── FOOTER ── */
  footer {
    background: #0d2218;
    color: rgba(255,255,255,0.6);
    text-align: center;
    padding: 2rem;
    font-size: 0.85rem;
  }
  footer strong { color: var(--dorado); }

  /* ── RESPONSIVE NAV ── */
  @media (max-width: 640px) {
    .nav-links { display: none; }
    .gallery-grid { grid-template-columns: 1fr 1fr; grid-template-rows: auto; }
    .gallery-item:first-child { grid-row: span 1; }
    .stat { padding: 0.8rem 1rem; }
    .stat strong { font-size: 1.3rem; }
    .hero-stats { flex-wrap: wrap; }
  }

  .whatsapp-float {
    position: fixed; bottom: 2rem; right: 2rem; z-index: 200;
    background: #25d366; color: white;
    width: 58px; height: 58px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.6rem; text-decoration: none;
    box-shadow: 0 4px 20px rgba(37,211,102,0.4);
    transition: transform 0.25s;
  }
  .whatsapp-float:hover { transform: scale(1.1); }
  .wsp-tooltip {
    position: fixed; bottom: 2.4rem; right: 5.5rem; z-index: 200;
    background: #25d366; color: white;
    padding: 0.4rem 1rem; border-radius: 20px;
    font-size: 0.8rem; font-weight: 600;
    white-space: nowrap;
    box-shadow: 0 2px 12px rgba(0,0,0,0.15);
  }

  /* rating bar */
  .rating-bar { margin: 0.4rem 0; }
  .rating-bar-label { display: flex; justify-content: space-between; font-size: 0.8rem; color: var(--gris); margin-bottom: 0.2rem; }
  .rating-bar-track { height: 8px; background: #eee; border-radius: 4px; }
  .rating-bar-fill { height: 100%; background: var(--dorado); border-radius: 4px; }

  .overall-rating {
    background: linear-gradient(135deg, var(--verde), var(--verde-claro));
    color: white; border-radius: 20px; padding: 2rem;
    text-align: center; margin-bottom: 2rem;
  }
  .overall-rating .big-num { font-family: 'Playfair Display', serif; font-size: 5rem; color: var(--dorado); line-height: 1; }
  .overall-rating p { opacity: 0.8; font-size: 0.85rem; }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo" onclick="showPage('inicio')">
    🦅 Quito Eterno
    <span>Capital del Mundo</span>
  </div>
  <div class="nav-links">
    <button onclick="showPage('inicio')" id="btn-inicio" class="active">Inicio</button>
    <button onclick="showPage('destinos')" id="btn-destinos">Destinos</button>
    <button onclick="showPage('paquetes')" id="btn-paquetes">Paquetes</button>
    <button onclick="showPage('galeria')" id="btn-galeria">Galería</button>
    <button onclick="showPage('contacto')" id="btn-contacto">Contacto & Opiniones</button>
  </div>
</nav>

<!-- WhatsApp -->
<div class="wsp-tooltip">¡Escríbenos!</div>
<a href="https://wa.me/593987654321" target="_blank" class="whatsapp-float">📱</a>

<!-- ════════════════ PÁGINA: INICIO ════════════════ -->
<div id="page-inicio" class="page active">

  <!-- Hero -->
  <div class="hero">
    <div class="hero-bg"></div>
    <div class="hero-pattern"></div>
    <div class="hero-img"></div>
    <div class="hero-content">
      <div class="hero-eyebrow">✦ La ciudad mitad del mundo ✦</div>
      <h1>Quito,<br><em>siempre eterno</em></h1>
      <div class="hero-alti">🏔️ 2.850 m sobre el nivel del mar · Patrimonio Cultural de la Humanidad</div>
      <p class="hero-sub">Descubre la magia del primer Patrimonio Cultural de la Humanidad.<br>Historia, naturaleza y aventura en una sola ciudad.</p>
      <div class="hero-btns">
        <button class="btn-primary" onclick="showPage('destinos')">Explorar destinos</button>
        <button class="btn-secondary" onclick="showPage('paquetes')">Ver paquetes</button>
      </div>
    </div>
    <div class="hero-stats">
      <div class="stat"><strong>500+</strong><span>Años de historia</span></div>
      <div class="stat"><strong>47</strong><span>Iglesias coloniales</span></div>
      <div class="stat"><strong>4.8★</strong><span>Valoración turistas</span></div>
      <div class="stat"><strong>320</strong><span>Días de sol/año</span></div>
    </div>
  </div>

  <!-- Highlights -->
  <div class="section">
    <div class="section-title">Lo mejor de <em>Quito</em></div>
    <div class="divider"></div>
    <p class="section-sub">Experiencias únicas que solo encontrarás en la capital más alta del mundo.</p>
    <div class="cards-grid">
      <div class="card" onclick="showPage('destinos')">
        <div class="card-img" style="background-image:url('https://images.unsplash.com/photo-1539650116574-75c0c6d73f6e?w=800&q=80')">
          <div class="card-badge">Imperdible</div>
        </div>
        <div class="card-body">
          <div class="card-cat">Centro Histórico</div>
          <h3>Casco Colonial UNESCO</h3>
          <p>Pasea por las calles empedradas, admira la Catedral Metropolitana y la Compañía de Jesús, joyas del barroco americano.</p>
          <div class="card-footer">
            <div class="price">$25 <span>/ persona</span></div>
            <div class="stars">★★★★★ 4.9</div>
          </div>
        </div>
      </div>
      <div class="card" onclick="showPage('destinos')">
        <div class="card-img" style="background-image:url('https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&q=80')">
          <div class="card-badge">Aventura</div>
        </div>
        <div class="card-body">
          <div class="card-cat">Volcán Pichincha</div>
          <h3>Teleférico & Cumbre</h3>
          <p>Sube en teleférico a 4.050 m y contempla Quito desde las alturas. Opcionalmente escala hasta el cráter del Rucu Pichincha.</p>
          <div class="card-footer">
            <div class="price">$18 <span>/ persona</span></div>
            <div class="stars">★★★★★ 4.8</div>
          </div>
        </div>
      </div>
      <div class="card" onclick="showPage('destinos')">
        <div class="card-img" style="background-image:url('https://images.unsplash.com/photo-1547036967-23d11aacaee0?w=800&q=80')">
          <div class="card-badge">Cultura</div>
        </div>
        <div class="card-body">
          <div class="card-cat">Mitad del Mundo</div>
          <h3>Ciudad Mitad del Mundo</h3>
          <p>Para tu foto icónica con un pie en cada hemisferio. Museos interactivos, artesanías y la experiencia única de estar en el ecuador.</p>
          <div class="card-footer">
            <div class="price">$15 <span>/ persona</span></div>
            <div class="stars">★★★★☆ 4.6</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Tips -->
  <div style="background: var(--gris-claro); padding: 4rem 2rem;">
    <div style="max-width:1200px; margin:0 auto;">
      <div class="section-title" style="text-align:center">Consejos para <em>viajeros</em></div>
      <div class="divider" style="margin: 1rem auto 1.5rem;"></div>
      <p class="section-sub" style="text-align:center; margin: 0 auto 3rem;">Todo lo que necesitas saber antes de visitar la capital ecuatoriana.</p>
      <div class="tips-grid">
        <div class="tip-card">
          <div class="tip-icon">🧥</div>
          <h4>El clima de Quito</h4>
          <p>Quito tiene "dos estaciones": seca (junio–septiembre) y lluviosa (octubre–mayo). Trae capas: mañanas frescas (~12°C) y tardes cálidas (~20°C).</p>
        </div>
        <div class="tip-card">
          <div class="tip-icon">💵</div>
          <h4>Moneda y pagos</h4>
          <p>Ecuador usa el dólar americano (USD). La mayoría de restaurantes y tiendas acepta tarjetas, pero ten efectivo para mercados.</p>
        </div>
        <div class="tip-card">
          <div class="tip-icon">🚌</div>
          <h4>Cómo moverse</h4>
          <p>El Metro de Quito conecta el centro con el norte. También hay Ecovía, Trolebús y taxis formales. Uber funciona muy bien.</p>
        </div>
        <div class="tip-card">
          <div class="tip-icon">🌿</div>
          <h4>Altitud</h4>
          <p>A 2.850 m puede sentirse el soroche (mal de altura). Toma tu primer día con calma, hidrátate bien y evita esfuerzos extremos.</p>
        </div>
      </div>
    </div>
  </div>

  <!-- Info banner -->
  <div class="info-banner">
    <h2>¿Por qué <em>Quito</em>?</h2>
    <p>Primera ciudad declarada Patrimonio Cultural de la Humanidad por la UNESCO en 1978. Un destino único en el planeta.</p>
    <div class="info-banner-grid">
      <div class="info-banner-item"><div class="num">1978</div><div class="lbl">Patrimonio UNESCO</div></div>
      <div class="info-banner-item"><div class="num">470K</div><div class="lbl">Turistas/año</div></div>
      <div class="info-banner-item"><div class="num">$0°</div><div class="lbl">Latitud exacta</div></div>
      <div class="info-banner-item"><div class="num">2.8km</div><div class="lbl">Altitud promedio</div></div>
    </div>
    <br><br>
    <button class="btn-primary" onclick="showPage('paquetes')">Ver todos los paquetes →</button>
  </div>

</div>

<!-- ════════════════ PÁGINA: DESTINOS ════════════════ -->
<div id="page-destinos" class="page">
  <div class="section">
    <div class="section-title">Destinos <em>imperdibles</em></div>
    <div class="divider"></div>
    <p class="section-sub">Cada rincón de Quito tiene una historia que contar. Explora los lugares más emblemáticos.</p>
    <div class="dest-grid">

      <div class="dest-card">
        <div class="dest-img" style="background-image:url('https://images.unsplash.com/photo-1594736797933-d0501ba2fe65?w=800&q=80')">
          <div class="dest-img-info">
            <h3>Centro Histórico</h3>
            <span>📍 Centro, Quito</span>
          </div>
        </div>
        <div class="dest-body">
          <div class="dest-meta">
            <div class="dest-meta-item"><strong>$25</strong><span>Tour guiado</span></div>
            <div class="dest-meta-item"><strong>3–4h</strong><span>Duración</span></div>
            <div class="dest-meta-item"><strong>★ 4.9</strong><span>Valoración</span></div>
          </div>
          <p style="color:var(--gris); font-size:0.88rem; line-height:1.6; margin-bottom:0.8rem;">
            El centro más grande y mejor preservado de América Latina. Iglesias barrocas, plazas coloniales y conventos que datan del siglo XVI. Incluye: Plaza Grande, La Compañía, Convento de San Francisco y la Basílica del Voto Nacional.
          </p>
          <div class="dest-tags">
            <span class="tag">Historia</span><span class="tag">Arquitectura</span><span class="tag">Fotografía</span><span class="tag">Cultura</span>
          </div>
          <button class="btn-reserve" onclick="showPage('contacto')">Reservar tour →</button>
        </div>
      </div>

      <div class="dest-card">
        <div class="dest-img" style="background-image:url('https://images.unsplash.com/photo-1514282401047-d79a71a590e8?w=800&q=80')">
          <div class="dest-img-info">
            <h3>Teleférico Quito</h3>
            <span>📍 Volcán Pichincha</span>
          </div>
        </div>
        <div class="dest-body">
          <div class="dest-meta">
            <div class="dest-meta-item"><strong>$18</strong><span>Adulto</span></div>
            <div class="dest-meta-item"><strong>2–3h</strong><span>Duración</span></div>
            <div class="dest-meta-item"><strong>★ 4.8</strong><span>Valoración</span></div>
          </div>
          <p style="color:var(--gris); font-size:0.88rem; line-height:1.6; margin-bottom:0.8rem;">
            El teleférico más alto del mundo sube de 2.950 m a 4.050 m en tan solo 8 minutos. Vista panorámica de 360° sobre Quito y los volcanes andinos. Restaurante y tiendas en la cima.
          </p>
          <div class="dest-tags">
            <span class="tag">Aventura</span><span class="tag">Vista Panorámica</span><span class="tag">Naturaleza</span><span class="tag">Foto</span>
          </div>
          <button class="btn-reserve" onclick="showPage('contacto')">Reservar →</button>
        </div>
      </div>

      <div class="dest-card">
        <div class="dest-img" style="background-image:url('https://images.unsplash.com/photo-1589308078059-be1415eab4c3?w=800&q=80')">
          <div class="dest-img-info">
            <h3>Mitad del Mundo</h3>
            <span>📍 San Antonio, 22 km norte</span>
          </div>
        </div>
        <div class="dest-body">
          <div class="dest-meta">
            <div class="dest-meta-item"><strong>$15</strong><span>Por persona</span></div>
            <div class="dest-meta-item"><strong>2–3h</strong><span>Duración</span></div>
            <div class="dest-meta-item"><strong>★ 4.6</strong><span>Valoración</span></div>
          </div>
          <p style="color:var(--gris); font-size:0.88rem; line-height:1.6; margin-bottom:0.8rem;">
            Párate en ambos hemisferios a la vez. El complejo incluye el Monumento a la Mitad del Mundo, el Museo Intiñan (con experimentos únicos a 0° latitud), mercado de artesanías y shows culturales.
          </p>
          <div class="dest-tags">
            <span class="tag">Icónico</span><span class="tag">Museo</span><span class="tag">Artesanías</span><span class="tag">Familia</span>
          </div>
          <button class="btn-reserve" onclick="showPage('contacto')">Reservar →</button>
        </div>
      </div>

      <div class="dest-card">
        <div class="dest-img" style="background-image:url('https://images.unsplash.com/photo-1582650625119-3a31f8fa2699?w=800&q=80')">
          <div class="dest-img-info">
            <h3>Parque La Carolina</h3>
            <span>📍 Norte de Quito</span>
          </div>
        </div>
        <div class="dest-body">
          <div class="dest-meta">
            <div class="dest-meta-item"><strong>Gratis</strong><span>Entrada</span></div>
            <div class="dest-meta-item"><strong>Todo el día</strong><span>Duración</span></div>
            <div class="dest-meta-item"><strong>★ 4.5</strong><span>Valoración</span></div>
          </div>
          <p style="color:var(--gris); font-size:0.88rem; line-height:1.6; margin-bottom:0.8rem;">
            El parque más grande del norte de Quito. Laguna artificial, Jardín Botánico (entrada $3.50), museo de ciencias naturales, ciclovía y canchas deportivas. Ideal para relajarse con la familia.
          </p>
          <div class="dest-tags">
            <span class="tag">Gratuito</span><span class="tag">Familia</span><span class="tag">Naturaleza</span><span class="tag">Deporte</span>
          </div>
          <button class="btn-reserve" onclick="showPage('contacto')">Más info →</button>
        </div>
      </div>

      <div class="dest-card">
        <div class="dest-img" style="background-image:url('https://images.unsplash.com/photo-1549880338-65ddcdfd017b?w=800&q=80')">
          <div class="dest-img-info">
            <h3>Mercado Central</h3>
            <span>📍 Centro Histórico</span>
          </div>
        </div>
        <div class="dest-body">
          <div class="dest-meta">
            <div class="dest-meta-item"><strong>$20</strong><span>Tour gastro</span></div>
            <div class="dest-meta-item"><strong>2h</strong><span>Duración</span></div>
            <div class="dest-meta-item"><strong>★ 4.7</strong><span>Valoración</span></div>
          </div>
          <p style="color:var(--gris); font-size:0.88rem; line-height:1.6; margin-bottom:0.8rem;">
            Tour gastronómico por el corazón culinario de Quito. Degusta caldo de patas, empanadas de viento, hornado, colada morada y el famoso ceviche de chochos. La mejor experiencia para los amantes de la cocina ecuatoriana.
          </p>
          <div class="dest-tags">
            <span class="tag">Gastronomía</span><span class="tag">Local</span><span class="tag">Mercado</span><span class="tag">Degustación</span>
          </div>
          <button class="btn-reserve" onclick="showPage('contacto')">Reservar →</button>
        </div>
      </div>

      <div class="dest-card">
        <div class="dest-img" style="background-image:url('https://images.unsplash.com/photo-1551632811-561732d1e306?w=800&q=80')">
          <div class="dest-img-info">
            <h3>Cotopaxi Day Trip</h3>
            <span>📍 A 90 min de Quito</span>
          </div>
        </div>
        <div class="dest-body">
          <div class="dest-meta">
            <div class="dest-meta-item"><strong>$65</strong><span>Todo incluido</span></div>
            <div class="dest-meta-item"><strong>Día completo</strong><span>Duración</span></div>
            <div class="dest-meta-item"><strong>★ 4.9</strong><span>Valoración</span></div>
          </div>
          <p style="color:var(--gris); font-size:0.88rem; line-height:1.6; margin-bottom:0.8rem;">
            Excursión de día completo al Volcán Cotopaxi (5.897 m), el volcán activo más alto del mundo. Senderismo hasta el refugio a 4.800 m, laguna de Limpiopungo y almuerzo típico incluido.
          </p>
          <div class="dest-tags">
            <span class="tag">Volcán</span><span class="tag">Senderismo</span><span class="tag">Todo incluido</span><span class="tag">Aventura</span>
          </div>
          <button class="btn-reserve" onclick="showPage('contacto')">Reservar →</button>
        </div>
      </div>

    </div>
  </div>
</div>

<!-- ════════════════ PÁGINA: PAQUETES ════════════════ -->
<div id="page-paquetes" class="page">
  <div class="section">
    <div class="section-title">Nuestros <em>paquetes</em></div>
    <div class="divider"></div>
    <p class="section-sub">Escoge el plan perfecto para tu visita a Quito. Todos incluyen guía bilingüe y transporte.</p>

    <div class="pkg-grid">

      <div class="pkg-card">
        <div class="pkg-icon">🌿</div>
        <h3>Quito Esencial</h3>
        <p>Ideal para escapadas cortas de fin de semana. Lo más representativo de la ciudad.</p>
        <div class="pkg-price">$89 <small>/ persona · 2 días</small></div>
        <ul class="pkg-features">
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Tour Centro Histórico UNESCO</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Teleférico al Pichincha</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Degustación gastronómica</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Guía en español e inglés</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Transporte incluido</li>
          <li class="pkg-feature" style="color:#bbb"><span>✗</span> Alojamiento</li>
          <li class="pkg-feature" style="color:#bbb"><span>✗</span> Excursiones extras</li>
        </ul>
        <button class="btn-reserve" onclick="showPage('contacto')">Reservar este plan</button>
      </div>

      <div class="pkg-card featured">
        <div class="pkg-badge">⭐ Más popular</div>
        <div class="pkg-icon">🦅</div>
        <h3>Quito Completo</h3>
        <p style="color:rgba(255,255,255,0.75)">La experiencia total para conocer todo lo que Quito tiene que ofrecer.</p>
        <div class="pkg-price">$185 <small style="color:rgba(255,255,255,0.6)">/ persona · 4 días</small></div>
        <ul class="pkg-features">
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Todo del paquete Esencial</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Visita Mitad del Mundo</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Day trip al Cotopaxi</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Mercado de artesanías</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> 3 noches en hotel ★★★★</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Desayunos incluidos</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Seguro de viaje</li>
        </ul>
        <button class="btn-reserve" style="background:var(--dorado); color:white;" onclick="showPage('contacto')">Reservar este plan</button>
      </div>

      <div class="pkg-card">
        <div class="pkg-icon">👑</div>
        <h3>Quito Premium</h3>
        <p>Experiencia de lujo con accesos exclusivos, hoteles boutique y experiencias privadas.</p>
        <div class="pkg-price">$320 <small>/ persona · 6 días</small></div>
        <ul class="pkg-features">
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Todo del paquete Completo</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Hotel boutique colonial</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Cena en restaurante gourmet</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Tour nocturno privado</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Clase de cocina ecuatoriana</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Traslados en vehículo premium</li>
          <li class="pkg-feature"><span class="pkg-feature-icon">✓</span> Guía personal dedicado</li>
        </ul>
        <button class="btn-reserve" onclick="showPage('contacto')">Reservar este plan</button>
      </div>

    </div>

    <!-- Comparación rápida -->
    <div style="margin-top:4rem; background:var(--blanco); border-radius:20px; padding:2rem; box-shadow:0 4px 20px var(--sombra);">
      <h3 style="font-family:'Playfair Display',serif; color:var(--verde); font-size:1.5rem; margin-bottom:1.5rem; text-align:center;">Precios por atracción individual</h3>
      <div style="overflow-x:auto;">
        <table style="width:100%; border-collapse:collapse; font-size:0.88rem;">
          <thead>
            <tr style="background:var(--verde); color:white;">
              <th style="padding:0.8rem 1rem; text-align:left; border-radius:8px 0 0 0;">Atracción</th>
              <th style="padding:0.8rem 1rem; text-align:center;">Adulto</th>
              <th style="padding:0.8rem 1rem; text-align:center;">Niño</th>
              <th style="padding:0.8rem 1rem; text-align:center; border-radius:0 8px 0 0;">Horario</th>
            </tr>
          </thead>
          <tbody>
            <tr style="border-bottom:1px solid #eee;">
              <td style="padding:0.8rem 1rem; font-weight:500; color:var(--verde);">🏛️ Tour Centro Histórico</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$25</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$15</td>
              <td style="padding:0.8rem 1rem; text-align:center; color:var(--gris);">9:00 – 13:00</td>
            </tr>
            <tr style="border-bottom:1px solid #eee; background:#fafafa;">
              <td style="padding:0.8rem 1rem; font-weight:500; color:var(--verde);">🚡 Teleférico Quito</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$18</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$12</td>
              <td style="padding:0.8rem 1rem; text-align:center; color:var(--gris);">8:00 – 19:00</td>
            </tr>
            <tr style="border-bottom:1px solid #eee;">
              <td style="padding:0.8rem 1rem; font-weight:500; color:var(--verde);">🌐 Mitad del Mundo</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$15</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$9</td>
              <td style="padding:0.8rem 1rem; text-align:center; color:var(--gris);">9:00 – 18:00</td>
            </tr>
            <tr style="border-bottom:1px solid #eee; background:#fafafa;">
              <td style="padding:0.8rem 1rem; font-weight:500; color:var(--verde);">🍴 Tour Gastronómico</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$20</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$12</td>
              <td style="padding:0.8rem 1rem; text-align:center; color:var(--gris);">10:00 – 13:00</td>
            </tr>
            <tr>
              <td style="padding:0.8rem 1rem; font-weight:500; color:var(--verde);">🏔️ Excursión Cotopaxi</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$65</td>
              <td style="padding:0.8rem 1rem; text-align:center;">$45</td>
              <td style="padding:0.8rem 1rem; text-align:center; color:var(--gris);">6:00 – 18:00</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</div>

<!-- ════════════════ PÁGINA: GALERÍA ════════════════ -->
<div id="page-galeria" class="page">
  <div class="section">
    <div class="section-title"><em>Galería</em> fotográfica</div>
    <div class="divider"></div>
    <p class="section-sub">Una muestra visual del encanto que te espera en Quito. Cada imagen, una historia.</p>
    <div class="gallery-grid">
      <div class="gallery-item" style="background-image:url('https://images.unsplash.com/photo-1602602027771-cd5df40e8bdb?w=800&q=80')"></div>
      <div class="gallery-item" style="background-image:url('https://images.unsplash.com/photo-1539650116574-75c0c6d73f6e?w=800&q=80')"></div>
      <div class="gallery-item" style="background-image:url('https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&q=80')"></div>
      <div class="gallery-item" style="background-image:url('https://images.unsplash.com/photo-1589308078059-be1415eab4c3?w=800&q=80')"></div>
      <div class="gallery-item" style="background-image:url('https://images.unsplash.com/photo-1551632811-561732d1e306?w=800&q=80')"></div>
    </div>

    <!-- Segunda galería -->
    <div style="margin-top:3rem;">
      <h3 style="font-family:'Playfair Display',serif; color:var(--verde); font-size:1.5rem; margin-bottom:1.5rem;">Gastronomía ecuatoriana 🍽️</h3>
      <div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(200px, 1fr)); gap:1rem;">
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1547036967-23d11aacaee0?w=600&q=80') center/cover"></div>
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1569058242253-92a9c755a0ec?w=600&q=80') center/cover"></div>
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=600&q=80') center/cover"></div>
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=600&q=80') center/cover"></div>
      </div>
    </div>

    <div style="margin-top:3rem;">
      <h3 style="font-family:'Playfair Display',serif; color:var(--verde); font-size:1.5rem; margin-bottom:1.5rem;">Artesanías & Cultura 🎨</h3>
      <div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(200px, 1fr)); gap:1rem;">
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1524492412937-b28074a5d7da?w=600&q=80') center/cover"></div>
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=600&q=80') center/cover"></div>
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1518998053901-5348d3961a04?w=600&q=80') center/cover"></div>
        <div style="border-radius:14px; overflow:hidden; height:180px; background:url('https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=600&q=80') center/cover"></div>
      </div>
    </div>
  </div>
</div>

<!-- ════════════════ PÁGINA: CONTACTO & OPINIONES ════════════════ -->
<div id="page-contacto" class="page">
  <div class="section">
    <div class="section-title">Contacto & <em>Opiniones</em></div>
    <div class="divider"></div>
    <p class="section-sub">¿Listo para vivir Quito? Escríbenos o llámanos. También lee lo que dicen nuestros viajeros.</p>

    <div class="contact-grid">
      <!-- Contactos -->
      <div>
        <div class="contact-info">
          <h2>¿Cómo llegar <em>a nosotros?</em></h2>
          <div class="divider"></div>
          <br>
        </div>

        <div class="contact-item">
          <div class="contact-icon">📞</div>
          <div>
            <h4>Teléfono principal</h4>
            <p>+593 2 255-6789<br>Lunes a Viernes: 8:00 – 18:00<br>Sábados: 9:00 – 14:00</p>
          </div>
        </div>

        <div class="contact-item">
          <div class="contact-icon">📱</div>
          <div>
            <h4>WhatsApp</h4>
            <p>+593 98 765-4321<br>Respuesta en menos de 1 hora<br>También por Telegram</p>
          </div>
        </div>

        <div class="contact-item">
          <div class="contact-icon">✉️</div>
          <div>
            <h4>Correo electrónico</h4>
            <p>info@quitoeterno.ec<br>reservas@quitoeterno.ec<br>Respuesta en menos de 24h</p>
          </div>
        </div>

        <div class="contact-item">
          <div class="contact-icon">📍</div>
          <div>
            <h4>Oficina física</h4>
            <p>García Moreno N2-60 y Sucre<br>Centro Histórico, Quito, Ecuador<br>Frente a la Plaza Grande</p>
          </div>
        </div>

        <div class="contact-item">
          <div class="contact-icon">🌐</div>
          <div>
            <h4>Redes sociales</h4>
            <p>@QuitoEterno en Instagram, Facebook y TikTok<br>+15.000 seguidores · Contenido diario de Quito</p>
          </div>
        </div>
      </div>

      <!-- Formulario -->
      <div class="form-card">
        <h3>Envíanos un mensaje</h3>
        <p>Cuéntanos qué quieres conocer de Quito y te armaremos un itinerario personalizado.</p>
        <div class="form-group">
          <label>Nombre completo</label>
          <input type="text" placeholder="Ej. María García">
        </div>
        <div class="form-group">
          <label>Correo electrónico</label>
          <input type="email" placeholder="tu@email.com">
        </div>
        <div class="form-group">
          <label>WhatsApp / Teléfono</label>
          <input type="text" placeholder="+1 555 123 4567">
        </div>
        <div class="form-group">
          <label>¿Qué te interesa?</label>
          <select>
            <option>Tour Centro Histórico</option>
            <option>Teleférico & Pichincha</option>
            <option>Paquete Quito Esencial (2 días)</option>
            <option>Paquete Quito Completo (4 días)</option>
            <option>Paquete Premium (6 días)</option>
            <option>Excursión al Cotopaxi</option>
            <option>Tour personalizado</option>
          </select>
        </div>
        <div class="form-group">
          <label>Mensaje</label>
          <textarea placeholder="Cuéntanos cuántas personas sois, fechas aproximadas y cualquier preferencia especial..."></textarea>
        </div>
        <button class="btn-submit" onclick="alert('¡Mensaje enviado! Te contactaremos en menos de 24 horas. 🦅')">Enviar consulta →</button>
      </div>
    </div>

    <!-- Opiniones -->
    <div style="margin-top:5rem;">
      <div class="section-title">Lo que dicen nuestros <em>viajeros</em></div>
      <div class="divider"></div>

      <div style="display:grid; grid-template-columns:1fr 2fr; gap:2rem; margin-top:2rem; align-items:start;" id="reviews-layout">
        <div class="overall-rating">
          <div class="big-num">4.8</div>
          <div class="review-stars">★★★★★</div>
          <p>Basado en 847 reseñas verificadas</p>
          <br>
          <div class="rating-bar">
            <div class="rating-bar-label"><span>Atención</span><span>4.9</span></div>
            <div class="rating-bar-track"><div class="rating-bar-fill" style="width:98%"></div></div>
          </div>
          <div class="rating-bar">
            <div class="rating-bar-label"><span>Guías</span><span>4.9</span></div>
            <div class="rating-bar-track"><div class="rating-bar-fill" style="width:98%"></div></div>
          </div>
          <div class="rating-bar">
            <div class="rating-bar-label"><span>Precio/calidad</span><span>4.7</span></div>
            <div class="rating-bar-track"><div class="rating-bar-fill" style="width:94%"></div></div>
          </div>
          <div class="rating-bar">
            <div class="rating-bar-label"><span>Puntualidad</span><span>4.8</span></div>
            <div class="rating-bar-track"><div class="rating-bar-fill" style="width:96%"></div></div>
          </div>
          <div class="rating-bar">
            <div class="rating-bar-label"><span>Seguridad</span><span>4.9</span></div>
            <div class="rating-bar-track"><div class="rating-bar-fill" style="width:98%"></div></div>
          </div>
        </div>

        <div class="reviews-grid" style="margin-top:0;">
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p class="review-text">"Una experiencia que jamás olvidaré. El guía Carlos nos llevó por calles escondidas del centro histórico que no están en ningún mapa. La iglesia de La Compañía me dejó sin palabras. ¡Quito es mágica!"</p>
            <div class="review-author">
              <div class="review-avatar" style="background-image:url('https://randomuser.me/api/portraits/women/44.jpg')"></div>
              <div class="review-author-info">
                <h4>Ana Martínez</h4>
                <span>🇪🇸 Madrid, España · Junio 2025</span>
              </div>
              <div class="review-score">5.0 ★</div>
            </div>
          </div>
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p class="review-text">"Contratamos el paquete completo de 4 días y superó todas nuestras expectativas. El día en el Cotopaxi fue increíble. Los desayunos del hotel eran deliciosos con productos locales. 100% recomendado."</p>
            <div class="review-author">
              <div class="review-avatar" style="background-image:url('https://randomuser.me/api/portraits/men/32.jpg')"></div>
              <div class="review-author-info">
                <h4>Lucas Fernández</h4>
                <span>🇦🇷 Buenos Aires · Mayo 2025</span>
              </div>
              <div class="review-score">5.0 ★</div>
            </div>
          </div>
          <div class="review-card">
            <div class="review-stars">★★★★☆</div>
            <p class="review-text">"Gran organización, todo muy puntual. El tour gastronómico por el mercado central fue una revelación — la comida ecuatoriana es riquísima. Le quito una estrella porque llovió el día del teleférico, pero eso no es culpa de ellos 😄"</p>
            <div class="review-author">
              <div class="review-avatar" style="background-image:url('https://randomuser.me/api/portraits/women/68.jpg')"></div>
              <div class="review-author-info">
                <h4>Sophie Leclerc</h4>
                <span>🇫🇷 París, Francia · Abril 2025</span>
              </div>
              <div class="review-score">4.0 ★</div>
            </div>
          </div>
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p class="review-text">"Viajé solo y me preocupaba la seguridad, pero me sentí protegido en todo momento. Los guías son muy profesionales y conocen la ciudad como nadie. La Mitad del Mundo fue un momento épico. ¡Volveré a Ecuador sin duda!"</p>
            <div class="review-author">
              <div class="review-avatar" style="background-image:url('https://randomuser.me/api/portraits/men/75.jpg')"></div>
              <div class="review-author-info">
                <h4>James Thompson</h4>
                <span>🇺🇸 New York, USA · Marzo 2025</span>
              </div>
              <div class="review-score">5.0 ★</div>
            </div>
          </div>
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p class="review-text">"Fuimos en familia con 3 niños y todo estuvo perfectamente adaptado. Los guías son pacientes y divertidos con los chicos. El museo Intiñan en la Mitad del Mundo fue el favorito de mis hijos. ¡Gracias Quito Eterno!"</p>
            <div class="review-author">
              <div class="review-avatar" style="background-image:url('https://randomuser.me/api/portraits/women/23.jpg')"></div>
              <div class="review-author-info">
                <h4>Valentina Rossi</h4>
                <span>🇮🇹 Milán, Italia · Febrero 2025</span>
              </div>
              <div class="review-score">5.0 ★</div>
            </div>
          </div>
          <div class="review-card">
            <div class="review-stars">★★★★★</div>
            <p class="review-text">"El paquete premium fue un regalo de aniversario y fue perfecto. La cena en el restaurante gourmet con vista al Panecillo, la clase de cocina con la chef local, y el hotel boutique colonial — todo de primer nivel. Vale cada centavo."</p>
            <div class="review-author">
              <div class="review-avatar" style="background-image:url('https://randomuser.me/api/portraits/men/55.jpg')"></div>
              <div class="review-author-info">
                <h4>Rodrigo & Camila</h4>
                <span>🇲🇽 Ciudad de México · Enero 2025</span>
              </div>
              <div class="review-score">5.0 ★</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <strong>🦅 Quito Eterno</strong> — Turismo & Aventura<br>
  García Moreno N2-60, Centro Histórico, Quito, Ecuador<br>
  <span style="font-size:0.8rem; opacity:0.6;">© 2025 Quito Eterno. Todos los derechos reservados.</span>
</footer>

<script>
  function showPage(id) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.nav-links button').forEach(b => b.classList.remove('active'));
    document.getElementById('page-' + id).classList.add('active');
    const btn = document.getElementById('btn-' + id);
    if (btn) btn.classList.add('active');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  // Responsive reviews layout
  function checkLayout() {
    const layout = document.getElementById('reviews-layout');
    if (layout) {
      layout.style.gridTemplateColumns = window.innerWidth < 900 ? '1fr' : '1fr 2fr';
    }
  }
  window.addEventListener('resize', checkLayout);
  checkLayout();
</script>
</body>
</html>
