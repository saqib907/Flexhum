# Flexhum
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>FlexHum — Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300;400;500;600&family=Space+Grotesk:wght@400;600;700&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --ink: #0a0a0a;
      --paper: #f5f0e8;
      --accent: #e63c1e;
      --accent2: #f5a623;
      --muted: #6b6460;
      --card-bg: #ffffff;
      --border: #e0d9d0;
    }

    body {
      background: var(--paper);
      color: var(--ink);
      font-family: 'Inter', sans-serif;
      min-height: 100vh;
    }

    /* ── HEADER ── */
    header {
      background: var(--ink);
      padding: 0 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 64px;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 28px;
      color: #fff;
      letter-spacing: 2px;
    }

    .logo span {
      color: var(--accent);
    }

    .header-links {
      display: flex;
      gap: 16px;
      align-items: center;
    }

    .header-links a {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: rgba(255,255,255,0.08);
      transition: background 0.2s;
      text-decoration: none;
    }

    .header-links a:hover { background: var(--accent); }
    .header-links a svg { width: 18px; height: 18px; fill: #fff; }

    /* ── HERO ── */
    .hero {
      padding: 64px 24px 48px;
      max-width: 900px;
      margin: 0 auto;
    }

    .hero-eyebrow {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 12px;
    }

    .hero h1 {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(52px, 10vw, 96px);
      line-height: 0.95;
      color: var(--ink);
      letter-spacing: 1px;
      margin-bottom: 20px;
    }

    .hero h1 em {
      font-style: normal;
      color: var(--accent);
      -webkit-text-stroke: 0px;
    }

    .hero-desc {
      font-size: 15px;
      color: var(--muted);
      max-width: 480px;
      line-height: 1.65;
      margin-bottom: 32px;
    }

    .hero-cta {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: var(--accent);
      color: #fff;
      padding: 14px 28px;
      border-radius: 4px;
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 600;
      font-size: 14px;
      letter-spacing: 0.5px;
      text-decoration: none;
      transition: background 0.2s, transform 0.15s;
    }

    .hero-cta:hover { background: #c42e12; transform: translateY(-1px); }

    /* ── DIVIDER ── */
    .divider {
      height: 2px;
      background: linear-gradient(90deg, var(--accent) 0%, var(--accent2) 50%, transparent 100%);
      max-width: 900px;
      margin: 0 auto 48px;
    }

    /* ── SECTION LABEL ── */
    .section-label {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 10px;
      font-weight: 600;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 24px;
    }

    /* ── PORTFOLIO SECTION ── */
    .portfolio-section {
      max-width: 900px;
      margin: 0 auto;
      padding: 0 24px 80px;
    }

    .portfolio-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 28px;
      flex-wrap: wrap;
      gap: 12px;
    }

    .portfolio-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 36px;
      letter-spacing: 1px;
    }

    /* Upload button */
    .upload-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--ink);
      color: #fff;
      padding: 10px 20px;
      border-radius: 4px;
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
      border: none;
      transition: background 0.2s;
    }

    .upload-btn:hover { background: #333; }
    .upload-btn svg { width: 16px; height: 16px; fill: #fff; }

    #file-input { display: none; }

    /* Grid */
    .portfolio-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 20px;
    }

    .design-card {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 6px;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
      position: relative;
    }

    .design-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 32px rgba(0,0,0,0.12);
    }

    .design-card img {
      width: 100%;
      aspect-ratio: 3/2;
      object-fit: cover;
      display: block;
    }

    .design-card-info {
      padding: 12px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .design-card-name {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 13px;
      font-weight: 600;
      color: var(--ink);
    }

    .design-card-tag {
      font-size: 10px;
      font-weight: 600;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: var(--accent);
      background: #fdf0ee;
      padding: 3px 8px;
      border-radius: 2px;
    }

    /* Delete btn on card */
    .card-delete {
      position: absolute;
      top: 8px;
      right: 8px;
      background: rgba(0,0,0,0.6);
      color: #fff;
      border: none;
      border-radius: 50%;
      width: 28px;
      height: 28px;
      font-size: 16px;
      cursor: pointer;
      display: none;
      align-items: center;
      justify-content: center;
      line-height: 1;
    }

    .design-card:hover .card-delete { display: flex; }

    /* Empty state */
    .empty-state {
      grid-column: 1 / -1;
      text-align: center;
      padding: 64px 24px;
      border: 2px dashed var(--border);
      border-radius: 8px;
      color: var(--muted);
    }

    .empty-state svg {
      width: 48px;
      height: 48px;
      fill: var(--border);
      margin-bottom: 16px;
    }

    .empty-state p {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 14px;
      margin-bottom: 8px;
      color: var(--muted);
    }

    .empty-state small { font-size: 12px; opacity: 0.7; }

    /* ── LIGHTBOX ── */
    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.92);
      z-index: 999;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .lightbox.active { display: flex; }

    .lightbox img {
      max-width: 90vw;
      max-height: 88vh;
      object-fit: contain;
      border-radius: 4px;
    }

    .lightbox-close {
      position: fixed;
      top: 20px;
      right: 24px;
      background: none;
      border: none;
      color: #fff;
      font-size: 32px;
      cursor: pointer;
      line-height: 1;
      opacity: 0.7;
      transition: opacity 0.2s;
    }

    .lightbox-close:hover { opacity: 1; }

    /* ── FOOTER / CONTACT ── */
    footer {
      background: var(--ink);
      padding: 48px 24px;
      text-align: center;
    }

    footer .footer-logo {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 40px;
      color: #fff;
      letter-spacing: 3px;
      margin-bottom: 8px;
    }

    footer .footer-logo span { color: var(--accent); }

    footer .footer-tag {
      font-size: 13px;
      color: rgba(255,255,255,0.4);
      margin-bottom: 32px;
      font-family: 'Inter', sans-serif;
    }

    .contact-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    .contact-btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 12px 24px;
      border-radius: 4px;
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 600;
      font-size: 14px;
      text-decoration: none;
      transition: transform 0.15s, opacity 0.2s;
    }

    .contact-btn:hover { transform: translateY(-2px); opacity: 0.9; }
    .contact-btn svg { width: 18px; height: 18px; }

    .btn-whatsapp { background: #25D366; color: #fff; }
    .btn-instagram { background: linear-gradient(135deg, #833ab4, #fd1d1d, #fcb045); color: #fff; }

    footer .footer-copy {
      margin-top: 32px;
      font-size: 11px;
      color: rgba(255,255,255,0.2);
      letter-spacing: 1px;
    }

    /* ── RESPONSIVE ── */
    @media (max-width: 480px) {
      .hero { padding: 40px 20px 32px; }
      .portfolio-section { padding: 0 16px 60px; }
    }
  </style>
</head>
<body>

<!-- HEADER -->
<header>
  <div class="logo">Flex<span>Hum</span></div>
  <div class="header-links">
    <!-- WhatsApp -->
    <a href="https://wa.me/919891376150?text=Hi%20FlexHum!%20I%20saw%20your%20portfolio%20and%20I%20want%20to%20order%20a%20design." target="_blank" title="WhatsApp">
      <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
    </a>
    <!-- Instagram -->
    <a href="https://www.instagram.com/flexhum.in?igsh=anUzNGltcWVhdmVk" target="_blank" title="Instagram">
      <svg viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
    </a>
  </div>
</header>

<!-- HERO -->
<section class="hero">
  <p class="hero-eyebrow">Poster · Flex · Banner · Print Design</p>
  <h1>Designs That<br/><em>Speak</em> Loud.</h1>
  <p class="hero-desc">Professional print-ready designs for your shop, event, or brand. Fast delivery. High resolution. Every time.</p>
  <a class="hero-cta" href="https://wa.me/919891376150?text=Hi%20FlexHum!%20I%20saw%20your%20portfolio%20and%20I%20want%20to%20order%20a%20design." target="_blank">
    <svg viewBox="0 0 24 24" style="width:18px;height:18px;fill:#fff"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
    Order on WhatsApp
  </a>
</section>

<div class="divider"></div>

<!-- PORTFOLIO -->
<section class="portfolio-section">
  <div class="portfolio-header">
    <div>
      <p class="section-label">Our Work</p>
      <h2 class="portfolio-title">Portfolio</h2>
    </div>
    <label for="file-input" class="upload-btn">
      <svg viewBox="0 0 24 24"><path d="M19 13v6H5v-6H3v6a2 2 0 002 2h14a2 2 0 002-2v-6h-2zm-6-7.17l2.59 2.58L17 7l-5-5-5 5 1.41 1.41L11 5.83V17h2V5.83z"/></svg>
      Add Design
    </label>
    <input type="file" id="file-input" accept="image/*" multiple />
  </div>

  <div class="portfolio-grid" id="portfolio-grid">
    <div class="empty-state" id="empty-state">
      <svg viewBox="0 0 24 24"><path d="M21 19V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.1 2-2zM8.5 13.5l2.5 3.01L14.5 12l4.5 6H5l3.5-4.5z"/></svg>
      <p>No designs yet</p>
      <small>Click "Add Design" to upload your work</small>
    </div>
  </div>
</section>

<!-- LIGHTBOX -->
<div class="lightbox" id="lightbox">
  <button class="lightbox-close" id="lightbox-close">&times;</button>
  <img src="" id="lightbox-img" alt="Design Preview"/>
</div>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">Flex<span>Hum</span></div>
  <p class="footer-tag">Poster · Flex · Banner · Print Design</p>
  <div class="contact-row">
    <a class="contact-btn btn-whatsapp" href="https://wa.me/919891376150?text=Hi%20FlexHum!%20I%20saw%20your%20portfolio%20and%20I%20want%20to%20order%20a%20design." target="_blank">
      <svg viewBox="0 0 24 24" style="fill:#fff"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
      WhatsApp Us
    </a>
    <a class="contact-btn btn-instagram" href="https://www.instagram.com/flexhum.in?igsh=anUzNGltcWVhdmVk" target="_blank">
      <svg viewBox="0 0 24 24" style="fill:#fff"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>
      Instagram
    </a>
  </div>
  <p class="footer-copy">© 2025 FlexHum · All Rights Reserved</p>
</footer>

<script>
  const grid = document.getElementById('portfolio-grid');
  const emptyState = document.getElementById('empty-state');
  const fileInput = document.getElementById('file-input');
  const lightbox = document.getElementById('lightbox');
  const lightboxImg = document.getElementById('lightbox-img');
  const lightboxClose = document.getElementById('lightbox-close');

  let designs = JSON.parse(localStorage.getItem('flexhum_designs') || '[]');

  const tags = ['Poster', 'Flex', 'Banner', 'Hoarding', 'Event', 'Promo'];

  function renderGrid() {
    // Remove old cards (keep empty state)
    Array.from(grid.querySelectorAll('.design-card')).forEach(c => c.remove());

    if (designs.length === 0) {
      emptyState.style.display = '';
      return;
    }

    emptyState.style.display = 'none';

    designs.forEach((d, i) => {
      const card = document.createElement('div');
      card.className = 'design-card';

      const img = document.createElement('img');
      img.src = d.src;
      img.alt = d.name;
      img.loading = 'lazy';

      const info = document.createElement('div');
      info.className = 'design-card-info';

      const name = document.createElement('span');
      name.className = 'design-card-name';
      name.textContent = d.name;

      const tag = document.createElement('span');
      tag.className = 'design-card-tag';
      tag.textContent = d.tag;

      const del = document.createElement('button');
      del.className = 'card-delete';
      del.innerHTML = '&times;';
      del.title = 'Remove';
      del.addEventListener('click', (e) => {
        e.stopPropagation();
        designs.splice(i, 1);
        localStorage.setItem('flexhum_designs', JSON.stringify(designs));
        renderGrid();
      });

      info.appendChild(name);
      info.appendChild(tag);
      card.appendChild(img);
      card.appendChild(info);
      card.appendChild(del);

      card.addEventListener('click', () => {
        lightboxImg.src = d.src;
        lightbox.classList.add('active');
      });

      grid.appendChild(card);
    });
  }

  fileInput.addEventListener('change', (e) => {
    const files = Array.from(e.target.files);
    let loaded = 0;

    files.forEach((file, fi) => {
      const reader = new FileReader();
      reader.onload = (ev) => {
        const cleanName = file.name.replace(/\.[^.]+$/, '').replace(/[-_]/g, ' ');
        designs.push({
          src: ev.target.result,
          name: cleanName || `Design ${designs.length + 1}`,
          tag: tags[designs.length % tags.length]
        });
        loaded++;
        if (loaded === files.length) {
          localStorage.setItem('flexhum_designs', JSON.stringify(designs));
          renderGrid();
        }
      };
      reader.readAsDataURL(file);
    });

    fileInput.value = '';
  });

  lightboxClose.addEventListener('click', () => lightbox.classList.remove('active'));
  lightbox.addEventListener('click', (e) => {
    if (e.target === lightbox) lightbox.classList.remove('active');
  });

  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') lightbox.classList.remove('active');
  });

  renderGrid();
</script>
</body>
</html>
