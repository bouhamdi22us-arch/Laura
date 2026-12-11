<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="description" content="Nike Air Max 1. El original." />
  <title>Nike Air Max 1</title>

  <style>
    :root {
      --bg: #f5f5f7;
      --ink: #1d1d1f;
      --muted: #6e6e73;
      --line: #d2d2d7;
      --blue: #0071e3;
    }

    * {
      box-sizing: border-box;
      margin: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: var(--bg);
      color: var(--ink);
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display",
        "Helvetica Neue", Arial, sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    img {
      display: block;
      width: 100%;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    a:focus-visible {
      outline: 2px solid var(--blue);
      outline-offset: 5px;
    }

    .nav {
      position: fixed;
      inset: 0 0 auto;
      z-index: 10;
      height: 52px;
      background: rgba(251, 251, 253, 0.82);
      backdrop-filter: saturate(180%) blur(20px);
      -webkit-backdrop-filter: saturate(180%) blur(20px);
    }

    .nav-inner {
      max-width: 1100px;
      height: 100%;
      margin: auto;
      padding: 0 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      font-size: 22px;
      font-weight: 950;
      font-style: italic;
      letter-spacing: -2px;
    }

    .nav-links {
      display: flex;
      gap: 36px;
      color: #424245;
      font-size: 12px;
    }

    .nav-links a:hover {
      color: #000;
    }

    .buy-small {
      padding: 7px 14px;
      border-radius: 999px;
      background: var(--ink);
      color: white;
      font-size: 12px;
      font-weight: 500;
    }

    .hero {
      min-height: 100svh;
      padding: 128px 24px 0;
      overflow: hidden;
      text-align: center;
    }

    .eyebrow {
      margin-bottom: 16px;
      font-size: 17px;
      font-weight: 600;
      letter-spacing: -0.02em;
    }

    h1 {
      font-size: clamp(64px, 10vw, 148px);
      line-height: 0.88;
      letter-spacing: -0.075em;
      font-weight: 700;
    }

    .hero-sub {
      margin-top: 26px;
      color: var(--muted);
      font-size: clamp(20px, 2vw, 28px);
      letter-spacing: -0.025em;
    }

    .actions {
      margin-top: 28px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 28px;
      font-size: 17px;
    }

    .button {
      display: inline-block;
      padding: 13px 24px;
      border-radius: 999px;
      background: var(--blue);
      color: white;
      font-weight: 500;
      transition: background 0.2s ease;
    }

    .button:hover {
      background: #0077ed;
    }

    .text-link {
      color: var(--blue);
    }

    .text-link:hover {
      text-decoration: underline;
    }

    .hero-media {
      width: min(1280px, 100%);
      aspect-ratio: 16 / 8.5;
      margin: 56px auto 0;
      overflow: hidden;
      background: #e7342a;
    }

    .hero-media img {
      height: 100%;
      object-fit: cover;
      object-position: center 52%;
    }

    .details {
      padding: 150px 24px 0;
      overflow: hidden;
      background: #000;
      color: #f5f5f7;
      text-align: center;
    }

    .details .eyebrow {
      color: #86868b;
    }

    .details h2 {
      max-width: 1000px;
      margin: auto;
      font-size: clamp(48px, 7.5vw, 108px);
      line-height: 0.98;
      letter-spacing: -0.06em;
    }

    .details h2 span {
      color: #86868b;
    }

    .details-media {
      max-width: 1280px;
      aspect-ratio: 16 / 10;
      margin: 80px auto 0;
      overflow: hidden;
      background: #111;
    }

    .details-media img {
      height: 100%;
      object-fit: cover;
    }

    .features {
      max-width: 1100px;
      margin: auto;
      padding: 100px 24px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
    }

    .feature {
      padding: 12px 24px;
      text-align: center;
    }

    .feature + .feature {
      border-left: 1px solid var(--line);
    }

    .feature strong {
      display: block;
      margin-bottom: 8px;
      font-size: clamp(24px, 3vw, 36px);
      letter-spacing: -0.04em;
    }

    .feature span {
      color: var(--muted);
      font-size: 15px;
    }

    .final {
      padding: 140px 24px;
      background: white;
      text-align: center;
    }

    .final h2 {
      margin-bottom: 32px;
      font-size: clamp(56px, 8vw, 112px);
      line-height: 0.95;
      letter-spacing: -0.065em;
    }

    footer {
      padding: 24px;
      display: flex;
      justify-content: space-between;
      gap: 20px;
      border-top: 1px solid var(--line);
      color: var(--muted);
      font-size: 12px;
    }

    @media (max-width: 700px) {
      .nav-links {
        display: none;
      }

      .hero {
        padding-top: 108px;
      }

      .hero-media {
        width: calc(100% + 48px);
        max-width: none;
        aspect-ratio: 4 / 5;
        margin-top: 44px;
      }

      .details {
        padding-top: 100px;
      }

      .details-media {
        width: calc(100% + 48px);
        aspect-ratio: 4 / 5;
        margin-top: 56px;
      }

      .features {
        padding: 60px 24px;
        grid-template-columns: 1fr;
      }

      .feature {
        padding: 30px;
      }

      .feature + .feature {
        border-left: 0;
        border-top: 1px solid var(--line);
      }

      .final {
        padding: 100px 24px;
      }

      footer {
        flex-direction: column;
      }
    }
  </style>
</head>

<body>
  <header class="nav">
    <div class="nav-inner">
      <a class="logo" href="#" aria-label="Nike, inicio">NIKE</a>

      <nav class="nav-links" aria-label="Navegación principal">
        <a href="#air">Air Max 1</a>
        <a href="#detalles">Detalles</a>
      </nav>

      <a
        class="buy-small"
        href="https://www.nike.com/es/w?q=air%20max%201"
      >
        Comprar
      </a>
    </div>
  </header>

  <main>
    <section class="hero" id="air">
      <p class="eyebrow">Nike Air Max 1</p>
      <h1>El original.</h1>
      <p class="hero-sub">Ahora, como siempre.</p>

      <div class="actions">
        <a
          class="button"
          href="https://www.nike.com/es/w?q=air%20max%201"
        >
          Comprar
        </a>
        <a class="text-link" href="#detalles">Ver más &nbsp;›</a>
      </div>

      <div class="hero-media">
        <!-- Sustituir por fotografía oficial del producto -->
        <img
          src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=2200&q=90"
          alt="Zapatilla Nike Air Max"
          fetchpriority="high"
        />
      </div>
    </section>

    <section class="details" id="detalles">
      <p class="eyebrow">Desde 1987</p>
      <h2>Air visible.<br /><span>Comodidad diaria.</span></h2>

      <div class="details-media">
        <img
          src="https://images.unsplash.com/photo-1600269452121-4f2416e55c28?auto=format&fit=crop&w=2200&q=90"
          alt="Detalle de una zapatilla Nike"
          loading="lazy"
        />
      </div>
    </section>

    <section class="features" aria-label="Características">
      <div class="feature">
        <strong>Air</strong>
        <span>Amortiguación</span>
      </div>
      <div class="feature">
        <strong>Malla</strong>
        <span>Ligereza</span>
      </div>
      <div class="feature">
        <strong>Waffle</strong>
        <span>Tracción</span>
      </div>
    </section>

    <section class="final">
      <h2>Hazlo tuyo.</h2>
      <a
        class="button"
        href="https://www.nike.com/es/w?q=air%20max%201"
      >
        Comprar Air Max 1
      </a>
    </section>
  </main>

  <footer>
    <span>Nike Air Max 1</span>
    <span>España</span>
  </footer>
</body>
</html>
